# Installation

## Requirements

- **TouchDesigner** 2023.x or newer (tested on 099.2023.12370 and later)
- **Enttec Open DMX USB** (or compatible FT232-based DMX adapter)
- **FTDI D2XX driver** installed on your system

## Windows

1. Plug in your Enttec Open DMX USB. Windows should detect it automatically.
2. Open **Device Manager** → **Universal Serial Bus controllers**. Look for:
   - `USB Serial Converter` → FTDI driver present ✓
3. Also under **Ports (COM & LPT)** you'll likely see a `USB Serial Port (COMxx)` entry — that's the VCP (Virtual COM Port) driver. The D2XX driver coexists with it on Windows and is what this component uses.
4. If neither entry appears, install the latest driver from [ftdichip.com](https://ftdichip.com/drivers/d2xx-drivers/) — the combined VCP+D2XX package is recommended.

## macOS

1. Apple ships with FTDI VCP driver built into macOS, but the D2XX runtime is separate. Install from [ftdichip.com](https://ftdichip.com/drivers/d2xx-drivers/) (download the `.dmg`).
2. You may also need to allow the FTDI kext in **System Preferences → Security & Privacy**.
3. The component will look for `libftd2xx.dylib`. Edit `driver_exec` if the library lives at a non-standard path.

## Linux

1. Install `libftd2xx` from FTDI's site or your package manager.
2. You'll likely need to blacklist `ftdi_sio` (the kernel VCP driver) so D2XX can claim the device:
   ```
   sudo rmmod ftdi_sio
   ```
3. Add yourself to the `dialout` group (or equivalent) for non-root device access.

## Installing the component into your project

1. Open or create your TouchDesigner project.
2. Drag `opendmx_direct.tox` from File Explorer into the TD network.
3. The component appears as a baseCOMP with its custom parameters on the right-hand pane.
4. Configure the `Source CHOP` parameter and you're done.

## Verifying the install

After dropping the .tox into a project and pointing `Source CHOP` at a CHOP with at least one channel:

- Check the **Status** parameter on the COMP. It should read `connected (1 device visible)` or similar.
- Watch the DMX activity LED on your decoder/fixture — it should flicker, indicating DMX frames are arriving.
- If Status reads `No FTDI device enumerated`, see [troubleshooting.md](troubleshooting.md).
