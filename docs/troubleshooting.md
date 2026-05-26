# Troubleshooting

## Status reads "No FTDI device enumerated"

The D2XX driver isn't seeing the device. Common causes:

- **Device unplugged or USB cable bad.** Try a different USB port, ideally directly on the motherboard rather than through a hub.
- **VCP driver has claimed the device exclusively** (Linux/macOS).
  - **Linux:** `sudo rmmod ftdi_sio` to unload the VCP driver, then pulse `Reopen`.
  - **macOS:** older versions of the FTDI VCP kext can grab the device. Restart TouchDesigner after plugging in.
- **Stale handle from another process.** If you just closed QLC+, OLA, or another DMX tool, give the driver a moment to release the device, then pulse `Reopen`. If that fails, unplug and replug.
- **Counterfeit FTDI chip.** Some cheap clones return weird statuses. They typically still work but may need the older 2014-vintage FTDI drivers (Google "FTDI counterfeit driver").

## Status reads "FT_Open failed status=N"

| Status code | Meaning | Fix |
|---|---|---|
| 1 | Invalid handle | Pulse Reopen |
| 2 | Device not found | See above (no device enumerated) |
| 3 | Device not opened | Driver is failing internally — try latest FTDI driver |
| 4 | I/O error | Bad USB cable, marginal hub, or device is faulty |
| 5 | Insufficient resources | Another process has the device — close it |
| 6 | Invalid parameter | Bug in the driver — file an issue with the version info |

## DMX activity LED stays dark on the decoder

You're sending data but the decoder isn't seeing valid DMX:

- **XLR wiring crossed.** DMX uses RS-485 differential. Pin 2 is D−, pin 3 is D+ — getting them backwards results in inverted signal that decoders reject.
- **Frame too short.** Bump `Frame Size` to at least 24, ideally 100+. Some decoders won't lock on frames below a threshold.
- **Termination missing.** A 120Ω terminator at the far end of a long DMX run helps. Single decoder over a short cable usually doesn't need one.
- **Decoder is in standalone / auto mode.** Many cheap RGB decoders have a button to cycle between DMX mode, color-cycle test mode, and constant-on mode. If the button selected the wrong mode, the DMX input is ignored.

## "FTD2XX.dll not found"

The D2XX runtime isn't installed (Windows) or isn't on the library search path (Linux/macOS). On Windows, install the [FTDI VCP + D2XX combined package](https://ftdichip.com/drivers/d2xx-drivers/). The component looks for `ftd2xx.dll`, `FTD2XX.dll`, or `ftd2xx64.dll` on the system path.

On macOS / Linux you may need to symlink the library into a discoverable location or update the search list in `driver_exec`.

## Strip flickers / DMX values feel laggy

- **Frame rate too low.** Bump it to 40 Hz. Below 30 Hz can be visible as flicker on fades.
- **Source CHOP is time-dependent and TD is dropping frames.** Check your project's overall cook time. If TD is below 30 fps, DMX output rate drops with it.
- **OS scheduling jitter.** The BREAK signal is generated via `time.sleep(120µs)` which is OS-dependent. On a heavily loaded system the actual sleep can be much longer, slightly off-spec. Most decoders tolerate this; some are picky. Increase `Frame Size` to give the decoder more locking signal.

## "device in use" but no other app is open

The FTDI driver sometimes holds a stale handle after a process crash. **Pulse Reopen**, and if that doesn't recover, unplug and replug the USB cable. As a last resort, restart TouchDesigner.

## Multiple universes / multiple devices

Open separate instances of the component, each pinned to a specific FTDI serial via the `FTDI Serial Number` parameter. Run them in parallel; each manages its own handle independently. Don't try to drive two universes from one Open DMX USB — the device is single-port.
