_This page is unfinished._

## Principles of dufy
1. Dufy is aimed at **exactly** manipulating and converting colors. All functions of dufy are based on corresponding standards and colorimetric definitions.
2. In principle, converters should not only do interpolation but also appropriate **extrapolation** (instead of just _clamping_). Dufy extrapolates an out-of-gamut color (e.g. negative RGB) as properly as possible, where continuity and one-to-one correspondence are regarded as important.
3. Dufy should be **fast** to the extent that it is not inconsistent with the above principles.

## Known violations of the principles
