<p align="center"><img src="docs/assets/logo.png" alt="kvm-it logo" width="120"></p>

# kvm-it

**One console. A whole bench of machines.**

See it. Type at it. Install it. No software on the target, no network, no hundred-dollar IP-KVM: an ESP32-S3 dev board (~$10), a cheap
HDMI capture card, and one app.

<p align="center"><img src="docs/assets/screenshots/console-08.png" alt="The kvm-it 0.8 development build with the Connect button above a synthetic target screen" width="820"></p>
<p align="center"><sub>The 0.8.0 development build on Windows 11 with synthetic target video.</sub></p>

## Three steps

1. **Get the parts.** An ESP32-S3 board with two USB-C ports (**COM** and **USB**) and a USB HDMI capture card. Details: [get started](docs/getting-started.md).
2. **Install the app.** Download from [Releases](https://github.com/spilloid/kvm-it/releases): a signed `.msi`/`.zip` for **Windows 11**, a `.dmg` for **macOS** (choose `arm64` for Apple silicon or `x86_64` for Intel), an
   `.AppImage` for **Linux**. Double-click or `chmod +x`. That is the whole "dev environment": **no Rust, no Docker, no drivers, no DLLs to hunt down.**
3. **Plug in.** Open **Tools**, choose **Devices**, then **Flash adapter…**. The app includes the firmware. Click **Connect** to pair and drive.

<p align="center"><img src="docs/assets/screenshots/flash-06.png" alt="The 0.6 Flash adapters window: bundled firmware, COM ports, transfer speed and pairing-preserving defaults" width="700"></p>

## What you get

- **See and drive the target in one window.** Click the picture and your keyboard and mouse belong to the target; **Ctrl+Alt+Esc** (**Ctrl+Option+Esc** on a Mac) gives
  them back (that chord is never sent). It works from the BIOS splash onward: if the target takes a USB keyboard, kvm-it can drive it.
- **The keys your PC would swallow.** One-click Ctrl+Alt+Del, Win, Alt+Tab, PrintScreen and more; on Windows, and on macOS once kvm-it is allowed under *Privacy & Security > Accessibility*, the rest go to the target too while captured (Linux, or a Mac without that permission: open **Send** for them).
- **Local MCP control (0.7).** Connect a local agent to named consoles with explicit access modes, bounded input and durable runs. [Set up MCP](docs/mcp.md).
- **Several adapters in one console (0.6).** Named tabs keep independent Bluetooth links, capture cards and runs. **Devices** under **Tools** shows firmware, board status and pairing options.
- **Zero-step reconnect.** Pair once. Move the cables to the next machine and the app reconnects by itself.
- **Replayable setup scripts.** Native TOML or imported DuckyScript: text, keys, chords, delays, and *wait-for-the-screen* steps, so one slow
  install screen does not wreck everything after it. Preview and dry-run before anything is typed; abort leaves nothing held down.
- **Boots a bare machine from the network.** One click turns on the adapter's read-only USB drive carrying iPXE (off by default): pick it in the target's boot menu and
  reach an installer, WinPE or a rescue image (UEFI targets; Secure Boot support is signed but only tested in a virtual machine so far: see the status table).
- **Flashes its own adapter,** in the app, and keeps the pairing.
- **Safe with secrets.** Passwords are masked, never logged, never saved. Pairing needs physical presence: plug it in or press its button.
- **Open.** MIT-licensed; the wire protocol, firmware and every review round are in this repo.

The target needs no software, drivers, network or Bluetooth.

```
Target HDMI out ──► USB capture card ──► your PC ──► kvm-it (live video)

Your keyboard/mouse ──► kvm-it ──► Bluetooth LE ──► ESP32-S3 ──► USB HID ──► target PC
```

The command line also supports discovery, input, workflows and flashing.
`kvmit scan | status | type "text" | key ctrl alt delete | run script.toml [--dry-run] | import payload.txt | flash`.

**[Full walkthrough on the docs site](https://spilloid.github.io/kvm-it/)** or [docs/getting-started.md](docs/getting-started.md).
Provisioning laptops: [docs/provisioning.md](docs/provisioning.md), and the app's workflow panel section by section:
[docs/workflow-panel.md](docs/workflow-panel.md). Read
the [hardware guide](docs/hardware.md) once: which USB-C port goes where, what the LED and BOOT button mean.

**Hacking on it?** Building from source (that is where Rust and Docker live): [docs/developing.md](docs/developing.md).

<a id="verification"></a>

## Status: v0.8.2

**Point the USB boot drive at your own installer.** Set a URL or supply an iPXE script from **Tools → Devices → Flash adapter**, the CLI, or full-control MCP. The write is limited to the boot-drive partition and keeps the adapter's pairing. A minute2win boot URL can append the workstation's wired MAC so one configuration works across a bench. [Boot drive setup](docs/getting-started.md#point-the-boot-drive-at-your-deployment-server) · [MCP configuration](docs/mcp.md#configure-the-usb-boot-drive)

In **Settings → Agent access**, select the mode and choose **Enable local agent**. The **Files** panel shows both directions and the measured transfer speed over the COM cable.

**Ctrl+Shift+V types the controller’s clipboard into the focused target.** Connect, take control and use the shortcut, or choose **Send → Type host clipboard**. It uses the adapter’s USB keyboard and works with existing firmware. The target needs no application, driver installation or network connection.

**Files** opens the two-cable exchange drive. Firmware 0.3.0 exposes a removable FAT drive using the target’s built-in mass-storage driver. See [using clipboard and files](docs/clipboard-and-files.md) for supported text, cable power and the file handoff. Two-PC hardware verification is pending.

### Earlier releases

**0.7.1** fixes a macOS reconnect stall after an adapter loses power. Replugging a paired adapter uses its saved bond. The repair menu is available on Windows and Linux.

Desktop **0.7.0** adds local MCP control through the same owner as the GUI, with Observe, Approved workflows and Full control modes. Access starts disabled on every launch. Approved workflows use exact saved snapshots; credentials stay in the local app. Durable run receipts and `kvmit watch` keep routine workflow monitoring local.

See [MCP setup](docs/mcp.md) for client configuration, permissions and verification limits. The maintainer reports successful MCP use on Windows; a physical Mac/Linux MCP pass and Claude/Cowork interoperability are not established by software tests.

The following hardware evidence is retained from earlier releases:

Desktop **0.6.0** adds named consoles for several adapters in one window, visible running firmware
and board status, and flashing with real stages and diagnostics. The sparse boot-drive flash timeout was reproduced
with the installed Windows 0.5.1 and fixed locally; the same installed firmware then wrote and verified on four
physical boards. On 2026-11-14 the maintainer confirmed pairing repair, adding a console and using the GUI with multiple
physical adapters on Windows. The exact simultaneous adapter count and failure-case input handoffs were not reported.
See the [0.6 console instructions](docs/getting-started.md#several-targets-in-one-console-06).

**Linux hardware regression was not rerun for 0.6.** The maintainer approved shipping with that gap disclosed; Linux CI is software coverage, not a physical-controller/board pass.

**Workflow automation remains prerelease beta.** OCR and provisioning have automated tests and partial Windows VM
coverage, but have not been tested end to end on physical laptops. Password entry, MFA, enrolment and the Autopilot
path remain unverified. This beta is for supervised evaluation; see the [evidence and guide](docs/provisioning.md).

Labels are strict: **built** = compiles; **host-tested** = automated tests pass in CI/containers;
**hardware-verified** = run on a physical board; **VM-verified** = run in a Windows 11 virtual machine on a Linux
host with the Bluetooth adapter and the capture card passed through over USB (the real radio and the real card, but
not bare-metal Windows).

| Area | State |
|---|---|
| 0.8.2 boot-drive configuration | Host-tested on Windows with the bundled drive image and local MCP. Physical partition-only writes and USB boot across workstation models remain to be verified. |
| 0.8.0 console and clipboard typing | The Windows UI and ordered keyboard reports were host-tested. Clipboard typing uses the US ANSI target layout. A physical Mac or Linux controller pass is pending. |
| 0.3.0 USB file exchange | Firmware built and simulated file transfers passed in both directions. A physical two-PC handoff and the board's dual-cable power isolation are unverified. |
| Local MCP control (0.7.0) | Windows development tests, lint and disconnected MCP smoke passed; maintainer reports successful Windows use. Mac/Linux physical MCP behavior and Claude/Cowork interoperability remain unverified. |
| Desktop 0.6: in-app pairing repair, adding consoles and GUI use with multiple adapters | **hardware-verified, maintainer-reported** on Windows (2026-11-14). Exact simultaneous adapter count, held-input switching and forced link-failure recovery were not reported; those handoff cases remain host-tested |
| Firmware: USB keyboard + mouse (boot HID) | **hardware-verified** (enumeration via `lsusb`; self-test typed) |
| Firmware: protocol dispatcher, dedup, keepalive, LED language, BOOT gestures | host-tested |
| Firmware: BLE (bonding, pairing window, GATT), BOOT GPIO | **hardware-verified** (BOOT opens the window; LE SC bond; HELLO/STATUS over GATT; bonded reconnect) |
| Firmware: LED driver (GPIO48), BOOT gestures | **hardware-verified** (fast blue while pairing; 10 s BOOT hold: yellow ramp, three red flashes, fast blue, bond erased) |
| Protocol v1 spec + shared vectors (C and Rust) | host-tested |
| Desktop: client (ack/retry/keepalive), script engine, DuckyScript import, layout | host-tested |
| Desktop: BLE transport + BlueZ pairing | **hardware-verified** on Linux/BlueZ (Intel AX201): `scan`, `pair`, `status` (90 ms RTT); `type`/`key` **hardware-verified** into a Windows 11 target (every printable US-ASCII character, checked on screen through the capture card) |
| Desktop: BLE on Windows (WinRT pairing, `scan`, `status`, `unpair`, faster-connection request) | **VM-verified**: pairing with no system dialog, `status` (30 ms RTT with the fast connection, 120 ms without), `key --hold`; sustained mouse motion at 60 and 125 frames/s no longer collapses the link. `kvmit type` was not run from Windows. Bare-metal Windows: not tested |
| Desktop: V4L2 capture | **hardware-verified** with an HDMI capture card (MacroSilicon `345f:2109`): 1920x1080 frame of a live Windows 11 desktop via `kvmit video snap` |
| Desktop: Media Foundation capture (Windows) | **VM-verified** with the same MacroSilicon card: `video list`, a 1920x1080 MJPEG `video snap`, live video in the GUI, and a notice (not a frozen frame) when the card is unplugged mid-stream. The YUY2 path is untested |
| Desktop: egui GUI, v0.1.0 layout (left panel) | **maintainer-checked** on Linux with an adapter and a target (2026-10-03), including the input-ownership changes |
| Desktop: egui GUI, v0.2.0 layout (top-bar status chips, popups, run-log strip) | **VM-verified** on Windows (chips, popups, capture, error dialog). **Not yet checked on Linux** since the redesign; exposes a UI Automation tree for screen readers and tests. No automated GUI tests |
| Desktop: Windows keyboard grab (Win, Alt+Tab, ... go to the target while captured) | **VM-verified**: Win and Alt+Tab never reach the controller while captured, a held key reaches the adapter, Ctrl+Alt+Esc releases and the keyboard returns, and a hung GUI cannot trap the keyboard (the helper stops swallowing after 3 s). Not verified: non-US layouts and IMEs, bare metal. Linux has no equivalent |
| Desktop: shared client change (mouse motion split into 127-unit frames, ordered before clicks) | host-tested; **not re-run on a Linux board yet** |
| Windows as the controller (app) | **hardware-verified on bare-metal Windows** (0.4.6, 2026-10-08, maintainer): with an adapter and a capture card, every button in the app's menu clicked through, and two boards reflashed from Windows and working afterwards. Earlier VM-verified detail is in the rows above; what those rows call untested on bare metal and was not part of this pass (the keyboard grab's edge cases, YUY2, non-US layouts) is still untested. Windows as the *target* sees a USB keyboard and mouse, and since firmware 0.2.0 also a small read-only drive (a drive letter and possibly an AutoPlay prompt); a Windows target seeing the drive has not been exercised |
| Desktop: flash the adapter (`kvmit flash`, GUI **Flash adapter…**) | **hardware-verified** on Linux with a physical board over its COM port (`kvmit flash`): verified write of bootloader, partition table, app and (firmware 0.2.0) the boot-drive image; the pairing survives a default flash and is wiped by `--erase-all`; refuses while the adapter's own USB port is plugged in (also with `--any-port`). **VM-verified** on Windows 11 (board's COM bridge passed through): the same CLI and the GUI wizard, end to end. an interrupted write was recovered by flashing again. **Hardware-verified from bare-metal Windows and from macOS** (2026-10-08): two boards reflashed from each and working afterwards. **Not exercised:** the Linux GUI wizard, a factory-fresh board (the full-erase path, run only on boards that already had firmware) |
| Firmware 0.2.0: read-only USB boot drive carrying iPXE, **off until turned on** (Adapter popup / `kvmit boot-drive`) | Protocol/dispatcher/config: **host-tested** (firmware logic tests, shared vectors, Rust parsing). **Hardware-verified** with the real adapter on a Linux host, the toggle driven from the Windows 11 VM over Bluetooth (`kvmit boot-drive`): the final firmware (app sha256 6a5d0525… (the v0.4.0 release build; later bundles are the same firmware source rebuilt, which changes the timestamp inside)) flashed over COM as four images with the pairing kept, booting with the drive off; `kvmit boot-drive on` over Bluetooth from the Windows 11 VM re-enumerated it with a read-only disk (3 interfaces) whose contents read back identical to the shipped image, a raw SCSI WRITE(10) sent at it was refused (DATA PROTECT) and the disk was unchanged; `off` returned it to two interfaces; the firmware then reports 0.2.0 (2026-10-05). **Not exercised on hardware:** the GUI button. Earlier hardware checks on a first build of the image (drive always on): enumerates beside the keyboard and mouse as a 4 MiB write-protected disk; the whole disk reads back byte-identical; mounts read-only; raw SCSI writes sent straight at the device (WRITE(10) as DATA PROTECT; WRITE(6)/(12), FORMAT UNIT, WRITE SAME, UNMAP as invalid commands) are refused and the disk is unchanged; pairing survived the new partition table. **VM-verified** (UEFI VM, Secure Boot **off**): the final image as a USB disk falls through when no key is pressed, and with a key gets an address, fetches the demo over HTTPS and boots a network Linux; and a private script on it chained to a Windows PE over HTTPS and brought it to its prompt. **Secure Boot:** the drive now carries the iPXE project's signed shim and iPXE; in a UEFI VM with the stock Microsoft keys it starts with Secure Boot on or off, runs our script, fetches over HTTPS and refuses an unsigned kernel; **no real PC with Secure Boot on has been tried, and this image has not been flashed to the adapter yet**. **Not exercised:** the GUI button and the packaged app's four-image flash (the CLI flasher was used), a real PC booting from the drive, a Windows host seeing it, legacy BIOS (unsupported) |
| Built-in OOBE script (Shift+F10) | template only, never run on a real OOBE |
| Stateful workflows (engine, app panel, `kvmit run`, saved checkpoints, reference screens) | **host-tested** against simulated targets; **VM-verified** on the first four Windows 11 25H2 setup screens (Proxmox VM, QEMU harness). The app's workflow panel was looked at on screen on Windows 11 (demo video, no adapter): setup form, reference list, secrets; not yet during a live run. No capture card or adapter has run a workflow |
| Setting up a workflow without a text editor (app: Set up your copy, Save profile; `kvmit workflow new/set/show`) | **host-tested**; run in the app and the CLI on Windows 11 (2026-11-06): a copy written with the chosen values only, comments kept, a profile change saved in place |
| Built-in Windows 11 provisioning workflow (Autopilot or Microsoft Entra join with a work account) | **template**: the work-account path **VM-verified** from the region screen to the work-or-school sign-in page (25H2, driven end to end by the workflow, 2026-11-04); both paths simulated end to end (host-tested); signing in, MFA, enrolment, the tenant check and Autopilot **not verified** |
| Screens recognised by reading their text (0.6.0: Windows OCR, Apple Vision, Tesseract on Linux) | **host-tested** (real Windows OCR output of nine setup screens as fixtures); **VM-verified** with Windows OCR: the work-account path from the region screen to the work-or-school sign-in page by text alone, through updates and a restart (Windows 11 25H2, 2026-11-07). Apple Vision and Tesseract: **built**, not yet run against setup screens |
| Sign-in read back before Enter, organisation check by reading the password page (0.6.0) | **host-tested**; **VM-verified**: a typed sign-in read back exactly, and the stop with Caps Lock on. The account check on a real password page **not verified** |
| Named laptops, a record of every live run, recovering a run cut short (0.6.0) | **host-tested** (including each crash point while a run finishes); the laptop field looked at in the app; not yet through a crash on a real run |
| Firmware 0.2.1: no pairing window at power-on once paired (bundled since 0.6.0) | **built** in the pinned ESP-IDF container and bundled; **not yet run on a board** |
| macOS as the controller (Intel) | **Host-tested** on an Intel Mac running macOS 15.8.3 with v0.8.2. The CLI reported the release version and the GUI launched. Adapter pairing and video capture on Intel await a hardware pass. |
| macOS as the controller (Apple silicon; AVFoundation capture, CoreBluetooth link and pairing, Quartz keyboard grab, flasher, recording) | **hardware-verified** on a real Mac (0.4.6, 2026-10-08, maintainer): an adapter and a live picture from an HDMI capture card, every button in the app's menu clicked through, and two boards reflashed from the Mac and working afterwards. **Not exercised:** recording with sound, the YUYV colour and capture-card-unplug cases, wheel/touchpad on a target (issues #31-#34), ISO Apple keyboards. Shipped as `kvm-it-X.Y.Z-macos-arm64.dmg` (named `-preview` up to 0.4.6); ad-hoc signed, not notarized: macOS asks you to allow it |
| Session recording (GIF / WebM through `ffmpeg`, sound opt-in) | **host-tested** only (v0.4.4: unit tests plus the encoder against a real ffmpeg on synthetic frames); **not run with a real capture card, the capture card's audio, or the GUI button on hardware** |

## Security note

kvm-it types credentials into other machines. Secrets are never logged and never persisted by default.
Read [docs/security.md](docs/security.md) before using it for anything you care about.

## Repository

| Path | Purpose |
|---|---|
| `firmware/` | ESP-IDF project (ESP32-S3, TinyUSB HID, NimBLE) |
| `protocol/` | [Wire protocol v1](protocol/SPEC.md) and generated golden vectors |
| `desktop/` | Rust workspace: `kvmit` app (CLI + GUI) and its library crates |
| `docs/` | The [docs site](https://spilloid.github.io/kvm-it/) source: UX and scripting, platform parity, architecture, hardware, security, roadmap, review log |
| `scripts/` | Containerised build, test and flash helpers |

## License

MIT. See [LICENSE](LICENSE).
