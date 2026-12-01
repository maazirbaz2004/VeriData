# VeriData Analysis Report — `insurance`

- **Multiple-testing family size:** 21
- **Validated discoveries:** 6

## Validated Findings

### charges vs smoker
- **Explanation:** Among 1,337 records, the average charges was 8,440.66 for smoker = no and 32,050.23 for smoker = yes (difference -23,609.57, CI -25,028.35 to -22,190.79). On average, charges is higher for smoker = yes. The difference is large (Hedges' g = -3.16, CI -3.34 to -2.98). After correcting for 21 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 6.262e-103 (FDR adjusted q: 1.315e-101)

### age vs charges
- **Explanation:** age and charges are positively associated (Spearman rank correlation rho = 0.53; n = 1,337). The relationship is monotonic and may not be linear. The association is large. After correcting for 21 tests, the association is statistically supported (adjusted p <0.001). The data were not close enough to the shape a parametric test needs, so a rank-based test was used instead. This is an association, not evidence of cause and effect.
- **P-value:** 3.188e-99 (FDR adjusted q: 3.347e-98)

### bmi vs region
- **Explanation:** The average bmi differs across the 4 groups of region: highest for southeast (mean 33.36) and lowest for northeast (mean 29.17). About 8.2% of the variation in bmi is associated with region (eta squared = 0.08, medium). After correcting for 21 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 1.243e-21 (FDR adjusted q: 8.704e-21)

### bmi vs charges
- **Explanation:** bmi and charges are positively associated (Spearman rank correlation rho = 0.12; n = 1,337). The relationship is monotonic and may not be linear. The association is small. After correcting for 21 tests, the association is statistically supported (adjusted p <0.001). The data were not close enough to the shape a parametric test needs, so a rank-based test was used instead. This is an association, not evidence of cause and effect.
- **P-value:** 1.164e-05 (FDR adjusted q: 6.110e-05)

### charges vs children
- **Explanation:** Values of charges tend to differ across the 6 groups of children: highest for 4 (median 11,033.66) and lowest for 1 (median 8,483.87). About 2.2% of the variation in the ranks of charges is associated with children (epsilon squared = 0.02, small). After correcting for 21 tests, the association is statistically supported (adjusted p <0.001). The data were not close enough to the shape a parametric test needs, so a rank-based test was used instead. This is an association, not evidence of cause and effect.
- **P-value:** 2.196e-05 (FDR adjusted q: 9.222e-05)

### age vs bmi
- **Explanation:** age and bmi are positively associated (Spearman rank correlation rho = 0.11; n = 1,337). The relationship is monotonic and may not be linear. The association is small. After correcting for 21 tests, the association is statistically supported (adjusted p <0.001). The data were not close enough to the shape a parametric test needs, so a rank-based test was used instead. This is an association, not evidence of cause and effect.
- **P-value:** 7.714e-05 (FDR adjusted q: 2.700e-04)
