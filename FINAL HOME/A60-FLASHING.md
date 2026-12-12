# A60 keyboard: flashing guide

## What's in this package

| File | What it is |
|---|---|
| `A60_via.bin` | **Recommended firmware.** You can remap keys in the browser with VIA, with no reflashing. |
| `A60_default.bin` | The same layout, but fixed. Use it only if you don't want VIA. |
| `A60_via.json` | The keyboard definition that VIA needs (see step 4). |

Flash **one** of the two `.bin` files. Whichever you flash replaces what was on the keyboard before.

---

## 1. Put the keyboard into bootloader (flashing) mode

Use any of these methods:

- **Reset button on the PCB** (use this for the first flash of a new board): a short press resets the keyboard. **Press and hold** it for a couple of seconds,
  then release, to enter bootloader mode. If the computer doesn't detect it, try again and hold for longer.
- **Once this firmware is installed:**
  - Hold **Esc** while plugging in the USB cable, or
  - Press **Fn + \\** (Fn is the 1U key to the right of Right Shift).

In bootloader mode the keys stop typing and the backlight is off. This is normal.
The computer sees a device called **"STM32 BOOTLOADER"** (USB ID `0483:df11`).

---

## 2. Flash: Windows or macOS (QMK Toolbox, easiest)

1. Download QMK Toolbox from https://github.com/qmk/qmk_toolbox/releases and install it.
   - **Windows:** on first launch, accept the prompt to install drivers. This is needed once.
   - **macOS:** install the `.pkg`. If macOS blocks the app, allow it in System Settings → Privacy & Security.
2. Open QMK Toolbox. Click **Open** and select `A60_via.bin`.
3. Put the keyboard into bootloader mode (step 1). The log should show a yellow line:
   `STM32 DFU device connected`.
4. Click **Flash**. Wait for `Flash complete` (a few seconds).
5. If the keyboard doesn't restart on its own, unplug it and plug it back in.

## 2 (alternative). Flash: Linux or macOS command line (dfu-util)

Install dfu-util:
- **Debian/Ubuntu:** `sudo apt install dfu-util`
- **Fedora:** `sudo dnf install dfu-util`
- **Arch:** `sudo pacman -S dfu-util`
- **macOS:** `brew install dfu-util`

Put the keyboard into bootloader mode, then run this from the folder with the files:

```
dfu-util -a 0 -d 0483:df11 -s 0x08000000:leave -D A60_via.bin
```

- **Linux "permission denied" or "no device found":** run the command with `sudo`.
- **Message at the end like `Error during download get_status`:** this is harmless with STM32 chips, if the
  progress bar reached 100% / "Download done". Unplug and replug the keyboard.

## 2 (alternative). STM32CubeProgrammer (any OS)

If the methods above don't work, use ST's own tool:
1. Set the connection type to **USB** and click **Connect**.
2. Open `A60_via.bin` and set the start address to **0x08000000**.
3. Click **Download**, then disconnect and replug the keyboard.

---

## 3. Test the keys

Open https://config.qmk.fm/#/test (or VIA → Key Tester) and press every key. Also check these:
- Caps Lock lights an indicator LED.
- The backlight works: Fn + the top macro key turns it on and off.

## 4. Remap keys with VIA (`A60_via.bin` only)

This board is not in VIA's built-in list, so VIA needs the definition file once:
1. Open https://usevia.app in **Chrome or Edge**. Firefox and Safari don't support WebHID.
2. Go to **Settings** and turn on **Show Design tab**.
3. On the **Design** tab, click **Load** and choose `A60_via.json`.
4. Go to **Configure** and click **Authorize device**. Pick **A60**.
5. Under **Layouts**, choose the options that match how the board is built:
   - Split Backspace
   - 2.75U Right Shift
   - 2.25U Left Space

   Then remap keys. Changes save on the keyboard straight away.

Linux note: if VIA can't see the keyboard, it needs permission to open the USB device. The command below adds a udev rule for that; run it once, then replug the keyboard:
```
echo 'KERNEL=="hidraw*", ATTRS{idVendor}=="feed", ATTRS{idProduct}=="a060", MODE="0660", TAG+="uaccess"' | sudo tee /etc/udev/rules.d/60-a60.rules
sudo udevadm control --reload-rules
```

---

## Default keymap

**Base layer:** standard Alice layout with these extras:
- **Left macro keys** (top to bottom): PgUp, PgDn, Home.
- **Split backspace:** the left key is `` ` `` and the right key is Backspace. With a 2U backspace, it is just Backspace.
- **Bottom row:** Ctrl, Alt, Space, GUI (Win/Cmd), Space, Alt, Ctrl.
- **1U key right of Right Shift:** **Fn**.

**Fn layer:**
- **Number row:** Esc = `` ` ``, 1–= = F1–F12, Backspace = Delete.
- **Arrows:** I = Up, J = Left, K = Down, L = Right.
- **Navigation:** U = PgUp, O = PgDn, H = Home, B = End.
- **Right side:** P = Print Screen, [ = Scroll Lock, ] = Pause, ; = Insert, ' = Delete.
- **Bottom-right letters:** N = Mute, M = Vol−, , = Vol+, . = Previous track, / = Next track, Right Shift = Play/Pause.
- **Macro keys:** backlight on/off, brightness step, breathing.
- **\\:** bootloader mode (for reflashing).

## If something goes wrong

The keyboard can't be bricked by a bad flash. The bootloader is built into the chip.
1. Hold the reset button to get back into bootloader mode.
2. Flash again.

This board has no debug connector, so an ST-Link programmer can't be used with it. USB is the only flashing method,
and it is all you need. The 8-hole header near the chip (labelled MISO, SCK, MOSI…) is for add-on modules, not programming.

| Problem | What to try |
|---|---|
| QMK Toolbox shows no "DFU device connected" line | Try another USB cable or port; some cables are charge-only. On Windows, re-run the driver install from Tools → Install Drivers. |
| Some keys don't work | Check those switches' solder joints. Keys that fail together in one row or column suggest a matrix trace or diode problem. Note which keys and send the list back. |
