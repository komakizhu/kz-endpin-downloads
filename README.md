# KZ EndPin

KZ EndPin keeps a chosen device or Rack at the end of its Ableton Live track or Rack chain. It follows device order changes as you add or move effects.

[Download the latest release](https://github.com/komakizhu/kz-endpin-downloads/releases/latest)

## Install

Use Ableton Live 12 with Max for Live. The MIDI and Audio editions were checked in Live 12.3.5 on macOS.

- **KZ EndPin.amxd** goes on an empty MIDI track, before an instrument, or inside a MIDI Effect Rack chain.
- **KZ EndPin Audio.amxd** goes on an audio track, after an instrument, or inside an Audio Effect Rack chain.

Place the device and your target on the same track or inside the same Rack chain. Open **Target device** and select the device or Rack to pin. Select **Choose a device** to clear the selection.

In a nested Rack, EndPin works on the chain it sits in. Moving EndPin alone to another track or chain clears the selection.

When updating an existing setup, replace the installed device at its original path so saved Live sets can find it.
