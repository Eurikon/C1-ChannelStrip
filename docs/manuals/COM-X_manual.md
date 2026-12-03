# COM-X

**Twisted Cable — C1 Channel Strip**

Version 2.1.6 · Updated 02-12-2026

COM-X is a 3 HP CV expander for [C1-COMP](C1-COMP_manual.md). Place it immediately to the right of that module, with no module between them. The connection mark turns amber when the matching parent is detected. It has CV inputs only; audio remains patched through the parent.

## Inputs

| Panel label | Function |
|-------------|----------|
| RATIO | Adds `(voltage / 10) × amount` to the normalized ratio control; the resulting setting uses the parent's quadratic 1:1…20:1 mapping |
| THRES | Adds `(voltage / 10) × amount × 30 dB`; threshold is clamped to −20…+10 dB |
| REL | Adds `(voltage / 10) × amount × 0.89` to the normalized manual release control |
| MIX | Adds `(voltage / 10) × amount` to Dry/Wet; the result is clamped to 0…100% |

## Amount controls

Amount knobs are bipolar attenuverters: center is 0%, clockwise applies positive modulation and counter-clockwise inverts it. They initialize at zero, so turn up the relevant amount after connecting a cable. Parameter CV is smoothed and the final control value is limited by the parent.

## Release and compressor type

Release modulation controls the manual release range. In 2.1.6, the parent's processing clamps the release value below the AUTO switching point, so COM-X cannot enable automatic release. See the [C1-COMP manual](C1-COMP_manual.md#release-lower-right-encoder) for the current AUTO-region behavior.

The selected compressor engine may lock or adapt its own ratio, attack or release characteristics. CV changes the parent's controls; it does not remove engine-specific behavior.

## Console 1 hardware chains

C1-Control is optional and separate. Its Expert Mode rejects CV expanders in the validated hardware-control chain; use this expander for standalone Rack CV control.

## Troubleshooting

If a parameter does not respond, check that the expander is directly beside its matching parent, the cable carries a changing voltage and the amount knob is away from zero. A parent control already at its limit may hide modulation in one direction.

See the [licence](../../LICENSE) and [attribution](../../ATTRIBUTION.md).
