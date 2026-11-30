# Get started

> **Version note:** this guide describes 0.6. Multiple console tabs, detailed flash diagnostics and in-app pairing repair require 0.6; use the [download page](index.html#download) to check the published version.

Three things to do: **get the parts, install the app, plug in.** No toolchains, no terminal, no yak.

## 1. The parts

| Part | What to get |
|---|---|
| **The hands** | An ESP32-S3 dev board with **two** USB-C ports, labelled **COM** and **USB**. About ten bucks. We test on the YD-ESP32-23; details in the [hardware guide](hardware.md). |
| **The eyes** | A USB HDMI capture card, the cheap generic kind (it just has to be a normal USB video device). No drivers. Optional: without one you get no picture, but you can still type and click. |
| **The brain** | Your computer, on **Windows 11**, **Linux** or **macOS** (Apple silicon or Intel), with Bluetooth LE. The *target* can be anything with a USB port and an HDMI output, running anything or nothing. |

## 2. The app

**Windows 11:** download `kvmit-vX.Y.Z-windows-x64.msi` from the [download page](index.html#download) (or the [Releases page](https://github.com/spilloid/kvm-it/releases)) and
double-click it. That adds **kvm-it** to your Start menu. Prefer no installer? Grab the `.zip`, unzip it anywhere, and run
`kvmit-gui.exe`. It is one self-contained program that uses only what Windows already has.

**Linux:** download `kvm-it-X.Y.Z-x86_64.AppImage`, `chmod +x` it, run it. It wants BlueZ and the desktop libraries any
normal distro (Debian 12 / Ubuntu 22.04 or newer) already has. To flash the adapter your user must be allowed to use serial
ports: `sudo usermod -aG dialout $USER` (`uucp` on Arch), then log out and back in (the app says so if it is missing).

**macOS:** In **About This Mac**, check the chip or processor. For an Apple M-series chip, download
`kvm-it-X.Y.Z-macos-arm64.dmg`. For an Intel processor, download `kvm-it-X.Y.Z-macos-x86_64.dmg`. Open the image and drag **kvm-it** to
Applications. It is not notarized yet, so the first time macOS blocks it: open *System Settings > Privacy & Security* and
click **Open Anyway**. It asks for Bluetooth and Camera access when it first needs them; to send Cmd+Tab and friends to
the target, add kvm-it under *Privacy & Security > Accessibility* (Ctrl+Option+Esc releases capture).

> **No Rust. No Docker. No DLL scavenger hunt.** If you can double-click an installer, you are done with this step. (Building
> from source is for tinkerers: [developing.md](developing.md).)

Two small Windows things: you need a graphics driver with OpenGL 2.0 or newer (any real PC has one; the app tells you if not), and
for the video, *Settings > Privacy & security > Camera > Let desktop apps access your camera* must be on.

## 3. Flash the adapter (once, in the app)

<img src="assets/screenshots/flash-06.png" alt="The 0.6 flash window, showing bundled firmware, COM ports and pairing-preserving defaults" style="max-width:100%">

1. Plug the board's **COM** port into your PC. **Leave the other one (USB) unplugged.** That one is a real keyboard and mouse
   that takes orders from kvm-it, and plugged into the computer you are flashing from it would be typing into your own machine.
   (kvm-it refuses to flash if it spots one.)
2. Open **kvm-it**, open **Tools**, choose **Devices**, then **Flash adapter…**.
3. Choose the board's COM port, then wait for *Flashed and verified*. In 0.6, the dialog shows each write and verification stage and lets you copy diagnostics if it fails. Reconnect over Bluetooth afterward to confirm the **running** firmware version; verified flash alone does not prove the app is running.

The firmware ships inside the app, so there is nothing to download. If your adapter was already running kvm-it, its pairing
survives; if it is straight out of the bag, tick *Erase everything first* (there is no pairing to lose yet). Command-line
fans: `kvmit flash`. (Verified on boards that already had firmware; a factory-fresh board has not been through it yet, so
tell us how it goes.)

## 4. Connect the adapter

1. Unplug **COM**, then plug the adapter's **USB** port into the **target**. Powering the board from two computers at
   once has not been verified for the documented board revision.
2. Pairing-window behaviour depends on firmware: 0.2.0 opens a **15-second** window at physical power-on or RESET
   (a bonded crash/watchdog restart does not). Firmware 0.2.1 suppresses that window once paired. In either case,
   press **BOOT** briefly to open pairing for 5 minutes. See the [hardware guide](hardware.md) for the full behaviour.
3. Click **Connect**. A remembered adapter or a single available board connects directly. If several boards are nearby, choose yours under **Devices**. Connect uses the saved
   Bluetooth pairing when one exists and pairs during the BOOT window when needed. On Windows, kvm-it handles pairing
   inside the app. The CLI equivalent is `kvmit --device <adapter-id> connect`.

From then on, move the cables to the next machine and the app reconnects by itself.

## 5. Drive

![kvm-it 0.8 console showing the Connect button and a synthetic target screen](assets/screenshots/console-08.png)

The bottom edge shows the Bluetooth connection, target USB and video status. Each console tab keeps its adapter, capture card and workflow.

1. Open **Tools**, select **Devices** and choose your capture card. **Rescan** finds a card plugged in later.
2. Click **Take control** or click the picture. Your keyboard and mouse now drive the target.
3. Press **Ctrl+Shift+V** to type text from the host clipboard. **Send** contains the same action, special key combinations and a masked text field.
4. Use **Files** for the two-cable exchange drive and **Record** to capture video. Stop an active recording from the toolbar.
5. Open **Settings** to add or rename a console, change the theme or enable local agent access.

**Getting out:** press **Ctrl+Alt+Esc** (on a Mac the same keys, labelled **Ctrl+Option+Esc**). That chord is never sent to the target, so it can never get stuck over there. On Windows, and on macOS once kvm-it is allowed under *Accessibility*, keys your
PC would normally keep for itself (Win, Alt+Tab, Ctrl+Esc, Alt+F4; Cmd+Tab, Cmd+Space on a Mac) go to the target too while you are captured. On
Linux your desktop keeps its own shortcuts (Super, Alt+Tab): send those from **Send**; the app reminds you the first time you capture.

**Send** includes the chords your PC would swallow: Ctrl+Alt+Del, Win, Alt+Tab, PrintScreen and friends. (Ctrl+Alt+Del and Win+L cannot be
intercepted by any program on Windows, so this is how you send them.)


The **Type** field in **Send** types a string for you. Tick *Secret* for passwords: masked, never logged, never saved.

Under **Tools**, **Workflows** replays a setup flow such as Windows OOBE, an installer, a BIOS tour. Drop `.toml` or DuckyScript files in your scripts folder
(`~/Documents/kvm-it/scripts`), pick one, read the preview, **Dry run** it first (it types nothing), then **Run**. Abort leaves nothing
held down. More in [scripts and replay](ux.md).


Everything is also on the command line. Windows: `kvmit` (on PATH after the installer, or beside `kvmit-gui.exe` in the zip). Linux:
`./kvm-it-X.Y.Z-x86_64.AppImage cli <command>`. macOS: `/Applications/kvm-it.app/Contents/MacOS/kvmit <command>`.

```bash
kvmit scan
kvmit status
kvmit type "hello"
kvmit key ctrl alt delete
kvmit run setup.toml --dry-run
kvmit import payload.txt
kvmit flash
```

**Several adapters at once.** Run one `kvmit run` per target, each naming its own adapter and capture card. Take the card's
*key* from `kvmit video list` rather than its path: the key stays the same while a card stays in the same USB port, but
two identical cards can swap `/dev/videoN` numbers when replugged.
A script that never waits on the screen does not need `--video`. Without it, `run` uses the card you last opened in the
app if it is connected; if you never opened one, the only card connected. Otherwise (that card unplugged, several
cards, a remembered card the system names without a location) it stops and asks rather than guess. With more than one
target, always give `--video`: if one target's card is unplugged, "the only card connected" is another target's.

```bash
kvmit video list        # /dev/video2  USB3 Video  (key: USB3 Video @ usb-0000:00:14.0-1)
kvmit --device AA:BB:CC:00:00:01 run setup.toml --video "USB3 Video @ usb-0000:00:14.0-1" --yes &
kvmit --device AA:BB:CC:00:00:02 run other.toml --video "USB3 Video @ usb-0000:00:14.0-2" --yes &
wait
```

Each run is independent, with its own exit status: a failure, or stopping one process, leaves the others running. Every
adapter shares the computer's Bluetooth radio, so how many run smoothly at once has not been measured yet. A run started
in the background cannot answer prompts: give values with `--var`, and run scripts that ask for a secret or have a
`confirm` step in a terminal of their own.

## 6. Boot a machine from the network (new in 0.4.0)

The adapter can also be a tiny **read-only USB drive** with iPXE on it, so a machine with nothing on it can fetch an installer, WinPE or a rescue image over the
network, driven from your desk. **It is off until you turn it on**, so by default your target sees only a keyboard and mouse. (The setting is remembered, so it stays on across power cycles until you turn it off.)

1. In kvm-it, open **Tools**, select **Devices** and click **Turn on (restarts adapter)** under **Boot drive**. (Command line: `kvmit boot-drive on`.) The adapter restarts, so the
   target sees it re-plug, and the drive appears. Turn it off the same way when you are done.
2. With the adapter's **USB** port in the target, open the target's boot menu (usually **F12**, **F11** or **Esc** at power-on; the **Send** menu can press
   them for you) and pick the entry that says **kvm-it** (listed as a USB device, "UEFI kvm-it kvm-it HID adapter…").
3. iPXE starts and says *press any key to boot from the network*. Press a key within five seconds and it asks your network for an address and opens the iPXE
   project's public demo menu, which proves the whole path without a server of your own. (If you do nothing it exits and the target carries on with its normal boot
   order, so a target that happens to boot USB first is not hijacked.)

The drive is **read-only from the target**. Use the adapter's COM USB port on your controller to change its boot URL.

### Point the boot drive at your deployment server

1. Disconnect the adapter in kvm-it, plug its COM USB port into the controller, and open **Tools → Devices → Flash adapter → Set boot URL**.
2. Enter an HTTP or HTTPS URL to your iPXE script. For minute2win, enter the server's LAN boot endpoint, such as `http://192.168.1.50:8080/boot`, and select **Append the Ethernet MAC to the URL**.
3. Choose the adapter's COM port and select **Write boot drive**. Reconnect after the verified write and turn on **Boot drive**. On the target, select the drive in UEFI and press a key at the iPXE prompt.

For your own `autoexec.ipxe`, choose **Use iPXE script** and paste the UTF-8 script, starting with `#!ipxe` on its own line. kvm-it puts the keypress prompt before your commands. **Restore boot drive** brings back the bundled demo.

You can do the same work from the command line or through [full-control MCP](mcp.md#configure-the-usb-boot-drive).

```text
kvmit flash --boot-url http://192.168.1.50:8080/boot --append-mac
kvmit flash --boot-script autoexec.ipxe
kvmit flash --restore-boot-drive
```

The boot drive waits five seconds for a keypress. URL mode uses the target's wired Ethernet and ordinary DHCP. Custom scripts choose their own network setup and boot commands. The target can read the script, so keep credentials and one-time arming on the deployment server. For Windows installs, minute2win can fetch the WIM from a separate HTTPS image host such as Cloudflare R2.

If a target's firmware dislikes the extra drive, turn it off (the adapter goes back to presenting just a keyboard and mouse), or flash the previous firmware
from the 0.3.0 release with `kvmit flash --firmware <its firmware folder>`; your pairing is kept.

Honest limits for now: **UEFI only** (not legacy BIOS). **Secure Boot can stay on** on firmware that trusts Microsoft's third-party UEFI CA, because the drive carries the iPXE
project's signed shim and iPXE. With Secure Boot on, iPXE enforces signature requirements. The signed boot chain and Windows PE through `wimboot` were exercised in a virtual machine. Check that iPXE sees the wired adapter on each workstation model before using the USB boot path.

## 7. Set up Windows 11 with a workflow (new in 0.5.0, reads the screen since 0.6.0)

> **Prerelease beta in 0.6.** Workflows have automated tests and partial Windows VM coverage, but no end-to-end run
> on a physical laptop. Password entry, MFA, enrolment and the Autopilot path remain unverified. Use for supervised
> evaluation; the intended full path below is not a claim of verified provisioning.

A **workflow** drives Windows setup screen by screen: it recognises each screen by **reading its text** ("Is this the
right country or region?"), types only on the screen it expects, checks that the next screen arrived, and stops (typing
nothing) on anything it does not recognise. The built-in one, `windows-11-oobe-provisioning.toml`, is designed to go from the region
screen to the user's first sign-in, by **Windows Autopilot** or by **joining Microsoft Entra with a work or school
account**. Up to the work-or-school sign-in page it has run in a virtual machine; the screens after it have not yet run
on any machine. Try it on one machine, with a dry run first. The full guide, with every screen and what to do when it
stops, is [Provision Windows 11 laptops](provisioning.md); what each part of the panel is for, and which ones you can
leave closed, is [The workflow panel](workflow-panel.md).

Reading text needs nothing extra on Windows (with English among its languages) or macOS; on Linux install Tesseract
(`sudo apt install tesseract-ocr`).

1. **Make it yours.** In **Scripts…**, select **[built-in workflow] windows-11-oobe-provisioning.toml** and fill in
   **Set up your copy**: Windows Autopilot or a work or school account, your organisation's short name and sign-in
   domain (`fabrikam.com`), and whether to accept the licence terms. The method and the licence have no default.
   **Save my copy** writes your copy into the scripts folder and selects it (from a terminal:
   `kvmit workflow new windows-11-oobe-provisioning`). No text editor needed; change it later in its
   **Approved profile**.
2. **Dry run.** Reset the machine to the first setup screen and click **Dry run**: it watches the screen and sends
   nothing (no sign-in or password needed). Click through setup by hand and check that the timeline names each screen
   as you reach it.
3. **Run.** Name the laptop under **This laptop** (its asset tag or serial), enter the user's sign-in and password
   (held in memory only, never saved), tick that you reviewed the file and click **Run**. The timeline says **Your
   turn** at the steps a person must do: connect the network, approve the sign-in on a phone, choose privacy settings.
   Do those at the target; the run sees the screen move on and continues. Before the password it checks that the page
   shows that very account in your domain. Its intended handoff is Windows Hello or the desktop, for the user to take over. Every
   live run saves a record (no secrets) in `runs/` in the scripts folder.
4. **If it stops**, it says why and saves a checkpoint. Fix the target, then click **Resume** (or `kvmit run <file>
   --resume --laptop <name>`): it looks at the screen first and carries on only from the state it stopped in or the
   next one. If the app or the computer stopped mid-run, click **Recover the interrupted run** first.
   [What each stop means](provisioning.md#when-it-stops).

Where text cannot be read, screens can still be recognised from saved pictures (**Reference screens**), but a run that
checks the sign-in does not start there. From a terminal the whole run is `kvmit run <your copy>.toml --laptop <name>`.

## When something is off

- **Read the chips first.** They say which link is the problem.
- **The app will not start and shows an OpenGL message:** update the graphics driver. (A virtual machine with no GPU needs a software
  OpenGL.)
- **Video says *not opened*, or stops:** is the card plugged in, and is nothing else using it? On Windows, check the camera setting above.
- **The adapter lost power (you moved it to another machine):** leave the app open. It keeps retrying by itself and
  reconnects once the adapter is back; the chip says *not connected (retrying)* meanwhile, and there is no need to click
  Connect. (Since 0.5.0 a stuck attempt gives up after 15 s and the next one starts. Reconnecting after a real power
  cycle has not been timed on hardware yet.)
- **The adapter never appears in a scan:** press **BOOT** briefly, then scan again. Automatic power-on windows depend
  on the firmware version and whether it is already paired (see step 4). More in the
  [hardware guide](hardware.md).
- **Keys stuck on the target:** Open **Tools**, select **Devices** and click **Release all keys**. If the app crashes, the adapter lets go of everything by
  itself within a few seconds (designed that way; not yet verified on hardware).
- **The target does not offer a "kvm-it" boot entry, or says "Access Denied":** the boot drive is UEFI-only. If it refuses the signed shim, that firmware does not
  trust Microsoft's third-party CA (some locked-down machines); tell us the model. "Security Policy Violation" after iPXE starts means the thing you chained to is not
  signed (see step 6).
- **Flashing says an Espressif USB device is plugged in:** that is the safety check. Unplug the board's **USB** port (and any other ESP
  board) from this computer; keep only **COM**.

## Several targets in one console (0.6)

Open **Settings** and choose **Add console**. Name the new tab and click **Connect**. Open **Tools**, then **Devices**, to select
its HDMI capture card. Repeat for each target. Each tab shows its connection and reported firmware
version, and keeps its own video, script and workflow. Assignments are remembered when you reopen the app.

Release captured input with **Ctrl+Alt+Esc** (**Ctrl+Option+Esc** on a Mac), then select another tab. The console waits
for the previous target's queued manual input and release-all before switching. Scripts already running in another
tab continue there; a tab says **needs attention** when a run is waiting for your answer. An adapter or capture card
already used by another console cannot be selected. To move a card, stop its run/recording and choose **Close capture
device** first. To remove a console, disconnect its adapter and stop its run/recording first.

**Devices** under **Tools** shows running firmware, the firmware included with the app, protocol version, target USB and
held-input/link counters. A missing status reply is shown as waiting, rather than retaining a stale successful status.
The same panel shows the measured response time and when the status was last checked.

If **Connect** finds a saved pairing but cannot open the link, **Devices** can offer **Repair pairing…**.
Tap **BOOT** on that board. When the LED flashes blue, choose **Replace pairing and connect**. kvm-it
replaces the saved pairing for that specific board. Windows and Linux support this in the app. On macOS, remove the
device in **System Settings > Bluetooth**, then return to **Connect**. The CLI repair command requires the exact ID
in `kvmit --device <adapter-id> repair-pairing`.

On macOS, replugging a paired adapter uses automatic reconnect. Use Bluetooth System Settings to forget an adapter only when you intend to pair it again.

**Flash adapters** shows the chosen COM port and USB serial, image firmware version, speed, board MAC, exact write and
verification stages, elapsed time and **Copy flash diagnostics**. After success, **Flash another board** returns to
the port list. Flash success means the flash checksums match; reconnect over Bluetooth to check the running firmware.
Disconnect the console links and stop their runs before flashing. **Try again** preserves pairing/settings by default;
full erase is a separate choice that also removes pairing. If a transfer times out, a 115200-baud retry is available.

## Treat it with care

kvm-it types into other machines, including credentials. Read the [security model](security.md) before you point it at anything you
care about.

### Clipboard and file exchange (0.8.0)

While controlling the target, **Ctrl+Shift+V** types text copied on the host. Open **Files** for two-cable transfer through the target’s file manager. See [Clipboard and files](clipboard-and-files.md).
