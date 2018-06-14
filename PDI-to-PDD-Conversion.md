The **Convert PDI to PDD** data processing option will convert depth-ionization profiles to depth-dose profiles according to one of the following protocols. This option only affects electron depth profiles; photon depth profiles are assumed to be depth-dose. A profile is considered to be an electron profile if the **Beam Energy** reference file menu is in units of MeV.

| Method | Description |
|--------|-------------|
| None&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | No adjustment is applied. |
| AAPM TG-25 | Computes PDD according to equation 11 in AAPM Report 21 [[(Kahn 1991)|References]], section II.E.2. R<sub>50</sub>, R<sub>P</sub>, and mean energy are computed as described below, then used to look up the stopping power ratios from Table II (with bremsstrahlung tail removed). P<sub>repl</sub> is also applied as described below. |
| AAPM TG-51 | Computes PDD according to section X.D in AAPM Report 67 [[(Almond 1999)|References]], using empirical model by Burns and P<sub>repl</sub> described below. |
| DIN 6800-2 | Computes PDD according to the German DIN 6800-2 protocol, using empirical model by Burns and P<sub>repl</sub> described below (note, the P<sub>repl</sub> differs from AAPM TG-51). |
| IAEA TRS-398 | Computes PDD according to the German DIN 6800-2 protocol, using empirical model by Burns, and without a P<sub>repl</sub> correction (TRS-398 recommends against using cylindrical chambers for electron PDD measurements). |

# R<sub>50</sub> Calculation

The depth in the measured medium at which the absorbed dose falls to 50% of the maximum dose R<sub>50</sub> is computed for all methods according to the following empirical equations using I<sub>50</sub> [[(Ding 1995, Huq 1997)|References]]:

R<sub>50</sub> = 1.029 * I<sub>50</sub> - 0.06 cm (for 2 &lt; I<sub>50</sub> &lt; 10 cm)

R<sub>50</sub> = 1.059 * I<sub>50</sub> - 0.37 cm (for I<sub>50</sub> &gt; 10 cm)

# R<sub>p</sub> Calculation 

The electron practical range R<sub>p</sub>

# Mean Energy 


# Burns Empirical Model


# P<sub>repl</sub> Correction


