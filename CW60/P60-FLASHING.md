# P60 keyboard: flashing guide

## What's in this package

| File | What it is |
|---|---|
| `P60_via.bin` | **Recommended firmware.** You can remap keys in the browser with VIA, with no reflashing. |
| `P60_default.bin` | The same layout, but fixed. Use it only if you don't want VIA. |
| `P60_via.json` | The keyboard definition that VIA needs (see step 4). |

Flash **one** of the two `.bin` files. Whichever you flash replaces what was on the keyboard before.

---

## 1. Put the keyboard into bootloader (flashing) mode

Use any of these methods:

- **Reset button on the PCB** (use this for the first flash of a new board): with the keyboard plugged in, press the button once and let go.
- **Once this firmware is installed:**
  - Hold **Esc** while plugging in the USB cable, or
  - Press **Fn + \\** (Fn is the key between right GUI/Win and right Ctrl).

In bootloader mode the keys stop typing. This is normal.
The computer sees a device called **"STM32 BOOTLOADER"**.

---

## 2. Flash: Windows or macOS (QMK Toolbox, easiest)

1. Download QMK Toolbox from https://github.com/qmk/qmk_toolbox/releases and install it.
   - **Windows:** on first launch, accept the prompt to install drivers. This is needed once.
   - **macOS:** install the `.pkg`. If macOS blocks the app, allow it in System Settings → Privacy & Security.
2. Open QMK Toolbox. Click **Open** and select `P60_via.bin`.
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
dfu-util -a 0 -d 0483:df11 -s 0x08000000:leave -D P60_via.bin
```

- **Linux "permission denied" or "no device found":** run the command with `sudo`.
- **Message at the end like `Error during download get_status`:** this is harmless with STM32 chips, if the
  progress bar reached 100% / "Download done". Unplug and replug the keyboard.

---

## 3. Test the keys

Open https://config.qmk.fm/#/test (or VIA → Key Tester) and press every key.
Also check that Caps Lock turns the Caps Lock key's LED on and off.

## 4. Remap keys with VIA (`P60_via.bin` only)

This board is not in VIA's built-in list, so VIA needs the definition file once:
1. Open https://usevia.app in **Chrome or Edge**. Firefox and Safari don't support WebHID.
2. Go to **Settings** and turn on **Show Design tab**.
3. On the **Design** tab, click **Load** and choose `P60_via.json`.
4. Go to **Configure** and click **Authorize device**. Pick **P60**.
5. Under **Layouts**, choose the options that match how the board is built:
   - ISO Enter
   - Split Left Shift
   - Split Right Shift
   - Bottom Row: 6.25U or 7U

   Then remap keys. Changes save on the keyboard straight away.

Linux note: if VIA can't see the keyboard, it needs permission to open the USB device. The command below adds a udev rule for that; run it once, then replug the keyboard:
```
echo 'KERNEL=="hidraw*", ATTRS{idVendor}=="feed", ATTRS{idProduct}=="5060", MODE="0660", TAG+="uaccess"' | sudo tee /etc/udev/rules.d/60-p60.rules
sudo udevadm control --reload-rules
```

---

## Default keymap

**Base layer:** standard 60% layout. It works with ANSI or ISO, and with a 6.25U or 7U bottom row.
- **Bottom row:** Ctrl, Win/Cmd, Alt, Space, Alt, Win/Cmd, **Fn**, Ctrl.
- **Split right shift:** the small key right of Shift is also **Fn**.
- **7U bottom row:** there is no right Alt key. The key left of Fn is Win/Cmd; change it in VIA if you want Alt.
- **Split backspace:** both keys act as Backspace. The PCB wires them together.

**Fn layer:**
- **Number row:** Esc = `` ` ``, 1–= = F1–F12, Backspace = Delete.
- **Arrows:** I = Up, J = Left, K = Down, L = Right.
- **Navigation:** U = PgUp, O = PgDn, H = Home, B = End.
- **Right side:** P = Print Screen, [ = Scroll Lock, ] = Pause, ; = Insert, ' = Delete.
- **Bottom-right letters:** N = Mute, M = Vol−, , = Vol+, . = Previous track, / = Next track, Right Shift = Play/Pause.
- **\\:** bootloader mode (for reflashing).

## If something goes wrong

The keyboard can't be bricked by a bad flash. The bootloader is built into the chip.
1. Press the reset button to get back into bootloader mode.
2. Flash again.

| Problem | What to try |
|---|---|
| QMK Toolbox shows no "DFU device connected" line | Try another USB cable or port; some cables are charge-only. On Windows, re-run the driver install from Tools → Install Drivers. |
| Some keys don't work | Check those switches' solder joints. Keys that fail together in one row or column suggest a matrix trace or diode problem. Note which keys and send the list back. |

---

## Optional: flashing with an ST-Link

**You don't normally need this.** USB flashing (step 2) always works, even after a failed flash. Use an ST-Link only
if USB flashing stops working.

**Hardware:**
- **ST-LINK V2** USB stick.
- **Handheld pogo-pin probe:** 2.54 mm, double row, 5P (2×5).
- **Female-to-female jumper wires**, if the probe's wires don't plug straight onto the ST-Link.

**Where to connect:** the debug connector is **J3**, a block of 10 holes (2 rows of 5) on the board.
The hole with the **square pad** is pin 1. The holes are numbered in pairs:

```
 pin 1 (square) ■ ● pin 2
          pin 3 ● ● pin 4
          pin 5 ● ● pin 6
          pin 7 ● ● pin 8
          pin 9 ● ● pin 10
```

From either side of the board: the odd pins (1, 3, 5…) are in the same row of 5 as the square pad. Pin 2 is next to
pin 1 in the other row, and pin 4 is next to pin 3.

| J3 pin | Connect to ST-Link pin |
|---|---|
| 2 | **SWDIO** |
| 4 | **SWCLK** |
| 3 | **GND** |
| 1 (square pad) | **Nothing.** Leave the ST-Link's 3.3V pin unconnected. |
| 5–10 | Nothing |

Before the first use, find out which probe wire goes to which pin. Touch each probe pin and wire end with a
multimeter on continuity (beep) mode. Then wire them up using the table.

**Flashing:**
1. Plug the keyboard into the computer with its USB cable. This powers it.
2. Plug the ST-Link into the computer. Press the probe firmly and straight onto J3, so all 10 pins sit in the holes.
3. Install and open **STM32CubeProgrammer** (free, from st.com).
4. Choose **ST-LINK** (top right). Set **Port: SWD** and **Reset mode: Software reset**, then click **Connect**.
5. Go to **Erasing & Programming**. Choose `P60_via.bin` and set **Start address** to **0x08000000**.
6. Click **Start Programming**. Keep the probe still until it reports success (a few seconds).
7. Click **Disconnect**, then unplug and replug the keyboard.
