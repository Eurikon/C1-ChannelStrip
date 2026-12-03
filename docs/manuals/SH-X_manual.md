# SH-X

**Twisted Cable — C1 Channel Strip**

Version 2.1.6 · Updated 02-12-2026

SH-X is a 3 HP CV expander for [SHAPE](SHAPE_manual.md). Place it immediately to the right of that module, with no module between them. The connection mark turns amber when the matching parent is detected. It has CV inputs only; audio remains patched through the parent.

## Inputs

| Panel label | Function |
|-------------|----------|
| THRES | Adds `(voltage / 10) × amount × 60 dB`; threshold is clamped to −60…0 dB |
| SUST | Adds `(voltage / 10) × amount × 300 ms`; hold time is clamped to 0…300 ms |
| RELS | Adds `(voltage / 10) × amount × 3.9 s`; release is clamped to 0.1…4 s |
| HARD GATE | Above 1 V, enables hard gating; there is no amount control |

## Amount controls

Amount knobs are bipolar attenuverters: center is 0%, clockwise applies positive modulation and counter-clockwise inverts it. They initialize at zero, so turn up the relevant amount after connecting a cable. Parameter CV is smoothed and the final control value is limited by the parent.

## Hard Gate control

The HARD GATE input is combined with the parent button. Either a high input or an enabled button selects hard gating. A low input does not force the gate soft while the parent button remains on.

This input selects the gate mode; it is not the audio sidechain input. Patch an external gate-detection signal to SHAPE's SC input instead.

## Console 1 hardware chains

C1-Control is optional and separate. Its Expert Mode rejects CV expanders in the validated hardware-control chain; use this expander for standalone Rack CV control.

## Troubleshooting

If a parameter does not respond, check that the expander is directly beside its matching parent, the cable carries a changing voltage and the amount knob is away from zero. A parent control already at its limit may hide modulation in one direction.

See the [licence](../../LICENSE) and [attribution](../../ATTRIBUTION.md).
