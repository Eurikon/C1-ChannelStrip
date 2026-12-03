# CHO-X

**Twisted Cable — C1 Channel Strip**

Version 2.1.7 · Updated 03-12-2026

CHO-X is a 3 HP CV expander for [CHAN-OUT](CHAN-OUT_manual.md). Place it immediately to the right of that module, with no module between them. The connection mark turns amber when the matching parent is detected. It has CV inputs only; audio remains patched through the parent.

## Inputs

| Panel label | Function |
|-------------|----------|
| GAIN | Adds `(voltage / 10) × amount × 66 dB` to volume; the combined value is clamped to −60…+6 dB |
| PAN | Adds `(voltage / 10) × amount` to pan; the result is clamped to −1…+1 |
| DRIVE | Adds `(voltage / 10) × amount` to Drive; the result is clamped to 0…100% |
| CHAR | Adds `(voltage / 10) × amount` to Character; the result is clamped to 0…100% |

## Amount controls

Amount knobs are bipolar attenuverters: center is 0%, clockwise applies positive modulation and counter-clockwise inverts it. They initialize at zero, so turn up the relevant amount after connecting a cable. Parameter CV is smoothed and the final control value is limited by the parent.

## Operating mode and character

PAN retains CHAN-OUT's selected pan law. DRIVE and CHAR retain the selected engine's behavior; Character has no corresponding coloration control in the Standard engine.

The base volume knob follows Master or Channel mode, but CV modulation is clamped to −60…+6 dB in the current processing path. Modulation can therefore raise Master-mode gain above the knob's 0 dB maximum.

## Console 1 hardware chains

C1-Control is optional and separate. Its Expert Mode rejects CV expanders in the validated hardware-control chain; use this expander for standalone Rack CV control.

## Troubleshooting

If a parameter does not respond, check that the expander is directly beside its matching parent, the cable carries a changing voltage and the amount knob is away from zero. A parent control already at its limit may hide modulation in one direction.

See the [licence](../../LICENSE) and [attribution](../../ATTRIBUTION.md).
