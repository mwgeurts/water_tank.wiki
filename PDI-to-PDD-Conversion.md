The **Convert PDI to PDD** data processing option will convert depth-ionization profiles to depth-dose profiles according to one of the following protocols. This option only affects electron depth profiles; photon depth profiles are assumed to be depth-dose. A profile is considered to be an electron profile if the **Beam Energy** reference file menu is in units of MeV.

| Method | Description |
|--------|-------------|
| None | No adjustment is applied. |
| AAPM TG-25 | Computes PDD according to equation 11 in AAPM Report 21, section II.E.2. R<sub>50</sub>, R<sub>P</sub>, and mean energy are computed as described below, then used to look up the stopping power ratios from Table II (with bremsstrahlung tail removed). |
| AAPM TG-51 | Computes PDD according to section X.D in AAPM Report 67, using Burns empirical model described below. |
| DIN 6800-2 |  |
| IAEA TRS-398 |  |

# R<sub>50</sub> Calculation


# R<sub>p</sub> Calculation 


# Mean Energy 


# Burns Empirical Model


# P<sub>repl</sub> Correction




