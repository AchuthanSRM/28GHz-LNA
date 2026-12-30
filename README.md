# 28 GHz Two-Stage Cascode CMOS LNA

Two-stage single-ended cascode low noise amplifier for the 5G NR 28 GHz band, designed in 45 nm CMOS (g45n1svt) and simulated in Cadence Virtuoso/Spectre at VDD = 1.0 V. Uses inductive source degeneration at the input and a de-Q'd L-match at the output.

## Updated results (pre-layout)
Values are approximate, read from the plots.

| Metric | At 28 GHz | Peak / minimum |
|---|---|---|
| S21 | 25.6 dB | 26 dB near 27.4 GHz |
| S11 | below -25 dB | -30.6 dB near 28.1 GHz |
| S22 | -16 dB | -16.3 dB near 27.8 GHz |
| S12 | -50 dB | -50 dB (worst case) |
| Noise figure | 2.9 dB | 2.85 dB near 29 GHz |
| Kf | 8 | 7.5 near 27 GHz |
| B1f | 0.97 | 0.98 near 27.4 GHz |

Kf > 1 and B1f > 0 over 20-50 GHz.

## Circuit schematic

![Circuit schematic](schematic.png)
![S11](results/s11.png)
![S21](results/s21.png)
![S22](results/s22.png)
![S12](results/s12.png)
![Noise figure](results/noise_figure.png)
![Kf](results/kf.png)
![B1f](results/b1f.png)

## Documents
The files in `docs/` include a manuscript draft and a metrics sheet from an **earlier design iteration**. Their numbers (and component values) may not match the updated results above.

## Pending
DC power, figures of merit, PVT corners, re-run of linearity/transient, post-layout verification.
