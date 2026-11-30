# Releasing kvm-it

How a release is cut. The Windows assets (signed executables, MSI, zip, checksums) are built and signed on a
**release machine** (a Windows PC that holds the code-signing certificate); the executables themselves are built the
tested way, from the Linux containers. Linux (and later macOS) assets are built on their own machines and attached
to the same release. Treat this file as a checklist: each numbered step is a step, not a suggestion (STD-003 rule 3).

## 0. Before anything

- [ ] The change is on a branch with a PR that uses `.github/PULL_REQUEST_TEMPLATE.md` (what changed, how checked,
      evidence, data safety). STD-002.
- [ ] Non-trivial diffs were adversarially reviewed by a different model, findings adjudicated and logged in
      `docs/dev-process.md`; re-review after the fix round. STD-001.
- [ ] CI is green on the PR (`scripts/rs.sh test`, `clippy`, `build`, `windows`; firmware tests if firmware changed).
- [ ] Hardware claims are labelled exactly: *built*, *host-tested*, *VM-verified* or *hardware-verified*. Nothing is
      called hardware-verified unless it ran on a physical board. The README status table, the CHANGELOG entry and
      `CLAUDE.md`'s dated "re-verify" list agree with each other.
- [ ] **Bundled firmware.** `firmware/release/` holds the exact adapter images the app flashes (and every package ships): bootloader, partition table, app, the
      boot-drive image `ipxe.img`, the iPXE licence text and source statement, and the manifest. If anything under `firmware/` or the iPXE inputs changed:
      `scripts/fw.sh build`, then `scripts/refresh-firmware-release.py` (it rebuilds `ipxe.img` from its inputs, copies the build, rewrites the manifest paths to sit
      inside the folder, and rewrites `FIRMWARE.txt` and `SHA256SUMS`). CI fails if the sources moved on without this (`scripts/fw-source-hash.py --check`);
      `verify-release.py` checks the packages carry these files. Changing iPXE itself: bump the pins in `firmware/ipxe/signed/pins.env` and run `scripts/fetch-ipxe-signed.sh` (it downloads the iPXE project's signed release image and verifies it against the pinned checksums), then the same. The signed binaries cannot be rebuilt by us; `scripts/build-ipxe.sh` builds an unsigned iPXE for experiments only.
- [ ] **iPXE source archive.** Every release that ships the boot drive carries the exact upstream source: `.github/workflows/ipxe-source.yml` builds
      `ipxe-<commit>-source.tar.gz` (+ `.sha256`) with `scripts/ipxe-source-archive.sh` and attaches it when the release is published. Check it is on the release
      page; if not, run the workflow by hand (`workflow_dispatch` with the tag) or attach the output of `scripts/ipxe-source-archive.sh` yourself.
- [ ] **Docs step (STD-003).** `README.md`, `docs/*.md` and the docs site describe the *current* app, not history.
      `VERSION`, `desktop/Cargo.toml` (`[workspace.package] version`), the README's `## Status: vX.Y.Z` heading and the
      top CHANGELOG entry all state the same version (`scripts/verify-release.py` checks this).
- [ ] A Linux hardware pass if shared client code changed (mouse motion, ordering, pairing): `scripts/rs.sh build`,
      then `kvmit pair`, `status`, `key`, `type` and a capture session on a real board.

## 1. Merge and tag

**0.6 scope decision (2026-11-14):** workflow automation, OCR and provisioning may ship as **prerelease beta** without
the full physical-laptop provisioning run. Keep that label and the unverified steps visible in the GUI, CLI, website,
guides and release notes. The physical-laptop run remains a gate for graduating workflows from beta, not for 0.6.
This does not waive independent review, CI, signing, installation checks or the shared-client Linux hardware check.

**0.6 Linux hardware exception (2026-11-14):** after reviewing the candidate and its evidence limits, the maintainer
explicitly approved: "Ship with Linux hardware gap disclosed." The 0.6 Linux physical-controller/board regression may
therefore be deferred, provided the release notes and verification table state it was not rerun. This exception is
limited to 0.6; automated cross-platform CI, independent review, signing and package checks still apply.

1. Merge the PR into `main` (squash or merge commit; keep the review log).
2. Tag the merge commit: `git tag -a vX.Y.Z -m "kvm-it X.Y.Z"` and push the tag.

## 2. Build the Windows executables (on any machine with podman/docker)

```bash
git checkout vX.Y.Z
scripts/rs.sh windows    # -> desktop/target/x86_64-pc-windows-gnu/release/{kvmit.exe,kvmit-gui.exe}
```

This is the build that was tested, so this is the build that ships. Copy those two files to the release machine
(for example into `C:\release\exes\`). Building natively on Windows (`x86_64-pc-windows-msvc`) is **not** what was
tested; if you ever switch, re-run the Windows checks first and say so in the notes.

The standard build bundles **no DLLs**: everything it imports is a Windows system DLL (the C runtime is linked
statically). A software OpenGL (Mesa) is only needed on a machine without a GPU, such as a VM; it is not shipped.

## 3. Prepare the release machine (once)

- Git, PowerShell 5.1+, and the repository checked out at the tag.
- The .NET SDK, then WiX: `dotnet tool install --global wix --version 5.0.2`.
- Python 3 (for `scripts/verify-release.py`).
- For signing: the Windows SDK (`signtool.exe`) and a code-signing certificate (an OV/EV certificate, often on a
  hardware token or HSM). Never put the key, a PFX or its password in the repository or in CI secrets (STD-006).
  Configure it for the session:
  - `$env:KVMIT_SIGN_PROVIDER = 'thumbprint'` and `$env:KVMIT_SIGN_THUMBPRINT = '<SHA-1 thumbprint>'` (works for
    tokens and HSM-backed certificates), or `'pfx'` with `KVMIT_PFX_PATH` / `KVMIT_PFX_PASSWORD`;
  - optionally `$env:KVMIT_TIMESTAMP_URL` (an RFC 3161 server; the default is `http://timestamp.digicert.com`).
  With no provider set the build still works but is **unsigned**, says so loudly and records it in `SIGNATURES.txt`.

## 3b. CI signing (preferred)

`.github/workflows/release.yml` does steps 2, 4 and the attach half of 6 on GitHub: it cross-builds the executables
with `scripts/rs.sh windows`, signs them and the MSI with **Azure Artifact Signing**, verifies every signature
(valid, timestamped, expected signer), runs `verify-release.py --require-signed`, and attaches the assets. It runs when
a release is published, or by hand (`workflow_dispatch` with the tag) to rebuild an existing one. No key, PFX or password
exists anywhere (STD-006): the job authenticates with a GitHub OIDC federated credential, and Artifact Signing issues
three-day certificates, which is why every signature is RFC 3161 timestamped.

One-time setup, from a checkout of `spoolsmith` (the script is repo-agnostic; every repo gets its own app registration,
so access is revocable per repo):

```powershell
az login
./scripts/setup-signing.ps1 -AccountName jdspille -ResourceGroup RG0 -ProfileName primary-profile -Repo spilloid/kvm-it
```

It creates `kvm-it-release-signing`, trusts only `repo:spilloid/kvm-it:environment:release`, grants *Artifact Signing
Certificate Profile Signer* on the certificate profile only, and creates the `release` environment (restricted to
`main` and `v*` tags) with `SIGNING_*` variables and the three Azure identifiers. The workflow refuses to run, rather
than ship unsigned, if any of them is missing. Steps 5 (smoke test) and the release notes stay manual.

## 3c. Linux AppImage and the macOS .dmg (CI)

- **AppImage:** `.github/workflows/appimage.yml` runs `scripts/build-appimage.sh` (Ubuntu 22.04 container, glibc 2.35
  floor check, pinned appimagetool and runtime), smoke-tests it (extracts it, `kvmit --version` matches `VERSION`, the
  bundled firmware is identical to `firmware/release`) and, when a release is published, attaches
  `kvm-it-X.Y.Z-x86_64.AppImage` and its `.sha256`. To add one to an existing release: Actions > AppImage > Run
  workflow with the tag and `attach` ticked. It is not code-signed (checksum only); say so in the notes.
- **macOS:** `.github/workflows/macos.yml` runs workspace tests and `scripts/build-dmg.sh` on native Apple silicon and Intel runners.
  After both disk images pass the smoke tests, CI attaches `kvm-it-X.Y.Z-macos-arm64.dmg` and
  `kvm-it-X.Y.Z-macos-x86_64.dmg` with a separate `.sha256` for each
  (Actions > macOS > Run workflow with the tag and `attach` ticked for an existing release). Say in the notes, every
  release, that it is ad-hoc signed and not notarized (macOS asks the user to allow it in System Settings > Privacy &
  Security). Hardware-verified on an Apple silicon Mac with an adapter and a capture card since 0.4.7 (the `-preview` label was dropped
  then; releases up to 0.4.6 carry it).

## 4. Build the assets

```powershell
./scripts/build-release.ps1 -Tag vX.Y.Z -ExeDir C:\release\exes
python scripts/verify-release.py dist vX.Y.Z --require-signed   # drop --require-signed for an unsigned release
```

`build-release.ps1` refuses to run unless `VERSION` and `desktop/Cargo.toml` match the tag. It signs the two
executables, builds the MSI from them (and signs it), zips the signed executables with `README.md`, `LICENSE`, `THIRD_PARTY_NOTICES.md` (the MPL-2.0 notice for `serialport`) and
`CHANGELOG.md`, and writes a `.sha256` for each asset plus `SHA256SUMS` and `SIGNATURES.txt`. `verify-release.py`
checks the hashes, the exact zip contents and CRCs, that both executables are 64-bit PE files with the right
subsystem (`kvmit.exe` console, `kvmit-gui.exe` GUI), that the version is stamped into the binaries, that the README
and CHANGELOG agree with the tag, and reports whether a signature blob is present (validity itself is what
`SIGNATURES.txt` records, straight from `Get-AuthenticodeSignature`).

## 5. Smoke-test what you are about to ship

On a clean Windows 11 machine or VM, from the assets (not from the build tree):

1. `msiexec /i kvmit-vX.Y.Z-windows-x64.msi /qn` installs `kvm-it` to `C:\Program Files\kvm-it`, a Start menu entry
   and `kvmit` on the PATH.
2. `kvmit --version` prints the tag's version; `kvmit-gui.exe` opens a window (or the OpenGL dialog on a GPU-less VM).
3. `msiexec /x kvmit-vX.Y.Z-windows-x64.msi /qn` removes everything.
4. Unzip the `.zip` elsewhere and run `kvmit.exe --version` from it.

## 6. Publish

1. Create the GitHub release for the tag. The notes are the CHANGELOG entry for this version, **plus an explicit
   line stating whether the Windows binaries are code-signed** (copy it from `SIGNATURES.txt`) and what was verified
   where. If unsigned, say Windows SmartScreen will warn.
2. Attach: `kvmit-vX.Y.Z-windows-x64.zip`, `.msi`, both `.sha256` files, `SHA256SUMS` and `SIGNATURES.txt`. Attach the
   Linux (and later macOS) assets built on their machines, each with its checksum. The Linux AppImage:
   `scripts/build-appimage.sh` from a checkout of the tag (podman; an Ubuntu 22.04 container; the script fails if the
   binaries need a glibc newer than 2.35, or if it cannot inspect them; the AppImage tool and its runtime are pinned by
   checksum, the base image by digest, file times by the commit, but apt packages in the builder float, so the build is
   not bit-for-bit reproducible, and the host's window-system/GL libraries are deliberately not bundled) writes `dist-linux/kvm-it-X.Y.Z-x86_64.AppImage` and its `.sha256`; smoke-test it
   (`... cli --version`, the GUI starts) and `gh release upload vX.Y.Z <both files>`.
3. Optional: a GitHub build attestation for the assets (`gh attestation` / `actions/attest-build-provenance`).

## 7. After

- The docs site (GitHub Pages) rebuilds from `main`; check that it states the new version.
- Open the next milestone in `docs/roadmap.md`; record anything that slipped in the CHANGELOG's *Known limitations*.
- If anything in this checklist was wrong or missing, fix this file in the same change.

## 0.7 MCP acceptance

Run native workspace tests/clippy, build both executables and run `python tools/mcp-smoke.py --binary <new kvmit binary>` with isolated settings.
Regenerate Rust third-party notices after manifest/lock changes. Verify GUI Agent mode selection, local approval/takeover, client reconnect and actual stdio client packaging.
Run physical delayed-release, reconnect/capture-stall and flash-shutdown passes before labeling those MCP paths hardware-verified.
Workflow beta graduation still requires its existing physical OOBE/Autopilot evidence; MCP does not waive it.

## 0.7.0 publication decision (2026-11-16)

The maintainer explicitly approved publishing 0.7.0 as a **regular release**, not a GitHub prerelease, after reviewing the remaining integration and Mac verification work. Workflow automation retains its prerelease-beta label; software CI and packaging do not establish a physical Mac/Linux MCP pass, Claude/Cowork interoperability or end-to-end provisioning. The maintainer reports useful MCP operation on this Windows PC; the exact operations and failure cases were not reported. Keep the inherited Linux hardware debt and all unverified MCP paths explicit in the notes. Do not claim the 0.6-only hardware exception as new hardware evidence.

### Automated installed-package smoke (since 0.7.0)

The signed Windows release job now installs its MSI on the clean hosted runner, checks installed executable hashes, version, Start menu and machine PATH, runs isolated MCP smoke against the installed CLI and uninstalls before uploading assets. The Mac and AppImage jobs run MCP smoke against their finished packaged executables. Report this as hosted software/package evidence; retain manual Windows 11 GUI and physical hardware limits where those passes were not run.

When preparing assets on a draft using workflow_dispatch, publication also fires the published-event workflows. Cancel redundant rebuilds before they replace already-verified Windows/Mac/Linux bytes, or wait for the replacements and reverify the final public bytes. Compare all asset digests after publication and refresh Pages. Never describe a draft-only check as verification of subsequently replaced public bytes.
