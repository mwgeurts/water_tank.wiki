The **Convert PDI to PDD** data processing option will convert depth-ionization profiles to depth-dose profiles according to one of the following protocols. References for each method can be found under [[References]]. This option only affects electron depth profiles; photon depth profiles are assumed to be depth-dose. A profile is considered to be an electron profile if the **Beam Energy** reference profile dropdown menu has units of MeV.

| Method | Description |
|--------|-------------|
| None&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | No adjustment is applied. |
| AAPM TG-25 | Computes PDD according to equation 11 in AAPM Report 32, section II.E.2. R<sub>50</sub>, R<sub>P</sub>, and mean energy are computed as described below, then used to look up the stopping power ratios from Table II (with bremsstrahlung tail removed). P<sub>repl</sub> is also applied as described below. |
| AAPM TG-51 | Computes PDD according to section X.D in AAPM Report 67, using empirical model by Burns and P<sub>repl</sub> described below. |
| DIN 6800-2 | Computes PDD according to the German DIN 6800-2 protocol, using empirical model by Burns and P<sub>repl</sub> described below (note, the P<sub>repl</sub> differs from AAPM TG-51). |
| IAEA TRS-398 | Computes PDD according to the German DIN 6800-2 protocol, using empirical model by Burns, and without a P<sub>repl</sub> correction (TRS-398 recommends against using cylindrical chambers for electron PDD measurements). |

## R<sub>50</sub> Calculation

The depth in the measured medium at which the absorbed dose falls to 50% of the maximum dose R<sub>50</sub> is computed for all methods according to the following empirical equations using I<sub>50</sub> [[(Ding 1995, Huq 1997)|References]]:

R<sub>50</sub> = 1.029 * I<sub>50</sub> - 0.06 cm (for 2 &lt; I<sub>50</sub> &lt; 10 cm)

R<sub>50</sub> = 1.059 * I<sub>50</sub> - 0.37 cm (for I<sub>50</sub> &gt; 10 cm)

## R<sub>p</sub> Calculation 

The electron practical range R<sub>p</sub> is defined by ICRU Report 35 [[(Svensson 1984)|References]] as the point where the tangent at the steepest point (the inflection point) on the almost straight descending portion of the depth versus absorbed dose curve meets the extrapolated bremsstrahlung background. AAPM Report 32 [[(Kahn 1991)|References]], section III discusses how depth-ionization curves can be used with similar accuracy to compute R<sub>p</sub>. R<sub>p</sub> is computed for AAPM TG-25 and TG-51 PDD conversion according to the following description.

To compute the tangent at the inflection point, the maximum slope (linearly fit over +/- 1 mm to reduce the effects of noise) of the depth-ionization data is computed. The intersection of this tangent with the extrapolated bremsstrahlung background is then computed. The intersection from the two fits is computed using the MATLAB `roots()` function. 

There are two available settings for extrapolating bremsstrahlung background that can be set in the [[Configuration Options]]: `LINEAR_FIT` and `LAST_VALUE`. If `LINEAR_FIT`, a weighted linear fit is made to the data, using weights equal to the squared difference from maximum profile value. This fit works well when data exists at least 1 cm beyond the practical range. `LAST_VALUE` will assume a uniform bremsstrahlung contamination equal to the last data point in the profile.

## Mean Energy 

The mean electron energy with depth is computed during AAPM TG-25 and TG-51 PDD conversion using the following formula from AAPM Report 32 [[(Kahn 1991)|References]] equations 15 and 16, where C<sub>4</sub> = 2.33 MeV/cm [[(Schulz 1983)|References]], d is the depth, and R<sub>p</sub> is the practical range computed above both in cm.

E = 2.33 * R<sub>50</sub> * (1 - d / R<sub>p</sub>)

For AAPM TG-25, the mean electron energy is used to look up the stopping power ratios using Table II. In AAPM TG-25 and TG-51, this energy is also used to compute P<sub>repl</sub> as described below.

## Burns Empirical Model

The AAPM TG-51, DIN 6800-2, and IAEA TRS-398 methods all use the following empirical stopping power model by [[Burns et al. (1996)|References]] to convert from PDI to PDD, where d is the depth and R<sub>50</sub> is computed above both in cm.

(L/&rho;)<sup>water</sup><sub>air</sub> = (1.0752 - 0.50867 * ln(R<sub>50</sub>) + 0.08867 * ln(R<sub>50</sub>)^2 - 0.08402 * d/R<sub>50</sub>) / <br>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(1 - 0.42806 * ln(R<sub>50</sub>) + 0.064627 * ln(R<sub>50</sub>)^2 + 0.003085 * ln(R<sub>50</sub>)^3 - 0.1246 * d/R<sub>50</sub>)

## P<sub>repl</sub> Correction

The chamber replacement factor P<sub>repl</sub> is computed two different ways, depending on protocol. For AAPM TG-25 and TG-51, the mean energy computed above and chamber diameters are used to interpolate a value from Table V in Report 32 (Kahn 1991). A warning will be [[logged|Troubleshooting]] if the selected chamber diameter exceeds the range of this table (3 to 7 mm).

For DIN 6800-2, P<sub>repl</sub> is computed using the following empirical fit, where d is the depth and x is the chamber diameter both in cm. For depths beyond the limit where P<sub>repl</sub> is positive, no correction is applied.

P<sub>repl</sub> = (1 - 0.02155 * x * exp(-0.2525 * R<sub>50</sub> * (1 - d/(1.271 * R<sub>50</sub> - 0.23))))

As mentioned above, TRS-398 recommends against using cylindrical chambers for electron PDD measurements, therefore no P<sub>repl</sub> is computed. A warning is [[logged|Troubleshooting]] if a cylindrical chamber is used with this protocol.