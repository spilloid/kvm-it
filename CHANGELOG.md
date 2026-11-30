# Changelog

## [0.8.2] - 2026-11-23

- Intel Macs have a native `macos-x86_64.dmg` download. The CLI and GUI launched on macOS 15.8.3. Adapter pairing and video capture on Intel await a hardware pass.

- Set a boot URL or supply your own `autoexec.ipxe` from the Flash adapter window, `kvmit flash`, or the full-control MCP tool `boot_drive_configure`. Append the active Ethernet MAC to a URL to use minute2win's per-machine boot endpoint.
- Boot-drive changes and restore write and verify only the iPXE partition through the adapter's COM port. The target still starts the configured script after a keypress.

## [0.8.1] - 2026-11-20

- Under Settings, select Observe, Approved workflows, or Full control directly, then choose **Enable local agent**.
- Files now shows where to copy files in each direction, the measured transfer rate and estimated time left. After sending, it names the exact folder to open on the target.
- File exchange reuses recently accessed disk sectors and skips identical writes during each transfer over the COM cable. Works with firmware 0.3.0.

## [0.8.0] - 2026-11-20

- Video-first console with a primary Connect / Take control action, Send and Files actions, device and workflow tools, and on-demand settings. Agent stop and recording stop remain directly accessible when active.
- Ctrl+Shift+V types the host clipboard using the target's USB keyboard. The controller checks the entire text against its US keyboard mapping before sending.
- Firmware 0.3.0 adds a separate writable exchange partition for files, served over native USB mass storage, with controller access through the COM cable. The target uses its file manager and ejects the volume before the controller can access it. Physical two-computer testing is pending.

## [0.7.1] - 2026-11-18

### Fixed

- **macOS Bluetooth reconnect after power loss.** The app uses the disconnect event for the remembered adapter and retries with its saved bond. If a CoreBluetooth teardown callback never arrives, the old attempt releases Bluetooth ownership after five seconds.
- Removed the unavailable pairing repair controls from the Mac adapter menu. For an intentionally cleared or broken bond, use Bluetooth System Settings and pair again through kvm-it.

Desktop-only patch. Physical Mac replug validation is pending.

## [0.7.0] - 2026-11-16

Local MCP and agent-assisted workflows.

Regular release. Workflow automation remains prerelease beta with its existing evidence limits.

- Local MCP stdio adapter and an authenticated shared GUI/headless owner, with explicit Observe, Approved workflow and Full control modes.
- Console, adapter, capture/OCR, bounded input, library/authoring, workflow/recovery, recording/audio, boot-drive and flash operations.
- Locally approved SHA-256 workflow/reference snapshots, local-only credentials and human gates, counted emergency releases and worker-lifetime hardware claims.
- Durable run IDs, intent receipts and monotonic progress cursors; duplicate-argument checks, interruption reconciliation and bounded changed-state responses.
- Local `kvmit watch` for long update/enrollment waits without a model polling loop. No embedded model or API key.
- Native Windows/macOS CI coverage and an isolated no-target MCP smoke harness. See docs/mcp.md for setup and verification limits.


## [0.6.0] - 2026-11-14

Multiple consoles, clearer flashing and pairing repair; workflow automation is prerelease beta.

**Release scope:** multiple consoles, adapter status, flashing and pairing recovery are the core of 0.6.
Workflow automation, OCR and provisioning are included as **prerelease beta**, without end-to-end physical-laptop
verification. Automated tests and the partial Windows VM run are evidence for the steps they cover; password entry,
MFA, enrolment and the Autopilot path remain unverified. The GUI, CLI and guides disclose this before workflow use.

### Known verification limits
- The maintainer approved releasing with the Linux hardware regression deferred and explicitly disclosed. Linux CI does not establish hardware behaviour.
- Workflow automation remains prerelease beta without end-to-end physical-laptop verification.
- Bundled firmware 0.2.1 is built/source-verified, but its changed pairing-window behaviour has not been verified on a board.
- macOS is ad-hoc signed and not notarized; its forget step still needs System Settings.

### Added
- **A full product pass on the website:** the multi-adapter bench story, current real-GUI demo screenshots, a wiring
  diagram that separates BLE control from HDMI video, setup/recovery guidance, consistent documentation navigation,
  responsive light/dark layouts and explicit workflow beta evidence. Downloads follow stable published assets;
  the site labels 0.6 as a preview until the corresponding release is available.
- **Several adapters in one window:** named console tabs keep independent Bluetooth links, capture cards, scripts,
  workflows and status. Switching waits for queued manual input and release-all on the outgoing target; automated
  runs continue in their own console. Adapter and video assignments are remembered per console, and the same adapter
  or capture card cannot be assigned to two live consoles. Release captured input before selecting another tab.
- **Firmware and board status are visible:** the adapter chip and console tabs show the firmware version reported by
  the connected board; the Adapter popup also shows protocol version, target USB, held input, link counters, measured
  status-response time and how long ago that status was checked.
- **Repair pairing inside the console** (Windows/Linux): the chosen adapter's saved pairing is removed, it is paired
  again and its console reconnects. Press BOOT briefly to authorize the new pairing; a 10-second trust reset is not
  normally needed. Recovery is also available for the remembered adapter when it will not connect. Other consoles'
  adapters cannot be repaired from the wrong console. macOS still requires System Settings for forgetting a BLE bond.
- **`kvmit repair-pairing --device <id>`**: the same recovery from the CLI, requiring the exact target ID.
- **Flashing explains its work:** selected COM port, USB serial, firmware version from the image, speed, chip MAC,
  preparation/write/verification/restart stages, elapsed time and copyable diagnostics; retry at 115200 baud and flash
  another board without closing the window. Success distinguishes verified flash from a running-firmware check.
- `kvmit flash --baud <rate>` and the small `kvmit-flash` diagnostic example, for testing without building the GUI.

### Fixed
- **Sparse boot-drive images could time out on otherwise working boards.** espflash 4.6 waits for a previous
  compressed block to finish using the next block's timeout; the disk's long empty regions can expand one block to
  more than 1 MiB. Write the data image as sector-aligned 64 KiB regions in one session, verifying every region.
  Reproduced with the installed 0.5.1 on COM3 at 460800 and 115200 baud; the patched flasher wrote and verified the
  same installed firmware on all four physical boards (COM3–COM6), preserving the settings partition.
- Flash errors retain the underlying command and cause, rather than only “Error while connecting to device”.
- Windows pairing and forgetting use the device's **association endpoint**, rather than needing a working GATT device
  handle to repair a broken pairing. Saved/offline pairing records can be removed directly. Pairing operations are
  serialized within the app and bounded; a previous connection attempt is retired before repair. The endpoint's
  Bluetooth address is checked before any pairing is removed. **Hardware-verified, maintainer-reported on Windows
  (2026-11-14):** pairing repair worked in the 0.6.0 preview.

### Hardware verification
- **Windows, 0.6.0 preview (2026-11-14, maintainer report):** pairing repair, adding a console and using the GUI with
  multiple physical adapters worked. The exact simultaneous adapter count and held-input/failure-case handoffs were
  not reported; the latter remain host-tested. Linux and macOS were not part of this pass.

### Added (workflow changes already in progress)
- **The workflow panel, section by section** ([docs/workflow-panel.md](docs/workflow-panel.md)): what each part is
  for, which four you use on a normal day, what to leave closed, and the words the panel uses.
- **Workflow screens are recognised by their text**, read with the operating system's own recogniser: Windows OCR
  (built in), Apple Vision on macOS, Tesseract on Linux if installed. A state lists the phrases its screen shows
  (`detect.text`, one set or alternative sets); its pictures become optional. The built-in Windows 11 provisioning
  workflow has phrases for every screen and needs **no saved pictures** where text can be read. Windows OCR was tried
  against `ocrs` first: it read every setup screen essentially perfectly in 20-40 ms, `ocrs` misread headings in 1-9 s.
  The phrases from the region screen to the work sign-in page were read off Windows 11 25H2; VM-verified from REGION to
  WORK_SIGNIN by text alone. Apple Vision is compiled, not yet run on a Mac; Tesseract is host-tested.
- **The organisation check reads the password page**: a new setup value, your sign-in domain (`tenant_domain`). The
  sign-in entered must be an account in it before anything is typed, and the password is typed only when the password
  page shows that very account (compared whole and exactly). Branding pictures are used only where no sign-in domain
  is set.
- **The sign-in is read back before Enter** (`verify_typed`, `submit`): with Caps Lock on at the laptop the run stops
  naming it; with another keyboard layout (a `"` for the `@`) it stops before Enter. VM-verified both ways.
- **Each laptop has its own run** (general review #8): name it under **This laptop** (`kvmit run --laptop`). The
  checkpoint records the name and when it was saved; Resume says both, and is refused on a laptop with another name
  (moving the adapter to the next laptop no longer offers the last one's checkpoint). **Every live run saves its
  record** (trace and notes, no secrets) in `runs/`, named by the time and the laptop, headed by the laptop, the
  adapter and the result. The laptop's name may not contain the password (it is saved), and a record never repeats a
  name that a refusal says holds one.
- **A run that never ends cleanly can be recovered** (general review #10): a live run records its progress before it
  depends on it (a state entered, a step handed to you, keys about to be sent), and stops before the keys if it cannot
  record it. If the app or the computer stops mid-run, the panel says which step it reached and offers **Recover the
  interrupted run** (`kvmit run --recover`): what it recorded becomes the checkpoint. Resume then looks at the screen
  first and asks before sending again what may have been sent. Recover is refused while the run is still going (the
  run holds an operating-system lock that ends with it), and a crash while a run finishes recovers what it ended
  with. No more deleting `.lock` files by hand; one left by 0.5 is recovered the same way, with a warning.
- **Screen wording in the app:** a screen your laptops word differently gets its wording added under **Screen
  wording** (pick the screen, read the current video's text and click a line, **Save wording**): only that screen's
  phrases change in your copy, comments kept. It also says whether the screen on the video shows a screen's wording.
  Host-tested; not yet looked at on screen.
- **Scripts no longer act on a frozen picture** (general review #14): a `wait_for` passes only on what the capture
  shows now. A picture older than 3 s never matches, the same captured frame seen again (a stalled capture) restarts
  "stable for", and the timeout counts real time. Host-tested.
- **A key release that fails is recovered like a chord's** (general review #16, desktop half): if a key-up or button-up
  may not have arrived, every key is released, and if that fails too the link is closed so the adapter releases
  them; input queued behind it is dropped. A script or workflow whose final release fails closes the link the same
  way. Host-tested (builds and clippy); not yet forced on hardware. The firmware half (#17) is still open.
- **Settings are never lost or silently unsaved** (general review #24): updates from the app and from `kvmit` runs
  happen one at a time under a lock beside the settings file, so one never overwrites another's change, and a
  settings file that cannot be written says so instead of looking saved. Host-tested.
- **Secrets typed by hand are handled like a workflow's** (general review #22, in part): `kvmit type --secret` refuses
  text given on the command line (it would stay in the shell's history) and always asks for it hidden; the app's Type
  box is wiped, with its undo history, once the text is sent. Secrets still pass through ordinary strings inside a run.
- **A burst of keys has a real deadline** (general review #15): once a workflow starts sending after its last look,
  the keys stop part-way if they run past 5 s by the clock (a slow or retrying link), every key is released, and the
  run stops saying so; a resume asks before sending them again. Host-tested.
- **A run stops as soon as the adapter's link drops** (general review #18): it no longer watches on (a manual step,
  updates) and fails at its next key. It says so and keeps its checkpoint; after reconnecting, Resume looks at the
  screen first and asks before sending again. Host-tested.
- Review round 72 (Codex): the key deadline holds between a modifier and its key and between a chord's keys; a gap
  in the capture restarts "stable for", and a match after a wait's timeout does not count; Screen wording never saves
  an entered secret and keeps a `+` inside its phrase; a settings save waits at most 1 s for another and never writes
  without the lock.
- `kvmit run --check` and the app's Reference screens say which screens are recognised by text on this computer and
  which pictures are not needed.

### Changed
- **The built-in provisioning workflow no longer assumes Windows Autopilot and an accepted licence**: both are left
  for you to choose (Set up your copy, `kvmit workflow new`), and no run starts until they are. A `[[setup]]` choice
  whose `[config]` value is empty is "not chosen yet" (`Workflow::unchosen`).
- A live run of a workflow that checks the sign-in by reading the screen does not start on a computer that cannot read
  text (it never sends the sign-in unchecked). A dry run still runs.
- **Firmware 0.2.1: a paired adapter no longer opens a pairing window when it powers on.** Before, every power-on accepted a
  new controller for 15 s, so an adapter carried from laptop to laptop was open to pairing each time. Now the 15 s
  boot window opens only while no controller is trusted (a new adapter, or after a 10 s BOOT hold); replacing the
  controller takes a BOOT press. Your paired controller reconnects as before. Reflash the adapter to get it
  (Adapter > Flash adapter). The app bundles 0.2.1; **not yet run on a board**.

## [0.5.1] - 2026-11-06 (set up workflows without a text editor, provisioning guide)

### Added
- **Set up your copy** of a built-in workflow in the app: select **[built-in workflow]
  windows-11-oobe-provisioning.toml** and choose Windows Autopilot or a work or school account, your organisation's short
  name, and whether to accept the licence terms; **Save my copy** writes your own copy into the scripts folder (never over
  an existing file) and selects it. A copy's **Approved profile** is the same form, with **Save profile** and **Undo
  changes**. Run in the app on Windows 11 with the demo video source.
- **`kvmit workflow`**: `list` (built-in workflows and the workflow files in the scripts folder), `show` (a workflow's
  settings, their values and choices), `new` (your copy of a built-in, asking for each setting in a terminal, or
  `--set name=value`), `set` (change settings of a file in place). Same rules as the app.
- Workflow files may list their settings (`[[setup]]`: a `[config]` key, a label, help, and choices or free text). Only
  those values change, the file's comments and layout are kept, and the change is refused unless the result is the same
  workflow with only those values changed. A new organisation name renames the configured tenant and points it at
  `tenant-<name>.png`. Host-tested.
- **[Provision Windows 11 laptops](docs/provisioning.md)**: the guide for the built-in workflow, from setting up your copy
  and saving each screen to running several laptops at once and what each stop means.

### Fixed
- **A workflow can run with pictures missing.** In 0.5.0 one missing reference picture stopped the run before the first
  screen, so every screen had to be saved, including ones a laptop never shows (the licence terms, the other
  method's sign-in). Now a live run with missing pictures is refused unless you accept it (**Run without the missing
  pictures** in the app, `kvmit run --allow-missing-pictures`); a dry run accepts it by itself. A screen without a
  picture is not recognised: the run lists those screens when it starts, and if one appears it usually stops there,
  but it may be taken for a similar screen. A picture name that is not a valid path is still an error, and every
  allowed organisation's picture is required when the workflow checks the organisation. `kvmit run --check` reports
  missing pictures without failing. Host-tested.
- A dry run needs no sign-in or password (app and `kvmit run --dry-run`): it sends nothing.
- The scripts panel scrolls inside the window: a workflow's settings, reference list and run controls no longer run off
  the bottom of the screen.
- A workflow's secret boxes (app) and prompts (`kvmit run`) come in the order the run types them: the sign-in before the
  password.
- The workflow panel was looked at on screen for the first time (Windows 11, 150 %, demo video, no adapter). The state
  chip, timeline and variables during a live run still have not been.

## [0.5.0] - 2026-11-04 (stateful workflows, Windows 11 provisioning, reconnect after power loss)

### Added
- **Stateful workflows** (issue #46): a separate `workflow_format = 1` file of named states, each with
  reference screens, entry guards, permitted transitions, verification with a timeout, bounded retries (only where marked
  safe), human gates and a tenant branding check. The engine observes, classifies, validates, acts, verifies and only then
  transitions; an unknown, ambiguous or unexpected screen stops the run without typing. A typed run context
  (config / observed / derived / runtime, secrets kept apart), structured events, a redacted JSONL and Markdown export, and
  a non-secret resume checkpoint that re-observes the screen before continuing. Linear scripts are unchanged. No firmware
  or protocol change. **Host-tested only** (simulated targets). See `docs/ux.md`.
- Workflows compare screens by structure (normalised correlation) by default, optionally in a region of the screen; brightness
  comparison found real Windows 11 OOBE screens 96-98 % alike. VM-verified on the first four Windows 11 25H2 OOBE screens
  (Proxmox VM, QEMU harness); not hardware-verified.
- Workflows in the app: `[workflow]` files in the Scripts list, with secret prompts, Run, Dry run, Resume from a stopped
  run, a live state chip, a transition timeline, a variables table with each value's source, and Save trace and notes /
  Copy notes. Built and unit-tested; not yet looked at on screen.
- Video frames say when the capture backend received them; a workflow never accepts a picture received before a
  decision (an approval, or keys sent) as evidence after it. Host-tested on Windows; Linux and macOS type-checked only.
- **Windows 11 provisioning workflow** (built in: `windows-11-oobe-provisioning.toml`): from the region screen to the user's
  first sign-in, by Windows Autopilot (user-driven) or by joining Microsoft Entra with a work or school account, chosen by
  `deployment_mode` in its approved profile. A device showing the other path's screen stops the run before anything is
  typed; the password is typed only after the organisation's branding is checked; the licence is accepted only if the
  profile says so. User name and password are prompted secrets. **Template:** the work-account path is VM-verified from the region
  screen to the work-or-school sign-in page (Windows 11 25H2, the workflow driving every screen, updates and restart
  included); both paths are simulated end to end (host-tested); signing in and everything after it, and Autopilot, have
  not been run.
- **Manual workflow states** (`manual = "..."`): the operator does the step (connect the network, approve MFA on a phone),
  nothing is typed, and the run continues when the screen moves on to a permitted state. States that send nothing go
  straight to watching for the next screen, and never count as a send to replay on resume.
- **`kvmit run` runs workflows** like the app does: secret prompts without echo, a trust prompt (`--yes`), `--dry-run`,
  the live timeline, the variables at the end, `--save-trace`, `--resume` and `--check` (lists the reference images,
  present or missing, connecting to nothing).
- **Saved checkpoints:** a stopped live run saves its checkpoint (no secrets, no images) under
  `<scripts folder>/checkpoints/`, bound to the workflow file's exact text; Resume in the app and `kvmit run --resume` share
  it. A completed run deletes it.
- **Reference screens** in the workflow panel: which images are present or missing, and **Save this screen as** to save
  the current video frame as one of them.
- Video frames handed to scripts now carry the capture's frame number, so a stalled capture card is not mistaken for an
  unchanged screen (used by workflows).

### Fixed
- **Reconnecting after the adapter loses power:** connecting, service discovery and subscribing are now bounded (15 s).
  Moving the adapter to another machine (so it lost power) could leave the app's automatic reconnect waiting on the
  operating system forever, until Connect was clicked; the stuck attempt now fails and the next one finds the adapter once
  it is back. Built and linted on Windows; **not yet run against a power-cycled adapter**.
- Script and workflow reference images use one path rule (relative, inside the file's folder) for checking, saving and
  running.

## [0.4.9] - 2026-10-30 (cross-platform UX audit)

Cross-platform parity audit (review round 36, `docs/platform-parity.md`). Desktop only; no firmware or protocol change.

### Fixed
- **Windows: settings could be reset when two kvm-it processes saved at once** (the GUI and a `kvmit run`, or several runs).
  On Windows, reading the settings file at the instant another process replaced it failed ("Access is denied", or briefly
  "not found"); the reader then used defaults, and its next save wrote them over everyone's settings. Reads now retry for up
  to 100 ms; a settings file that still cannot be read is left as it is, the change lasts until the app closes, and the app
  (or `kvmit`, as a warning) says the setting was not saved. Found by running the test suite natively on Windows
  (4 failures in 60 runs before, 0 in 120 after); CI runs the tests on Linux and macOS only.
- **Linux: the scripts folder is `~/Documents/kvm-it/scripts` as documented**, also on systems without `xdg-user-dirs`
  (minimal and server installs), where it used to be `kvm-it/scripts` under whatever folder the app was started from.
- **Flashing: a COM port that will not open is explained** on every platform, instead of a bare "Permission denied" or
  "Access is denied": on Linux, joining the `dialout` group; on Windows, macOS and Linux, a port another program (a serial
  monitor, another flasher) is holding. getting-started.md now tells Linux users about `dialout` before they flash, and the
  hardware guide no longer says the flasher is Linux and Windows only.
- **macOS: recording finds an ffmpeg installed with Homebrew or MacPorts.** An app opened from Finder or the Dock does not
  get the shell's PATH, so `brew install ffmpeg` was reported as "ffmpeg was not found"; `/opt/homebrew/bin`,
  `/usr/local/bin` and `/opt/local/bin` are now tried when ffmpeg is not on PATH; a file named ffmpeg that is not executable
  is skipped, so it cannot hide a working copy further on. Host-tested only; not run on a Mac.
- **Input capture says the same things on every platform.** On macOS, a keyboard grab that stopped mid-capture was
  reported as "Windows stopped routing keys"; it now names macOS. Starting capture without a keyboard grab now explains
  itself once on Linux (your desktop keeps Super, Alt+Tab: use *Keys*) and on Windows when the grab helper cannot start, as
  macOS already did for the Accessibility permission.
- **Linux (X11): the pointer stays in the window while captured.** The app asked only for a *locked* pointer, which X11
  does not support, so the hidden pointer could wander onto other windows and a click there ended capture. It now asks for
  a confined pointer first and a locked one second, so each platform keeps the strongest grab it supports (no change on
  Windows or macOS). From winit's source and a unit test; **not yet run on an X11 or Wayland desktop.**
- **Capture started from the Video popup closes the popup.** Its *Capture keyboard & mouse* button left the popup open over
  the picture, and clicks meant for the target also worked its controls (egui sees captured clicks, and a popup's
  controls stay enabled during capture). Starting capture now closes any open popup. Headless test; all platforms.
- **A narrow window no longer mangles the top bar.** Below about 1000 px wide (at 150 % scaling) the Record button
  wrapped one letter per line and the bar could fill the whole window; buttons now move to the next row whole, a long
  notice wraps with its dismiss button inside the window, and the window has a minimum size (640x400 points).
  The Record button's dot and the notice's dismiss cross were missing from the app's fonts and showed as empty boxes on
  every platform; they are now drawn with glyphs the fonts have, and a test checks every non-ASCII character the UI prints.
  Checked by screenshot on Windows 11; Linux and macOS use the same layout code but have not been looked at.
- Docs: the release chord is given as Ctrl+Option+Esc for Macs wherever Ctrl+Alt+Esc is named, and the docs say which
  platforms send Win/Cmd shortcuts to the target while captured (Windows, macOS with Accessibility; not Linux).
- Docs: **`docs/platform-parity.md`**, every place Windows, Linux and macOS differ, how sure we are of each, and a dated
  list of what to check on a real Linux box and Mac; the README install step lists the macOS `.dmg`, and getting-started
  says how to run the command line on each platform.

## [0.4.8] - 2026-10-08 (polish ahead of 1.0; signed Secure Boot boot drive, VM-verified)

Polish ahead of 1.0 (the plan and the 1.0 checklist are in `docs/roadmap.md`). Desktop, CI and docs, plus a new
boot-drive image (below); no protocol change. **Reflash the adapter** to get the new boot drive (pairing is kept).

### Verification
- **Windows (real hardware, kubert, no Bluetooth adapter):** Explorer's *Details* show kvm-it's description, version
  and copyright and the icon is extracted from the executable; `kvmit scan` names the missing adapter in plain language.
- **Linux, macOS Bluetooth messages:** host-tested (unit tests for the decision logic); the off/blocked/no-daemon cases
  have not been provoked on real hardware.
- **Secure Boot boot drive:** virtual machine only (details below); real PCs are tracked in #40.
- Review rounds 31-35 (astra) in `docs/dev-process.md`, signed off.

### Added
- **Windows: kvm-it's icon and version information on `kvmit.exe` and `kvmit-gui.exe`**, so Explorer, the taskbar, the Start
  menu shortcut and *Properties > Details* show kvm-it and its version instead of a generic program; the installer shows the icon
  in *Settings > Apps*. `scripts/verify-release.py` now fails a release whose executables lack the version resource.
- **Plain-language Bluetooth errors.** Instead of a bare "no Bluetooth adapter found" or a D-Bus error, the app says which of
  these it is: Bluetooth turned off (Windows, macOS), blocked by rfkill or airplane mode, or switched off by a hardware key
  (Linux), no adapter at all (or one not passed through to a virtual machine), or the `bluetoothd` service not running (Linux),
  each with what to do; where the system gave an error, it stays in brackets for bug reports.
- **`THIRD_PARTY_LICENSES.html`** in every package: every Rust crate in the shipped app with its licence text, generated by
  cargo-about from `Cargo.lock` (`scripts/rs.sh licenses`); CI fails if the lockfile changes without it.
- **The adapter firmware's licences** (it ships in every package): `THIRD_PARTY_NOTICES.md` names ESP-IDF 5.5 (with FreeRTOS,
  NimBLE, Mbed TLS), esp_tinyusb, TinyUSB and led_strip, and the NimBLE files kvm-it patches; **`THIRD_PARTY_FIRMWARE_LICENSES.txt`** carries the licence
  texts and notices of everything the firmware links, down to the copyright headers of individual third-party source files,
  generated from its linker maps (CI fails if a build links something it does
  not cover).

### Changed
- **Secure Boot: the boot drive now carries the iPXE project's signed shim and iPXE** (iPXE's fork of the shim, release `ipxe-16.1`, signed by Microsoft, as `EFI/BOOT/BOOTX64.EFI`; iPXE `v2.0.0`, signed by the iPXE project's CA, as
  `EFI/BOOT/IPXE.EFI`), instead of the unsigned iPXE built in 0.4.0. Firmware that trusts Microsoft's third-party UEFI CA (both its 2011 and its 2023 signing are on the shim) should accept it with Secure Boot **on** (verified in an OVMF virtual machine only; many locked-down PCs turn that CA off), and the same image works with Secure Boot off. Our own build
  of iPXE (`scripts/build-ipxe.sh`) is kept for experiments but is no longer what ships. The files are exactly the iPXE project's, pinned and checksummed
  (`firmware/ipxe/signed/pins.env`, `scripts/fetch-ipxe-signed.sh`); the GPL source archive is now the `v2.0.0` tag and the packages' `ipxe-SOURCE.txt` carries the shim's
   notices (BSD-2-Clause, OpenSSL, EDK2). Note the signed iPXE is v2.0.0, older than the commit 0.4.0 shipped. Needs a reflash of the adapter (the boot-drive image changed; pairing is kept).
- **Verified (virtual machine only, OVMF with the stock Microsoft keys, the exact shipped image):** Secure Boot **on**: with no key press iPXE exits and the firmware carries on; with
  a key it runs our `autoexec.ipxe`, gets an address, fetches over HTTPS, and an unsigned Linux kernel is refused ("Security Policy Violation", the intended behaviour); the
  private Windows PE chain through the signed `wimboot` reached its prompt with Secure Boot on. Secure Boot **off**: the same image fetches and downloads the demo as before.
- **Not exercised:** any real PC with Secure Boot on (including a stock Windows 11 laptop), firmware that trusts only Microsoft's 2023 CA, the shim's revocation level over
  time, the new image on the real adapter (the previous image was verified there; this one has not been flashed yet).

## [0.4.7] - 2026-10-08 (macOS out of preview; several adapters from the command line)

Desktop, CI and docs; no firmware or protocol change.

### Hardware verification
- **macOS is hardware-verified** (on 0.4.6, by the maintainer): a real Mac with an adapter and a live picture from an
  HDMI capture card, every button in the app's menu clicked through, and two boards reflashed from the Mac and working
  afterwards. The download drops its `-preview` label: `kvm-it-X.Y.Z-macos-arm64.dmg` (still ad-hoc signed and not
  notarized, so macOS asks you to allow it the first time).
- **Bare-metal Windows** (on 0.4.6): the same pass. Windows was VM-verified only before.
- **Not covered** by this pass, and still open: capture-card unplug / no-signal / fps readback (#31), recording with sound
  (#32), YUYV colour range (#33), wheel and touchpad on a target (#34).

The command-line changes below are **host-tested** only: no run against two physical adapters at once yet.

### Added
- **`kvmit run --video <key|path>`** picks the capture card that the script's screen waits use, so several `kvmit run`
  processes can each drive their own adapter (`--device`) and capture card at once: the first step towards multi-probe
  (roadmap 0.6.0). A card that is missing, ambiguous (two cards sharing a key), cannot be opened, or whose key changed
  between listing and opening is an error, never a fallback to another card. Limit: two identical cards on a system
  that reports no bus location share a key, so a swap between them cannot be detected; name such cards by path. `kvmit video list` now prints each
  card's stable key, which survives a replug into the same USB port where `/dev/videoN` may not.

### Changed
- `kvmit run` no longer takes the first capture card it finds (on a laptop, often its webcam). Without `--video` it uses
  the card the GUI last opened if exactly one connected card matches it and its key carries a location; with no card
  remembered, the only card connected (with several targets, always pass `--video`: that lone card may be another
  target's). Anything less certain (the remembered card missing, two cards it could be, a
  remembered key with no location, several cards and none remembered) stops the run before it types anything and asks for `--video`. A `--dry-run` skips screen waits, so it no longer opens a card at all.

### Fixed
- `kvmit run` opened no capture card when a script's only screen waits were inside a `repeat`, so those waits timed out
  after the steps before them had already typed.
- Settings: saves are atomic (a temp file renamed into place), and the GUI and CLI now change only the setting they mean
  to on top of the file's current contents, instead of writing back a copy loaded at startup. Concurrent `kvmit`
  processes no longer leave a torn `config.json` or undo each other's settings (two saves at the same instant can still
  race; nothing locks the file).

## [0.4.6] - 2026-10-07 (macOS preview)

Desktop and CI only; no firmware or protocol change. The macOS port is **built and CI-tested** on a cloud Apple-silicon Mac (it compiles, its tests pass, it packages and its CLI starts); **it has never been run with an adapter, a capture card or a person at the keyboard.** Treat the macOS download as a preview. Windows and Linux behaviour is unchanged apart from the GUI polling noted below.

### Added
- **CI parity for Linux and macOS.** An `AppImage` workflow builds, smoke-tests and attaches the Linux AppImage when a release is published (or on demand for an existing release). A `macOS (preview)` workflow runs the tests on Apple silicon, packages the app into a `.dmg` (ad-hoc signed, not notarized) and attaches it to a published release as `kvm-it-X.Y.Z-macos-arm64-preview.dmg`. `scripts/build-dmg.sh` builds the `.dmg` on a Mac.
- **macOS support (built and CI-tested on Apple silicon; not hardware-verified).** Capture cards through AVFoundation (the first open asks for camera permission; macOS decodes the card's format); the adapter over CoreBluetooth, with ids that are macOS's own (it never reveals Bluetooth addresses, so a saved adapter is per Mac) and pairing done by macOS on first encrypted use (it may show its own prompt); a keyboard grab through a Quartz event tap, so Cmd+Tab, Cmd+Space and Cmd+Q go to the target (needs the Accessibility permission; without it the app says so once and falls back), with the same heartbeat safety valve as Windows and Ctrl+Option+Esc to release; the flasher lists each board once (the `cu.` device); recording can take sound from an AVFoundation input. `scripts/rs.sh macos` type-checks and lints the macOS build from Linux.
- **`scripts/bootstrap.sh`**: checks a new machine (tools, `gh` login, container runtime, ffmpeg, disk, board access) and builds the build container; `CLAUDE.md` tells a session to run it first on a machine it has not used.

### Fixed (adversarial review, rounds 21-22, macOS)
- Eleven findings in the new macOS code before it shipped: the exact frame duration of a 59.94 fps format (a rounded one crashes AVFoundation), no GUI blocking on the camera prompt or session start/stop, a keyboard grab that gives up safely if the window stalls and knows keys held before capture, pairing confirmed by an encrypted write, AVFoundation audio chosen by index, capture start and stop kept in order, and a slow start no longer mistaken for a dead card. Details in `docs/dev-process.md`.
- All platforms: while a capture is open but has not shown a frame yet, the window keeps checking, so the first picture (or the reason it failed) appears without having to move the mouse.

## [0.4.5] - 2026-10-06 (light and dark theme)

GUI only. **Host-tested** only: the palette is held to WCAG AA contrast by unit tests, but nobody has looked at either mode on a real screen yet.

### Added
- **Light / dark theme.** The top bar's **Theme** button cycles auto (follow the operating system, the default), light and dark, and the choice is saved in the config.

### Fixed (adversarial review, round 17)
- Recording: a failed recording can no longer delete another one (it writes a private `.part` file and publishes it without ever replacing a file); stopping no longer freezes the window (the file is finished in the background, with a "Finishing the recording…" chip); dropped frames no longer make the clip shorter and faster; the duration cap and an encoder's death are noticed even when the picture is gone, and a picture gone for 10 s ends the clip; the audio lookup no longer runs on the window's thread; a black or blank picture can still be recorded. Second round: each recording reserves its own file name and publishes by renaming over it (nothing else's file can be replaced or deleted); quitting while a file is finishing kills a stuck encoder instead of leaving it; frames owed at the end are repaid; the REC timer gives way to "Finishing" for automatic stops too; audio lookups are killed after 5 s.
- Video: if the remembered capture card is missing, nothing is opened (it no longer falls back to an old `/dev/videoN` that may be the webcam).

### Changed
- **Status colours are per mode and readable in both.** Chip fills are darker (white text was 2.6-3.6:1 on the old amber and green, now at least 5:1), and coloured text (notices, errors, warnings, the flasher's results) uses a light-mode and a dark-mode shade. Tests fail if any falls below 4.5:1 on the panel it is drawn on.

## [0.4.4] - 2026-10-06 (session recording)

GUI and desktop only; no firmware or protocol change. **Host-tested** only (unit tests, clippy, and the encoder run against a real `ffmpeg` on synthetic frames); never run against a physical capture card, and audio sync is unmeasured (issue #32).

### Added
- **Record button** (#30): the top bar's **● Record…** opens a popup: GIF (silent, ~12 fps, at most 960 px wide, 30 s cap) or WebM (VP9, up to 30 fps, optional sound). Sound is **off** unless you pick an input; its list is separate from the video devices. The popup warns that a recording cannot be redacted. While recording the bar shows a red **● REC mm:ss — click to stop** chip that stays live even while input is captured; recordings go to `~/Videos/kvm-it/` with timestamped names and never overwrite. A recording that ends by itself (duration cap, ffmpeg died) says why, and quitting finalises the file. Record is disabled with a reason when there is no picture or the picture is blank (no signal). Needs `ffmpeg` on PATH; without it you get a clear message.
- **`kvmit-record` crate (recording core, #29).** Pipes decoded RGBA frames as rawvideo to an `ffmpeg` subprocess and writes a timestamped, never-overwritten GIF (palettegen/paletteuse, 12 fps, <=960 px wide, 30 s cap) or WebM (VP9; Opus only if an audio input is chosen, off by default). Clear error when ffmpeg is missing; a dead or stalled encoder surfaces as an error and never blocks the caller; a mid-recording size change is rescaled to the first frame's size. Also lists audio input devices (pactl / `ffmpeg -sources pulse` / dshow parsers). Host-tested (pure arg/name/pacing/parser tests, plus end-to-end GIF and WebM through the host's ffmpeg and ffprobe); the Record button is a later change, and nothing is hardware-verified (no capture card was used, only synthetic frames). The audio path was exercised once against the host's PulseAudio/PipeWire input, not a capture card's audio.

## [0.4.3] - 2026-10-06 (input fidelity)

GUI only; no firmware or protocol change. **Host-tested** only (unit tests, clippy); the real-touchpad and real-key checks are tracked in the "Needs hardware" issues.

### Fixed
- **Mouse wheel honours egui's scroll unit** (#27): touchpad pixel deltas are accumulated and sent as whole notches (40 points per notch, the remainder carried, dropped on a reversal and on capture start/end) instead of dozens of notches per swipe or nothing for small deltas; line deltas are unchanged.

### Added
- **Global abort key** (#28): Esc aborts a running script from anywhere in the window and releases every key (the run always ends with release-all); it does nothing while a text field has focus, so editing a variable cannot abort a run, and Ctrl+Alt+Esc remains the capture-release chord. An abort also unblocks a script waiting on a confirm. `docs/ux.md` now says so (it used to promise a chord that did not exist).

## [0.4.2] - 2026-10-06 (button contract and feedback)

GUI only; no firmware or protocol change. Everything here is **host-tested** (unit tests, clippy) and has not been run on a screen or against hardware; the checks are tracked in the "Needs hardware" issues.

### Fixed
- **Type no longer loses your text** (#21): it is cleared only once the run has actually started, and characters the US layout cannot type are flagged (never named for a secret) before the click.
- **No silent no-ops** (#22): starting capture with no adapter or while a script runs (Input chip, picture click, Video popup button) now says why; the Input chip and the Video popup's capture button are greyed out with the reason on hover.
- **Run-log header tells the truth** (#23): *Finished*, *Dry run finished*, *Aborted: reason* or *Failed: reason*, colour-coded, instead of "Script finished" for everything.
- **Notices** (#24) can be dismissed, clear when their cause resolves (e.g. video is showing again) or after 15 s, and the adapter-link error keeps its own line instead of being hidden by a notice.
- **Contract gaps** (#25): a dry run works without an adapter (it sends nothing); the Target USB chip is a coloured label, not a button, and keeps its "Target USB: ..." accessible name; disabled Input, Type, Run, Dry run, Abort and Keys controls say why on hover. A Scripts-popup Abort or the confirm dialog's Abort now also releases a script blocked on a confirm.
- **Hygiene** (#26): Scripts > Reload folder resets the stale error, preview and variables; the preview is compiled only when the script or a variable changes, not every frame; new tests pin every Keys chord to its keys and the chip/button state table (pure functions in `uistate.rs`).

## [0.4.1] - 2026-10-06 (honest video state)

Everything below is **host-tested** (unit tests in the container); none of it has been run against a physical capture card, and nothing here is hardware-verified. The
hardware checks are tracked in the "Needs hardware" milestone (issues #31-#34).

### Fixed
- **Linux capture detects a dead card or a failed start (#16).** Consecutive stream errors (or about five seconds without a frame) now mark the capture failed, so the
  GUI shows "Video stopped" instead of a green chip on a frozen frame; a failure to start streaming is returned by `open` instead of waiting for a frame forever. A
  capture thread that dies for any other reason (including a panic) is also marked failed. Mirrors the Windows backend.
- **Closing a Linux capture can no longer hang the window (#17).** The frame wait now times out, and dropping a capture waits at most 1.5 s for its thread and then
  detaches it (as on Windows).
- **The Video chip shows what the card was really set to (#18).** Linux now requests the frame rate (it used to leave the card at its default), reads back the applied
  pixel format, size and rate, and reports those; a driver that substitutes the other supported format (YUYV for MJPEG or the reverse) is decoded as what it is, an
  undecodable format is an error, and YUYV rows are read with the driver's stride instead of assuming no padding.
- **A blank picture is no longer shown as healthy (#19).** When the card sends a flat fill (no signal, or still locking) the chip turns amber "Video: no signal" and the
  picture area says so. The chip and picture-area wording is derived by one tested function.
- **A fresh install no longer opens the first video device (#20).** Only a remembered device (or the `KVMIT_DEMO_VIDEO` demo source) opens by itself; index 0 is often a
  webcam. The remembered device is stored by a stable key (card name + bus location) in addition to the old path, so it survives `/dev/videoN` renumbering; configs
  written by 0.4.0 (path only) still load and still match. `kvmit video snap` uses the same lookup.

## [0.4.0] - 2026-10-05 (network boot through the adapter)

Firmware 0.2.0 and wire protocol 1.1 (backward compatible: one new message, one appended `STATUS` byte, one capability bit). **The boot drive is OFF until you turn it on**, with a
button in the app's Adapter popup or `kvmit boot-drive on`; an adapter that upgrades shows its target nothing new until then. Verification: see the README status table.

### Added
- **Network boot through the adapter (off by default).** When turned on, the adapter also presents a **4 MiB read-only USB drive** (a third USB interface, after the
  keyboard and mouse) carrying iPXE and an `autoexec.ipxe`, so a UEFI target can boot from the network (WinPE, an installer, a rescue image). **Adapter popup > Boot
  drive: Turn on (restarts adapter)**, or `kvmit boot-drive [on|off]` (`kvmit status` shows it). The setting is stored in the adapter; the adapter restarts when it
  changes, because a USB descriptor is fixed for a session (the target sees it re-plug, with the drive added or removed). The drive is write-protected by the
  device, lives in its own `ipxe` flash partition (the settings partition did not move, so existing adapters upgrade in place and keep their pairing), and the USB
  product id is `303a:400a` (was `303a:4008`) **in both states**, so a USB allow-list or VM passthrough keyed on the old product id needs updating; with the drive off the configuration is still just the keyboard and mouse interfaces. The setting is remembered across power cycles and re-flashes.
- **Safe default script:** on the drive, iPXE waits five seconds for a key and otherwise exits with a failure status, so a target that boots this drive by accident
  carries on down its boot order; nothing is fetched or run without a key press. A key press does DHCP and chains to the iPXE project's public demo menu over HTTPS
  (replace the URL with your own boot server: `docs/developing.md`). A legacy BIOS that tries the disk moves on (its boot sector is `INT 18h`; untested).
- **Protocol 1.1:** `SET_BOOT_DRIVE` (0x61), a boot-drive byte appended to `STATUS`, capability bit 4; an older controller or firmware simply lacks them (the app says
  "needs firmware 0.2.0" and offers the flasher).
- **iPXE is built from unmodified upstream source** at a pinned commit by `scripts/build-ipxe.sh` (the binary is treated and shipped under the GNU GPL v2, with the licence
  text and a source statement in every package); the upstream source archive is attached to the release by `.github/workflows/ipxe-source.yml`. See `THIRD_PARTY_NOTICES.md`.
- The flasher writes one extra part, the boot drive image: it must land exactly in a FAT data partition of the new table (never the settings or any other partition), fit
  it, and carry a boot signature; `scripts/refresh-firmware-release.py` refreshes `firmware/release` from a build.
- `tools/ipxe-test/boot-vm.sh`: boots a UEFI VM from the real adapter (or a disk image) with Secure Boot off or on, for the Secure Boot work.

### Verified (and what was not)
- **Real adapter on a Linux host:** enumerates as keyboard + mouse + a write-protected 4 MiB disk; the whole disk reads back byte-identical to the image; mounts read-only;
  raw SCSI commands sent straight at the device (bypassing the host's write-protect flag) are refused (WRITE(10) as DATA PROTECT; WRITE(6)/(12), FORMAT UNIT, WRITE SAME
  and UNMAP as invalid commands) and the disk is unchanged. These first ran on an early build of the image. On the final firmware (app sha256 6a5d0525…, image sha256 587650f8…) the following were re-run on the real
  adapter (2026-10-05): the four-image flash over COM with the pairing kept (`kvmit flash`), boot with the drive off, `kvmit boot-drive on` over Bluetooth (from a
  Windows 11 VM) giving the disk with identical readback, read-only, a raw WRITE(10) refused as DATA PROTECT, and `off` returning to keyboard and mouse only.
- **UEFI VM, Secure Boot off:** with no key iPXE falls through to the firmware's boot menu; with a key it gets an address, fetches the demo over HTTPS and boots a network Linux.
- **Not exercised:** the app's Boot drive button (the CLI command was used), the flash wizard's four-image path in the packaged app, a real PC booting from the drive, a Windows host seeing the drive, legacy BIOS (unsupported). **Secure Boot on refuses the unsigned iPXE** ("Access
  Denied", reproduced in an OVMF VM with the stock keys): a known limit, tracked for the 0.4.x releases.
- Reviewed over several rounds; the review log (`docs/dev-process.md`) records each finding. Claude Opus 5.5 reviewed in place of the usual reviewer while it was out of
  quota (a recorded deviation from STD-001); a Codex round also ran over an earlier state.

### Also in this release
- Screenshots of the real app on the website and in the README (overview, adapter, video, keys, type, scripts, run log, input captured, flash adapter), taken by an
  automated harness (`tools/screenshots`) against a synthetic demo target and checked per scene; the demo picture's overlapping countdown text was fixed.
- Documentation rewritten in a product voice with red-arrow annotated pictures: README, home page and getting-started now say what is true (a signed installer or an
  AppImage, the adapter flashed from the app; no Rust, no Docker), and the build-from-source material moved to `docs/developing.md`. `getting-started.md` had still said
  there were no packaged releases and sent people to Podman.
- Roadmap: 0.4.0 is the iPXE network-boot drive (Secure Boot is validated heavily through the 0.4.x minors), the wired link over COM (drive the adapter over its UART with no Bluetooth) is the 0.5.0 candidate, a late "phone and Apple-silicon controllers" item (Android, iPhone/iPad, macOS) and a list of small lifts are
  tracked next to them.

## [0.3.0] - 2026-10-04 (flash the adapter from the app)

Firmware (0.1.0) and wire protocol (v1) are unchanged. The controller can now flash the adapter itself, on Linux and Windows.
Verification: see the README status table. On a physical board: `kvmit flash` on Linux (verified write, pairing kept by a
default flash and wiped by `--erase-all`, refusal while the adapter's USB port is plugged in, recovery from a write killed
halfway). In the Windows 11 VM with the board's COM bridge passed through: the CLI and the GUI wizard, and an MSI built, installed
and uninstalled. Not exercised: the Linux GUI wizard, bare-metal Windows, the signed release pipeline with the new packaging
before this tag. The flasher was adversarially reviewed over rounds 7-13 (docs/dev-process.md; round 13 by Claude Opus 5.5 because the usual reviewer was out of quota, a recorded deviation from STD-001, with a Codex round to follow); the adapter firmware now ships with the app.

### Added
- `kvmit flash` (in progress for 0.3.0): writes the adapter's firmware through its UART (COM) port with the `espflash` library.
  It validates the image first, refuses the board's native USB port (which would type into the flashing computer), keeps the
  pairing and settings unless `--erase-all` is given, and asks for confirmation. Host-tested (image and port rules);
  **hardware-verified once** on one board over its CH343 UART. Before writing it re-checks that the chosen port is still the same
  device, that no Espressif USB device (which may be an adapter's own USB port: a keyboard and mouse, HID-only so not a serial port,
  or the generic debug unit it shows in download mode) is plugged into the computer, that the chip is an ESP32-S3 with the image's flash size, and that the installed partition table keeps the settings
  where they are; it validates the image (headers, partition table, file paths inside the firmware folder). Hardware
  results: on Linux with a physical board the pairing survives a default flash and is wiped by `--erase-all`, and the native-USB
  refusal works (also with `--any-port`); on Windows 11 (VM, the board's COM bridge passed through) the CLI and the GUI wizard
  flash end to end. An interrupted flash (the Windows flasher killed halfway through the app) was recovered by flashing again, no BOOT button. Not exercised: the Linux GUI wizard, bare-metal Windows.
- **Flash adapter…** in the GUI's Adapter popup (`flashwiz.rs`): a window that finds the board's COM port, checks the firmware
  folder, blocks while any Espressif native USB port is plugged into the computer, requires a second tick before erasing the
  pairing, refuses while a script runs or the adapter is connected, flashes on a worker thread with a progress bar (no close button
  and no app exit while writing), and says how to recover if it fails. Its rules are unit-tested; a flash through the window was run end to end in the
  Windows 11 VM. Opening it cancels a pending connection attempt (which would otherwise block it with nothing to press).
- The adapter firmware ships with the app: `firmware/release/` (the exact images, with provenance and checksums) is installed
  beside the program by the MSI, included in the zip and the AppImage, and found by `kvmit flash` and **Flash adapter…** with no
  setup (`KVMIT_FIRMWARE` or `--firmware` override it). CI checks that the bundled images are not older than the firmware sources;
  `verify-release.py` checks the zip carries them. Windows executables grew from ~21 MB to ~35 MB with the flasher (espflash).
- `THIRD_PARTY_NOTICES.md` (MPL-2.0 notice for `serialport`) ships in the zip, the MSI and the AppImage; the AppImage builder moved to Rust 1.99.

### Changed
- Build toolchain is Rust 1.99 (was 1.90), needed for the in-app flasher planned for 0.3.0; clippy lints fixed (`as_chunks`, an
  always-true `min` in a test, explicit `f32` for stroke widths). No behaviour change. The AppImage builder stays on 1.90 for now.

### Changed (found cutting the release)
- The window title now carries the version ("kvm-it 0.3.0"), which also stamps it into `kvmit-gui.exe`. `scripts/verify-release.py` checks that stamp, and it had only
  passed for 0.2.1 by coincidence (a dependency's source path in the executable happened to contain "0.2.1"): the GUI never embedded its own version before.

### Known limitations
- Flashing: identical boards behind a USB bridge with no serial number cannot be told apart (the app says so and re-checks chip, flash size and settings layout); a USB device
  the OS will not let the enumerator describe, one plugged in after the check, or an adapter's USB port running other firmware under another vendor id are not detected as
  a reason to refuse. Firmware is not signed; `KVMIT_FIRMWARE` / `--firmware` can point at any valid ESP32-S3 image set.
- BLE lifecycle around the flasher (review round 13, Low): pairing and then immediately connecting elsewhere can leave an idle OS-level link unowned, and a failed first
  connection after a pairing may not close its link; both are dropped when the board is flashed (it resets). Planned for 0.3.1.
- The Linux GUI wizard, Linux pairing with the new code and bare-metal Windows were not exercised.

## [0.2.1] - 2026-10-04 (video switching, logo, Linux AppImage)

Patch release on 0.2.0; firmware (0.1.0) and wire protocol (v1) are unchanged. Verification: the video-switch fix was
VM-verified (Windows 11 VM, real capture card) before the round-6 review fixes; after them it is host-tested only (the
reopen click has no test). Nothing new was run on a Linux board or the Linux GUI; the AppImage was built and `cli --version`
run, the GUI not started from it. See the README status table.

### Fixed
- Switching video devices in the GUI did nothing: the device dropdown was a second popup inside the Video popup, so opening it
  counted as a click outside and closed the Video popup before anything was chosen. Devices are now rows in the popup (one click
  switches), and a **Rescan** button re-reads the device list (it was only read at startup, so a card plugged in later never appeared).
  Clicking the open device reopens it (a stalled card no longer needs an app restart), and the old capture is closed outside the
  shared video lock so a card that will not stop cannot freeze scripts' `screen()`.

### Added
- A synthetic demo video source for documentation screenshots and tests: with `KVMIT_DEMO_VIDEO=<picture.png>` the GUI lists a
  "Demo target (synthetic picture)" device that shows that picture, so screenshots never need a real machine's screen. It is opt-in at open time too (a remembered `demo:` path does nothing
  without the variable, and is never saved as the preferred card), and refuses non-regular files and pictures over 8192 px a side.
- The kvm-it logo: the GUI's window and taskbar icon, the site's favicon and Apple touch icon, and the README and site headers. The
  small icons put the mark on a light tile so the navy monitor does not vanish on dark taskbars and browser tabs.
- Linux AppImage packaging (`scripts/build-appimage.sh`, `installer/linux/`): built in an Ubuntu 22.04 container so it runs on
  glibc 2.35 and newer, with the AppImage tool and its embedded runtime pinned by checksum, the glibc floor enforced (and a failed inspection is an error), and
  the host libraries it relies on named in the README. Not bit-for-bit reproducible (builder apt packages float). Published with 0.2.0 after the tag (asset `kvm-it-0.2.0-x86_64.AppImage`).

## [0.2.0] - 2026-10-04 (Windows controller)

The controller app now runs on Windows. Firmware and wire protocol are unchanged (firmware 0.1.0, protocol v1).

Verification: see the README status table. Everything Windows was run in a **Windows 11 virtual machine** on a Linux
host with the Bluetooth adapter and the HDMI capture card passed through over USB (real radio, real card); nothing
here is verified on bare-metal Windows. The shared client change (mouse motion) was not re-run on a Linux board.
The code was adversarially reviewed in two rounds (docs/dev-process.md, round 4: 16 findings, two deferred).

### Added
- **Windows controller**: `kvmit.exe` (CLI) and `kvmit-gui.exe` (GUI, no console window; a failed start shows a
  dialog explaining it, e.g. when the graphics driver lacks OpenGL 2.0).
- **Windows pairing with no system dialog**: `kvmit pair` / `unpair` and the GUI's *Pair & connect* use the WinRT
  custom-pairing API and accept only the Just Works ceremony. The adapter's physical pairing window is still required.
- **Windows video**: a Media Foundation backend on the card's native MJPEG/YUY2 modes (same decode path as Linux).
- **Keyboard grab on Windows**: while input is captured, Win, Alt+Tab, Ctrl+Esc, Alt+F4 and the other keys the OS
  would keep go to the target and not to the controller. Ctrl+Alt+Esc is the only chord that gives the keyboard
  back, and is never forwarded. Ctrl+Alt+Del and Win+L cannot be intercepted by any program: use the *Keys* menu.
  It runs in a small helper process (the app starts itself with a hidden flag) that stops swallowing if the GUI
  stops responding for 3 s, handles the release chord itself, and passes keys that were already held before
  capture through to the controller.
- **Accessibility tree**: the GUI exposes its controls to screen readers and UI Automation (named buttons).
- Release packaging for Windows: `scripts/build-release.ps1` (signed-if-configured exes, MSI, zip, SHA-256 files),
  `scripts/sign.ps1`, `scripts/verify-release.py`, `installer/kvmit.wxs`, and a release runbook (docs/RELEASING.md).
- `examples/linkstress` (acked-request latency and failures under mouse-motion and video load) and
  `examples/hookcheck` (keyboard grab on real Windows; prints counts only, never keys).

### Changed
- **GUI layout**: the left sidebar is gone and the preview fills the window. Adapter, Target USB, Video and Input
  are colour-coded status chips (green working, amber in progress, red broken, grey idle); Adapter, Video and Input
  open the controls that used to be in the sidebar, and *Keys*, *Type* and *Scripts* are buttons with popups. A
  running script's log moves to a bottom strip that stays visible while it runs.
- **Scanning** returns as soon as the adapter is heard and waits up to 15 s by default on Windows (a 5 s scan found
  it in about 2 of 5 runs there).
- **Mouse motion** is sent in frames of at most 127 units per axis with a bounded backlog, and a click can no longer
  overtake the movement before it (the firmware turns each motion frame into one USB report per 127 units inside its
  Bluetooth handler, so huge frames stalled the link). This changes Linux behaviour too.
- A failed *release all keys* at the end of capture now closes the session, so the adapter's own link-drop release
  takes over instead of keepalives holding a stuck key.

### Fixed
- On Windows the Bluetooth link collapsed under ordinary mouse movement (above about 30-60 motion frames per
  second): Windows' default 60 ms connection interval cannot carry it. The app now requests the fast connection
  mode (15 ms interval; round trip 120 ms to 30 ms in the VM) while connected.
- A vanished capture card (Windows) now stops the capture and says so, instead of leaving a frozen frame that looks
  live; stopping the capture can no longer hang the GUI; COM is initialised and released in balance.
- Windows scancodes for Alt+PrintScreen and Ctrl+Pause are mapped.

### Known limitations
- Modifier+click ordering can break while capturing on Windows if a GUI frame takes longer than the click: keyboard
  and mouse buttons reach the app through two paths (planned fix: one ordered stream, review round 4 finding 6).
- The end-to-end transport queue for mouse motion is not bounded; only the work per frame is (finding 8).
- Keys held across the instant capture begins are handled by virtual key, so an alias pair that shares one (Enter and
  keypad Enter) can be misattributed once (review round 5, finding 4).
- Windows 10, non-US keyboard layouts and IMEs, and bare-metal Windows are untested. The Linux GUI has not been
  re-checked since the redesign. The V4L2 (Linux) backend still shows its last frame if the card vanishes.
- Releases may be unsigned; the release notes say so. An unsigned build makes Windows SmartScreen warn.

## [0.1.0] - 2026-10-03 (MVP)

Verification: see the README status table. Short version: USB HID, BLE pairing and the GATT link
(`kvmit pair`/`status` on Linux) and HDMI capture (one MacroSilicon card, 1080p) are hardware-verified. Typing
over BLE (`kvmit type`/`key` from Linux into a Windows 11 target, all printable US-ASCII) is hardware-verified.
The GUI on Linux is maintainer-checked (including the round-3d/3e input-ownership changes). The LED, BOOT gestures (pairing window, 10 s trust reset) and reconnect after replug
are hardware-verified. The Windows controller app is out of scope for 0.1.0 (cross-compiles only) and is planned for 0.2.0.

### Added
- GUI: "Send keys" panel (Ctrl+Alt+Del, Win, Alt+Tab, PrintScreen, ...), F13-F24 mapping, and input capture without a video signal.
- Docs site (GitHub Pages) and a product README.
- Wire protocol v1 (`protocol/SPEC.md`), generated golden vectors, Rust (`kvmit-protocol`) and C (`proto_frame`)
  codecs tested against the same vectors.
- Firmware: NimBLE peripheral with LE Secure Connections bonding gated by a physical pairing window,
  protocol dispatcher (handshake gate, ack dedup, keepalive release, link-drop release), status LED language,
  BOOT button gestures (short = pairing window, 10 s = erase trust), persisted device name.
- Desktop (`kvmit`): CLI and egui GUI; BLE client with retry/keepalive/motion accumulation; US layout;
  script engine (TOML format, variables, secrets, `wait_for` on the screen, confirm, dry-run, preview,
  DuckyScript import); V4L2 capture; built-in example scripts; Windows cross-compile.
- `scripts/rs.sh` (containerised Rust build/test/clippy/Windows cross-build).

### Added (CLI)
- `kvmit key --hold <duration> <keys>`: press and hold a key or chord (e.g. `--hold 15s f12` while the target
  boots); Ctrl+C releases early.

### Changed (pairing)
- Every power-on (plug-in or RESET) opens a 15 s pairing window, bonded or not, so a new controller pairs
  without pressing BOOT (`CONFIG_KVMIT_BOOT_PAIRING_WINDOW_S`, 0 disables). With a bond stored, crash/watchdog
  reboots do not open it. The trusted controller reconnecting does not use up the window; a new pairing does.
  BOOT short-press still opens the 300 s window.

### Fixed
- Firmware panicked (LoadProhibited) on every BLE connection whose controller handle was >= 2: ESP-IDF v5.5
  NimBLE indexes per-link arrays (`slave_conn`, `g_max_*`) of `MAX_CONNECTIONS + 1` entries by the raw
  connection handle, and overwrote `ble_gap_update_entries`. `firmware/patches/` now moves that state into
  NimBLE's per-connection struct; `scripts/fw.sh` applies the patch to the pinned ESP-IDF and the build refuses
  an unpatched IDF. NimBLE stays at one connection, so a second controller can never connect.

### Added (diagnostics)
- `scripts/fw.sh build-diag` / `sdkconfig.diag`: radio-diagnostic firmware that logs stored bonds and an RSSI
  survey at boot (see docs/hardware.md, "BLE troubleshooting"). Not part of release builds.

### Changed
- The boot-time HID self-test is now opt-in (`CONFIG_KVMIT_SELFTEST`); the product no longer types at boot.

### Firmware foundations (Milestones 0-2)

- ESP-IDF 5.5 project for ESP32-S3 (YD-ESP32-23, N16R8) with 16 MB flash configuration.
- Native-USB TinyUSB HID: two boot-protocol interfaces (keyboard, mouse with wheel).
- Pure-C HID state machine (duplicate-safe key/button tracking, 6-key rollover refusal, release-all).
- Deterministic boot self-test: 8 s delay, types `HELLO FROM KVM`, Enter, small mouse nudge, releases all.
- Host unit tests; container-based build/flash script.
- Hardened after adversarial review: deadline-based send waits at 1 kHz ticks, state rollback on failed sends,
  retried release-all after suspend, GET_REPORT support, Caps Lock-aware self-test.
- Hardware-verified 2026-10-03: flash, enumeration (`lsusb`), self-test typing.
