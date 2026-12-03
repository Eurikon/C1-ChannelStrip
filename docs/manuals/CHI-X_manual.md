# CHI-X

**Twisted Cable — C1 Channel Strip**

Version 2.1.6 · Updated 02-12-2026

CHI-X is a 3 HP CV expander for [CHAN-IN](CHAN-IN_manual.md). Place it immediately to the right of that module, with no module between them. The connection mark turns amber when the matching parent is detected. It has CV inputs only; audio remains patched through the parent.

## Inputs

| Panel label | Function |
|-------------|----------|
| GAIN | Adds `(voltage / 10) × amount × 66 dB` to input gain, clamped to −60…+6 dB |
| HPF | Controls H-CUT, the high-cut/low-pass filter, in the current implementation |
| LPF | Controls L-CUT, the low-cut/high-pass filter, in the current implementation |
| PHASE | Above 1 V, enables polarity inversion; there is no amount control |

## Amount controls

Amount knobs are bipolar attenuverters: center is 0%, clockwise applies positive modulation and counter-clockwise inverts it. They initialize at zero, so turn up the relevant amount after connecting a cable. Parameter CV is smoothed and the final control value is limited by the parent.

## Filter CV behavior

The HPF/LPF labels on CHI-X do not match the filter functions they control in 2.1.6: HPF controls H-CUT and LPF controls L-CUT. The main module itself uses the current H-CUT/L-CUT labels.

At full positive amount, filter CV follows 1 V/oct. Non-zero modulation selects a frequency around the geometric center of the filter range: approximately 4.47 kHz for H-CUT and 100 Hz for L-CUT. The resulting frequency is clamped to 1–20 kHz or 20–500 Hz respectively. Zero modulation uses the main module's knob setting; this is not an additive offset around that knob.

PHASE is combined with the main module's Phase button. A low gate cannot disable polarity inversion while the button remains on.

## Console 1 hardware chains

C1-Control is optional and separate. Its Expert Mode rejects CV expanders in the validated hardware-control chain; use this expander for standalone Rack CV control.

## Troubleshooting

If a parameter does not respond, check that the expander is directly beside its matching parent, the cable carries a changing voltage and the amount knob is away from zero. A parent control already at its limit may hide modulation in one direction.

See the [licence](../../LICENSE) and [attribution](../../ATTRIBUTION.md).
