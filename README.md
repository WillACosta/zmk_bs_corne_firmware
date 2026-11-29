## BleCorne ZMK Firmware

This is my custom [ZMK](https://zmk.dev/) keymap config for the **low profile** Corne (3x6+3) wireless keyboard.

<img src="./docs/assets/blecorne.JPEG" style="border-radius: 10px"/>

> [!TIP]
> 📸 Browse the **[keyboard build gallery](https://willacosta.github.io/zmk_bs_corne_firmware/gallery/)** for more photos of the build!

## Highlights of this build

- Wireless PCB from BoardSource
- Low-profile aluminum case (also from BoardSource)
- NuPhy low-profile nSA keycaps
- Gateron Low Profile 3.0 Blush Silent switches (they are incredible btw)
- Anodized aluminum top plates (manufactured through JLCCNC)

> I've posted about it on Reddit, [check it out](https://www.reddit.com/r/ErgoMechKeyboards/comments/1tvyr2r/comment/osqpd7x/?screen_view_count=2).

![Current keymap](keymap-drawer/blecorne.svg)

## Hardware Information

### Expansion Pinout

The 8-pin header on each side (identical, not mirrored) is read from left to right. These are perfect for screens (nice!view / e-ink) or custom hardware.

| Pin | GPIO | Note |
| --- | --- | --- |
| 1 | 0.07 |  |
| 2 | 0.21 |  |
| 3 | 0.12 |  |
| 4 | 0.23 |  |
| 5 | VCC | Switched via pin 0.31 |
| 6 | GND |  |
| 7 | 0.19 |  |
| 8 | 0.05 |  |

---

### Battery

I'm using a 601530 315mAh LiPo battery on each half. The keyboard lasts for over a month with constant usage. Note that I use some power saving config provided by ZMK:

```toml
CONFIG_ZMK_SLEEP=y
CONFIG_ZMK_IDLE_SLEEP_TIMEOUT=3600000 # Go to sleep after 1h
...
```

## Aluminum Plates

I've designed the top aluminum plates based on the original plate for the Unicorne which is open-source, but BoardSource doesn't provide the files for their SMT Wireless PCB. So I had to come up with the measurements by myself.

<img src="./docs/assets/blecorne_plates.png" style="border-radius: 10px"/>

I've [open-sourced](https://github.com/WillACosta/boardsource-wireless-plate-files) the KiCad files, so you can try them if you own a BoardSource PCB.

> **Note that these plates are ONLY compatible with the BoardSource Unicorne case**, but you can of course use them with other cases if you modify the layout. I have tested them with a sandwich case and they worked well.

## Flashing instructions

- Fork this repository
- Go to the [ZMK Keymap Editor](https://nickcoutsos.github.io/keymap-editor/), connect your GitHub Account, then give permissions to the cloned repository.
- Save your layout, then go to the GitHub Actions tab and wait for the _firmware_ build process to finish.
- Download the `.zip` file and extract the files.

> You will notice that we have three files with the `.uf2` extension, we'll use them to flash the new firmware.

- Turn off the keyboard half, plug it in with the USB-C cable, and reset the keyboard by pressing the "reset button" twice, or use a pre-defined "&bootloader" behavior.
- The MCU will be recognized by the computer as an external drive, copy and paste the appropriate `.uf2` file to it, the device will disconnect automatically after the flashing process.
- Do the same thing to the other half.

> [!NOTE]
> Sometimes a message might be shown after flashing the keyboard with the `.uf2` files, but generally it can be ignored. This happens because the flash process finishes and the microcontroller unmounts automatically before the OS knows whether the process was successful. See the [troubleshooting section](https://v0-3-branch.zmk.dev/docs/troubleshooting/flashing-issues) of ZMK for details.

> If the halves do not communicate with each other after the flashing process, you may need to turn on the halves and press the "reset button" on both halves at the same time, so they can synchronize.

> For further information go to the [official documentation](https://v0-3-branch.zmk.dev/docs/user-setup#flashing-uf2-files) for ZMK.

### BLE Dongle mode

1. Flash the current Corne firmware and use a Prospector Trimode Receiver image built for `BLE Corne`, the keyboard’s Bluetooth name. The Prospector CI artifact includes an image for this Corne. [Prospector build and recovery guide](https://github.com/WillACosta/prospector/blob/feat/trimode-receiver/firmware/README.md)
2. Before powering Prospector for first pairing, wake both Corne halves and open the **dev** layer by holding the middle left thumb key, then the middle right thumb key. Tap the key at the base-layer **G** position to select BLE slot **4**. If you paired or tried to pair this slot with an earlier image, tap **Esc** (the base-layer Shift/Esc position) on **dev** to clear only that slot. If Prospector was previously paired, clear its bond with the Prospector recovery UF2 before flashing the receiver image. Keep slot 4 selected while pairing.
3. On **dev**, tap **X** to prefer BLE, then connect Prospector with a USB data cable, double-tap its reset button, and copy the UF2 to its bootloader drive. Wait for **Keyboard connected** and **USB ready**, then type. If pairing times out, unplug and reconnect Prospector to reopen its two-minute pairing window.

| To use | On the **dev** layer |
| --- | --- |
| Prospector | Tap **G** for slot 4, then **X** for BLE. |
| Direct Bluetooth | Tap **A**, **S**, **D**, or **F** for slots 0–3, then **X** for BLE. |
| Direct USB | Connect the left half to the computer and tap **Z** for USB. |

Keep both halves on during pairing. If the receiver shows **USB not ready** after the keyboard connects, try a known USB data cable and a direct computer port.

### Intermittent right-half connection

The left half is the split **central** and the right half is the BLE **peripheral**. A right-half dropout is therefore normally the inter-half BLE connection, not the Bluetooth connection to the computer. The normal firmware uses ZMK's connection-stability setting (1M PHY), maximum nRF52840 transmit power, and the HolyIOT module's built-in 32 kHz crystal.

If the right half still drops out, first confirm that it does so while both halves are fully charged and close together. Then flash `reset_left` and `reset_right`, flash the regular left/right firmware again, and reset both halves at roughly the same time. This clears and recreates the stored split bond; ordinary firmware flashing does not clear it.

The workflow also builds `bs_corne_left_debug` and `bs_corne_right_debug`. Flash these only to capture a recurrence over USB: they expose a USB serial log and consume more power. On macOS, connect with `cu -l /dev/tty.usbmodem*` after identifying the device with `ls /dev/tty.usbmodem*`. While testing over USB, select BLE output with **X** on the **dev** layer if keystrokes need to continue going to the paired host. Logs that show the peripheral disconnecting implicate the split link; a host-only disconnect with a still-working right half implicates the host adapter/profile instead.
