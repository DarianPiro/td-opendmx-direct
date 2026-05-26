# Usage

## Basic flow

1. Build a CHOP whose channels carry your DMX values as floats in the range **0..255** (not 0..1 — the component takes the value as-is, rounds, and clamps).
2. Set the component's `Source CHOP` parameter to point at that CHOP.
3. Make sure `Active` is on. The device opens automatically on the next frame.

## Channel mapping

The `Channel Map` parameter controls how source channels map to DMX slots.

### Default: sequential

If `Channel Map` is empty, the i-th source channel becomes DMX slot `i+1`:

```
Source CHOP:    [val0, val1, val2]
Channel Map:    ""  (empty)
→ DMX:          slot1=val0, slot2=val1, slot3=val2
```

### Explicit mapping

A comma-separated list of 1-based DMX slot numbers, one per source channel:

```
Source CHOP:    [val0, val1, val2]
Channel Map:    "1, 5, 10"
→ DMX:          slot1=val0, slot5=val1, slot10=val2
```

### Replication (`+`)

Use `+` between slot numbers to send the same source channel to multiple DMX slots — useful when one logical signal drives several outputs on a multi-channel decoder:

```
Source CHOP:    [brightness]
Channel Map:    "1+4+7+10"
→ DMX:          slot1, slot4, slot7, slot10 all = brightness
```

Mix and match:

```
Source CHOP:    [audio, motion]
Channel Map:    "1+4, 5"
→ DMX:          slot1=audio, slot4=audio, slot5=motion
```

## Frame settings

- **Frame Rate** — how many DMX frames per second the component sends. The DMX-512 protocol max is ~44 Hz. The default of 40 Hz works with all decoders. Lower values reduce CPU; higher values are unnecessary.
- **Frame Size** — total number of DMX slots in the frame. Slots beyond your mapped channels are zero-padded. Most cheap decoders need at least 24 slots before they recognize a valid frame; 512 is the protocol maximum.

## Specifying a device

If you have multiple FTDI devices plugged in, set **FTDI Serial Number** to the exact serial of the device you want (visible in QLC+'s Inputs/Outputs tab, or via `FT_PROG` from FTDI). Leave empty to use the first device found.

## Recovering from a stuck device

The FTDI driver occasionally gets into a state where `FT_Open` returns "device not found" even though the device is physically connected. This usually happens after another process closed the device or after a script edit interrupted an active connection.

Pulse the **Reopen** parameter to force the component to drop its handle and re-attempt the open. If that doesn't recover it, physically unplug and replug the USB cable.

## Multiple instances

You can drop more than one copy of the component into your project — for example, to drive multiple universes from one machine if you have multiple FTDI devices. Use the **FTDI Serial Number** parameter on each instance to pin it to a specific device. Two instances pointed at the same device will fight for the handle; the second one to try will fail.

## Status messages

Watch the **Status** parameter (read-only) for live state:

- `init` — the component just loaded, no attempt yet
- `connected (N devices visible)` — happy state
- `inactive` — `Active` toggle is off, device released
- `No FTDI device enumerated (try unplug/replug; check VCP vs D2XX)` — driver doesn't see the device
- `FT_Open failed status=N` — see troubleshooting for status code meanings
- `FTD2XX.dll not found` — D2XX runtime not installed
- `send error: ...` — write failed mid-frame, handle was released. Next frame will re-attempt open.
