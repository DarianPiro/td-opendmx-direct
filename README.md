# td-opendmx-direct

A TouchDesigner component for driving the **Enttec Open DMX USB** directly via the FTDI **D2XX** driver. Works around TouchDesigner's built-in serial-DMX implementation, which doesn't produce valid DMX timing for this device on most setups.

## Why this exists

TouchDesigner ships with a `dmxoutCHOP` that has an "Enttec Generic Serial" mode intended for the Open DMX USB. In practice this mode often fails to generate the strict BREAK / MAB timing the DMX-512 protocol requires when running through the FTDI VCP driver, and decoders ignore the signal completely (DMX activity LED stays dark, even though TD reports the port open).

This component bypasses that path entirely. It loads `FTD2XX.dll` via `ctypes` and talks to the FTDI chip the same way [QLC+](https://www.qlcplus.org/), [OLA](https://www.openlighting.org/ola/), and Enttec's own tools do — opening the device, setting baud / 8N2, generating the BREAK with `FT_SetBreakOn` / `FT_SetBreakOff`, then writing the 513-byte frame. Result: reliable DMX-512 output from inside TouchDesigner with no extra software.

## Status

Tested on Windows 10/11 with a genuine Enttec Open DMX USB and clone OEM boards (FT232R-based). Should also work on macOS and Linux with minor driver changes — see `docs/troubleshooting.md`.

## Quick start

1. Install the FTDI **D2XX** runtime ([download](https://ftdichip.com/drivers/d2xx-drivers/)). Most Windows installs already have it (it ships with the VCP package).
2. Plug in your Enttec Open DMX USB.
3. Drag `opendmx_direct.tox` into your TD project.
4. Set the **Source CHOP** parameter to any CHOP whose channel values you want sent out as DMX (channels are interpreted as float 0..255).
5. The component will auto-connect to the first available FTDI device and start sending at 40 Hz.

See `docs/usage.md` for the full parameter reference, and `examples/basic_example.toe` for a working slider→DMX demo.

## Parameters

| Parameter | Type | Default | Purpose |
|---|---|---|---|
| `Active` | Toggle | On | Master enable. When off the device is released. |
| `Source CHOP` | CHOP ref | (empty) | Where DMX values come from. Channel 0 → DMX slot 1, etc. (or remapped via Channel Map). |
| `Channel Map` | String | `""` | Empty = sequential (`src[i]` → DMX `i+1`). Else comma-separated 1-based DMX channel numbers. Use `+` to replicate one source onto multiple DMX channels (e.g., `"1+4, 5"`). |
| `Frame Rate` | Int (1..44) | 40 | DMX refresh rate. 44 Hz is the protocol max. |
| `Frame Size` | Int (24..512) | 24 | Number of DMX slots per frame. Some decoders require ≥24. |
| `FTDI Serial Number` | String | `""` | Empty = open first available device. Else open by exact serial (e.g., `AL00DDW6`). |
| `Reopen` | Pulse | — | Force re-open. Use after unplug/replug or when device gets stuck. |
| `Status` | String (read-only) | — | Live state: `connected`, `FT_Open failed status=N`, `No FTDI device enumerated`, etc. |

## License

MIT. See `LICENSE`.

## Credits

The D2XX BREAK/MAB approach is based on the implementation used by [QLC+](https://www.qlcplus.org/). The TouchDesigner integration was developed by [Darian Pirowhedayati](https://github.com/DarianPiro) for a live audio-visual performance project and extracted as a reusable component.

## Contributing

Issues and pull requests welcome at [github.com/DarianPiro/td-opendmx-direct](https://github.com/DarianPiro/td-opendmx-direct).
