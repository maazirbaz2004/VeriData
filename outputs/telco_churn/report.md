# VeriData Analysis Report — `telco_churn`

- **Multiple-testing family size:** 190
- **Validated discoveries:** 151

## Validated Findings

### StreamingMovies vs StreamingTV
- **Explanation:** StreamingMovies and StreamingTV are associated (Cramér's V = 0.77, large; n = 7,043). The largest departure from independence: more records with StreamingMovies = No internet service and StreamingTV = No internet service than expected if the columns were unrelated (1,526 observed vs 330.64 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 0.000e+00 (FDR adjusted q: 0.000e+00)

### DeviceProtection vs StreamingMovies
- **Explanation:** DeviceProtection and StreamingMovies are associated (Cramér's V = 0.74, large; n = 7,043). The largest departure from independence: more records with DeviceProtection = No internet service and StreamingMovies = No internet service than expected if the columns were unrelated (1,526 observed vs 330.64 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 0.000e+00 (FDR adjusted q: 0.000e+00)

### DeviceProtection vs StreamingTV
- **Explanation:** DeviceProtection and StreamingTV are associated (Cramér's V = 0.73, large; n = 7,043). The largest departure from independence: more records with DeviceProtection = No internet service and StreamingTV = No internet service than expected if the columns were unrelated (1,526 observed vs 330.64 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 0.000e+00 (FDR adjusted q: 0.000e+00)

### OnlineSecurity vs TechSupport
- **Explanation:** OnlineSecurity and TechSupport are associated (Cramér's V = 0.73, large; n = 7,043). The largest departure from independence: more records with OnlineSecurity = No internet service and TechSupport = No internet service than expected if the columns were unrelated (1,526 observed vs 330.64 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 0.000e+00 (FDR adjusted q: 0.000e+00)

### DeviceProtection vs TechSupport
- **Explanation:** DeviceProtection and TechSupport are associated (Cramér's V = 0.73, large; n = 7,043). The largest departure from independence: more records with DeviceProtection = No internet service and TechSupport = No internet service than expected if the columns were unrelated (1,526 observed vs 330.64 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 0.000e+00 (FDR adjusted q: 0.000e+00)

### InternetService vs OnlineSecurity
- **Explanation:** InternetService and OnlineSecurity are associated (Cramér's V = 0.72, large; n = 7,043). The largest departure from independence: more records with InternetService = No and OnlineSecurity = No internet service than expected if the columns were unrelated (1,526 observed vs 330.64 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 0.000e+00 (FDR adjusted q: 0.000e+00)

### InternetService vs TechSupport
- **Explanation:** InternetService and TechSupport are associated (Cramér's V = 0.72, large; n = 7,043). The largest departure from independence: more records with InternetService = No and TechSupport = No internet service than expected if the columns were unrelated (1,526 observed vs 330.64 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 0.000e+00 (FDR adjusted q: 0.000e+00)

### OnlineBackup vs TechSupport
- **Explanation:** OnlineBackup and TechSupport are associated (Cramér's V = 0.72, large; n = 7,043). The largest departure from independence: more records with OnlineBackup = No internet service and TechSupport = No internet service than expected if the columns were unrelated (1,526 observed vs 330.64 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 0.000e+00 (FDR adjusted q: 0.000e+00)

### DeviceProtection vs OnlineBackup
- **Explanation:** DeviceProtection and OnlineBackup are associated (Cramér's V = 0.72, large; n = 7,043). The largest departure from independence: more records with DeviceProtection = No internet service and OnlineBackup = No internet service than expected if the columns were unrelated (1,526 observed vs 330.64 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 0.000e+00 (FDR adjusted q: 0.000e+00)

### OnlineBackup vs OnlineSecurity
- **Explanation:** OnlineBackup and OnlineSecurity are associated (Cramér's V = 0.72, large; n = 7,043). The largest departure from independence: more records with OnlineBackup = No internet service and OnlineSecurity = No internet service than expected if the columns were unrelated (1,526 observed vs 330.64 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 0.000e+00 (FDR adjusted q: 0.000e+00)

### DeviceProtection vs OnlineSecurity
- **Explanation:** DeviceProtection and OnlineSecurity are associated (Cramér's V = 0.72, large; n = 7,043). The largest departure from independence: more records with DeviceProtection = No internet service and OnlineSecurity = No internet service than expected if the columns were unrelated (1,526 observed vs 330.64 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 0.000e+00 (FDR adjusted q: 0.000e+00)

### InternetService vs StreamingTV
- **Explanation:** InternetService and StreamingTV are associated (Cramér's V = 0.72, large; n = 7,043). The largest departure from independence: more records with InternetService = No and StreamingTV = No internet service than expected if the columns were unrelated (1,526 observed vs 330.64 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 0.000e+00 (FDR adjusted q: 0.000e+00)

### StreamingMovies vs TechSupport
- **Explanation:** StreamingMovies and TechSupport are associated (Cramér's V = 0.72, large; n = 7,043). The largest departure from independence: more records with StreamingMovies = No internet service and TechSupport = No internet service than expected if the columns were unrelated (1,526 observed vs 330.64 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 0.000e+00 (FDR adjusted q: 0.000e+00)

### StreamingTV vs TechSupport
- **Explanation:** StreamingTV and TechSupport are associated (Cramér's V = 0.72, large; n = 7,043). The largest departure from independence: more records with StreamingTV = No internet service and TechSupport = No internet service than expected if the columns were unrelated (1,526 observed vs 330.64 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 0.000e+00 (FDR adjusted q: 0.000e+00)

### InternetService vs StreamingMovies
- **Explanation:** InternetService and StreamingMovies are associated (Cramér's V = 0.72, large; n = 7,043). The largest departure from independence: more records with InternetService = No and StreamingMovies = No internet service than expected if the columns were unrelated (1,526 observed vs 330.64 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 0.000e+00 (FDR adjusted q: 0.000e+00)

### OnlineBackup vs StreamingTV
- **Explanation:** OnlineBackup and StreamingTV are associated (Cramér's V = 0.71, large; n = 7,043). The largest departure from independence: more records with OnlineBackup = No internet service and StreamingTV = No internet service than expected if the columns were unrelated (1,526 observed vs 330.64 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 0.000e+00 (FDR adjusted q: 0.000e+00)

### OnlineBackup vs StreamingMovies
- **Explanation:** OnlineBackup and StreamingMovies are associated (Cramér's V = 0.71, large; n = 7,043). The largest departure from independence: more records with OnlineBackup = No internet service and StreamingMovies = No internet service than expected if the columns were unrelated (1,526 observed vs 330.64 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 0.000e+00 (FDR adjusted q: 0.000e+00)

### OnlineSecurity vs StreamingMovies
- **Explanation:** OnlineSecurity and StreamingMovies are associated (Cramér's V = 0.71, large; n = 7,043). The largest departure from independence: more records with OnlineSecurity = No internet service and StreamingMovies = No internet service than expected if the columns were unrelated (1,526 observed vs 330.64 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 0.000e+00 (FDR adjusted q: 0.000e+00)

### OnlineSecurity vs StreamingTV
- **Explanation:** OnlineSecurity and StreamingTV are associated (Cramér's V = 0.71, large; n = 7,043). The largest departure from independence: more records with OnlineSecurity = No internet service and StreamingTV = No internet service than expected if the columns were unrelated (1,526 observed vs 330.64 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 0.000e+00 (FDR adjusted q: 0.000e+00)

### InternetService vs OnlineBackup
- **Explanation:** InternetService and OnlineBackup are associated (Cramér's V = 0.71, large; n = 7,043). The largest departure from independence: more records with InternetService = No and OnlineBackup = No internet service than expected if the columns were unrelated (1,526 observed vs 330.64 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 0.000e+00 (FDR adjusted q: 0.000e+00)

### DeviceProtection vs InternetService
- **Explanation:** DeviceProtection and InternetService are associated (Cramér's V = 0.71, large; n = 7,043). The largest departure from independence: more records with DeviceProtection = No internet service and InternetService = No than expected if the columns were unrelated (1,526 observed vs 330.64 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 0.000e+00 (FDR adjusted q: 0.000e+00)

### TotalCharges vs tenure
- **Explanation:** TotalCharges and tenure are positively associated (Spearman rank correlation rho = 0.89; n = 7,032). The relationship is monotonic and may not be linear. The association is large. After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). The data were not close enough to the shape a parametric test needs, so a rank-based test was used instead. This is an association, not evidence of cause and effect.
- **P-value:** 0.000e+00 (FDR adjusted q: 0.000e+00)

### MonthlyCharges vs InternetService
- **Explanation:** The average MonthlyCharges differs across the 3 groups of InternetService: highest for Fiber optic (mean 91.50) and lowest for No (mean 21.08). About 82.1% of the variation in MonthlyCharges is associated with InternetService (eta squared = 0.82, large). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 0.000e+00 (FDR adjusted q: 0.000e+00)

### MonthlyCharges vs StreamingTV
- **Explanation:** The average MonthlyCharges differs across the 3 groups of StreamingTV: highest for Yes (mean 88.74) and lowest for No internet service (mean 21.08). About 70.1% of the variation in MonthlyCharges is associated with StreamingTV (eta squared = 0.70, large). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 0.000e+00 (FDR adjusted q: 0.000e+00)

### MonthlyCharges vs StreamingMovies
- **Explanation:** The average MonthlyCharges differs across the 3 groups of StreamingMovies: highest for Yes (mean 88.48) and lowest for No internet service (mean 21.08). About 69.8% of the variation in MonthlyCharges is associated with StreamingMovies (eta squared = 0.70, large). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 0.000e+00 (FDR adjusted q: 0.000e+00)

### MonthlyCharges vs TotalCharges
- **Explanation:** MonthlyCharges and TotalCharges are positively associated (Spearman rank correlation rho = 0.64; n = 7,032). The relationship is monotonic and may not be linear. The association is large. After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). The data were not close enough to the shape a parametric test needs, so a rank-based test was used instead. This is an association, not evidence of cause and effect.
- **P-value:** 0.000e+00 (FDR adjusted q: 0.000e+00)

### MonthlyCharges vs DeviceProtection
- **Explanation:** The average MonthlyCharges differs across the 3 groups of DeviceProtection: highest for Yes (mean 84.82) and lowest for No internet service (mean 21.08). About 62.6% of the variation in MonthlyCharges is associated with DeviceProtection (eta squared = 0.63, large). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 0.000e+00 (FDR adjusted q: 0.000e+00)

### MonthlyCharges vs OnlineBackup
- **Explanation:** The average MonthlyCharges differs across the 3 groups of OnlineBackup: highest for Yes (mean 83.08) and lowest for No internet service (mean 21.08). About 60.9% of the variation in MonthlyCharges is associated with OnlineBackup (eta squared = 0.61, large). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 0.000e+00 (FDR adjusted q: 0.000e+00)

### MonthlyCharges vs TechSupport
- **Explanation:** The average MonthlyCharges differs across the 3 groups of TechSupport: highest for Yes (mean 80.68) and lowest for No internet service (mean 21.08). About 59.1% of the variation in MonthlyCharges is associated with TechSupport (eta squared = 0.59, large). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 0.000e+00 (FDR adjusted q: 0.000e+00)

### MonthlyCharges vs OnlineSecurity
- **Explanation:** The average MonthlyCharges differs across the 3 groups of OnlineSecurity: highest for Yes (mean 78.84) and lowest for No internet service (mean 21.08). About 58.5% of the variation in MonthlyCharges is associated with OnlineSecurity (eta squared = 0.59, large). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 0.000e+00 (FDR adjusted q: 0.000e+00)

### InternetService vs MultipleLines
- **Explanation:** InternetService and MultipleLines are associated (Cramér's V = 0.40, large; n = 7,043). The largest departure from independence: more records with InternetService = DSL and MultipleLines = No phone service than expected if the columns were unrelated (682 observed vs 234.43 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 0.000e+00 (FDR adjusted q: 0.000e+00)

### Contract vs TechSupport
- **Explanation:** Contract and TechSupport are associated (Cramér's V = 0.33, medium; n = 7,043). The largest departure from independence: more records with Contract = Month-to-month and TechSupport = No than expected if the columns were unrelated (2,680 observed vs 1,910.82 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 0.000e+00 (FDR adjusted q: 0.000e+00)

### tenure vs Contract
- **Explanation:** The average tenure differs across the 3 groups of Contract: highest for Two year (mean 56.74) and lowest for Month-to-month (mean 18.04). About 45.7% of the variation in tenure is associated with Contract (eta squared = 0.46, large). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 0.000e+00 (FDR adjusted q: 0.000e+00)

### Dependents vs Partner
- **Explanation:** Dependents and Partner are associated (Cramér's V = 0.45, medium; n = 7,043). The largest departure from independence: more records with Dependents = No and Partner = No than expected if the columns were unrelated (3,280 observed vs 2,550.20 expected). The odds ratio is 9.61 (CI 8.46 to 10.92). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 0.000e+00 (FDR adjusted q: 0.000e+00)

### InternetService vs PhoneService
- **Explanation:** InternetService and PhoneService are associated (Cramér's V = 0.45, medium; n = 7,043). The largest departure from independence: more records with InternetService = DSL and PhoneService = No than expected if the columns were unrelated (682 observed vs 234.43 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 0.000e+00 (FDR adjusted q: 0.000e+00)

### TotalCharges vs DeviceProtection
- **Explanation:** The average TotalCharges differs across the 3 groups of DeviceProtection: highest for Yes (mean 3,920.46) and lowest for No internet service (mean 665.22). About 31.0% of the variation in TotalCharges is associated with DeviceProtection (eta squared = 0.31, large). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 0.000e+00 (FDR adjusted q: 0.000e+00)

### TotalCharges vs StreamingMovies
- **Explanation:** The average TotalCharges differs across the 3 groups of StreamingMovies: highest for Yes (mean 3,762.04) and lowest for No internet service (mean 665.22). About 30.0% of the variation in TotalCharges is associated with StreamingMovies (eta squared = 0.30, large). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 0.000e+00 (FDR adjusted q: 0.000e+00)

### TotalCharges vs OnlineBackup
- **Explanation:** The average TotalCharges differs across the 3 groups of OnlineBackup: highest for Yes (mean 3,876.92) and lowest for No internet service (mean 665.22). About 29.8% of the variation in TotalCharges is associated with OnlineBackup (eta squared = 0.30, large). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 0.000e+00 (FDR adjusted q: 0.000e+00)

### TotalCharges vs StreamingTV
- **Explanation:** The average TotalCharges differs across the 3 groups of StreamingTV: highest for Yes (mean 3,762.59) and lowest for No internet service (mean 665.22). About 29.7% of the variation in TotalCharges is associated with StreamingTV (eta squared = 0.30, large). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 0.000e+00 (FDR adjusted q: 0.000e+00)

### MonthlyCharges vs MultipleLines
- **Explanation:** The average MonthlyCharges differs across the 3 groups of MultipleLines: highest for Yes (mean 82.04) and lowest for No phone service (mean 42.03). About 25.4% of the variation in MonthlyCharges is associated with MultipleLines (eta squared = 0.25, large). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 0.000e+00 (FDR adjusted q: 0.000e+00)

### TotalCharges vs TechSupport
- **Explanation:** The average TotalCharges differs across the 3 groups of TechSupport: highest for Yes (mean 3,818.11) and lowest for No internet service (mean 665.22). About 24.7% of the variation in TotalCharges is associated with TechSupport (eta squared = 0.25, large). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 0.000e+00 (FDR adjusted q: 0.000e+00)

### TotalCharges vs OnlineSecurity
- **Explanation:** The average TotalCharges differs across the 3 groups of OnlineSecurity: highest for Yes (mean 3,759.04) and lowest for No internet service (mean 665.22). About 23.4% of the variation in TotalCharges is associated with OnlineSecurity (eta squared = 0.23, large). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 0.000e+00 (FDR adjusted q: 0.000e+00)

### TotalCharges vs InternetService
- **Explanation:** The average TotalCharges differs across the 3 groups of InternetService: highest for Fiber optic (mean 3,205.30) and lowest for No (mean 665.22). About 18.5% of the variation in TotalCharges is associated with InternetService (eta squared = 0.18, large). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 0.000e+00 (FDR adjusted q: 0.000e+00)

### InternetService vs PaymentMethod
- **Explanation:** InternetService and PaymentMethod are associated (Cramér's V = 0.31, medium; n = 7,043). The largest departure from independence: more records with InternetService = Fiber optic and PaymentMethod = Electronic check than expected if the columns were unrelated (1,595 observed vs 1,039.62 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 3.032e-295 (FDR adjusted q: 1.280e-294)

### MonthlyCharges vs PhoneService
- **Explanation:** Among 7,043 records, the average MonthlyCharges was 42.03 for PhoneService = No and 67.20 for PhoneService = Yes (difference -25.17, CI -26.31 to -24.03). On average, MonthlyCharges is higher for PhoneService = Yes. The difference is large (Hedges' g = -0.86, CI -0.94 to -0.78). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 8.688e-290 (FDR adjusted q: 3.589e-289)

### PaymentMethod vs TechSupport
- **Explanation:** PaymentMethod and TechSupport are associated (Cramér's V = 0.31, medium; n = 7,043). The largest departure from independence: more records with PaymentMethod = Electronic check and TechSupport = No than expected if the columns were unrelated (1,730 observed vs 1,166.21 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 1.864e-283 (FDR adjusted q: 7.536e-283)

### TotalCharges vs Contract
- **Explanation:** The average TotalCharges differs across the 3 groups of Contract: highest for Two year (mean 3,728.93) and lowest for Month-to-month (mean 1,369.25). About 21.0% of the variation in TotalCharges is associated with Contract (eta squared = 0.21, large). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 1.114e-281 (FDR adjusted q: 4.409e-281)

### MonthlyCharges vs PaymentMethod
- **Explanation:** The average MonthlyCharges differs across the 4 groups of PaymentMethod: highest for Electronic check (mean 76.26) and lowest for Mailed check (mean 43.92). About 16.1% of the variation in MonthlyCharges is associated with PaymentMethod (eta squared = 0.16, large). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 9.554e-281 (FDR adjusted q: 3.705e-280)

### OnlineSecurity vs PaymentMethod
- **Explanation:** OnlineSecurity and PaymentMethod are associated (Cramér's V = 0.30, medium; n = 7,043). The largest departure from independence: more records with OnlineSecurity = No and PaymentMethod = Electronic check than expected if the columns were unrelated (1,734 observed vs 1,174.61 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 7.427e-280 (FDR adjusted q: 2.822e-279)

### TotalCharges vs MultipleLines
- **Explanation:** The average TotalCharges differs across the 3 groups of MultipleLines: highest for Yes (mean 3,527.70) and lowest for No (mean 1,349.83). About 22.0% of the variation in TotalCharges is associated with MultipleLines (eta squared = 0.22, large). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 4.056e-278 (FDR adjusted q: 1.511e-277)

### Contract vs OnlineSecurity
- **Explanation:** Contract and OnlineSecurity are associated (Cramér's V = 0.30, medium; n = 7,043). The largest departure from independence: more records with Contract = Month-to-month and OnlineSecurity = No than expected if the columns were unrelated (2,631 observed vs 1,924.57 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 1.095e-275 (FDR adjusted q: 4.002e-275)

### Contract vs DeviceProtection
- **Explanation:** Contract and DeviceProtection are associated (Cramér's V = 0.30, medium; n = 7,043). The largest departure from independence: more records with Contract = Month-to-month and DeviceProtection = No than expected if the columns were unrelated (2,394 observed vs 1,702.84 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 1.068e-267 (FDR adjusted q: 3.829e-267)

### Churn vs Contract
- **Explanation:** Churn and Contract are associated (Cramér's V = 0.41, medium; n = 7,043). The largest departure from independence: fewer records with Churn = No and Contract = Month-to-month than expected if the columns were unrelated (2,220 observed vs 2,846.69 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 5.863e-258 (FDR adjusted q: 2.063e-257)

### DeviceProtection vs PaymentMethod
- **Explanation:** DeviceProtection and PaymentMethod are associated (Cramér's V = 0.29, medium; n = 7,043). The largest departure from independence: more records with DeviceProtection = No internet service and PaymentMethod = Mailed check than expected if the columns were unrelated (741 observed vs 349.27 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 1.760e-247 (FDR adjusted q: 6.079e-247)

### tenure vs PaymentMethod
- **Explanation:** The average tenure differs across the 4 groups of PaymentMethod: highest for Bank transfer (automatic) (mean 43.66) and lowest for Mailed check (mean 21.83). About 16.0% of the variation in tenure is associated with PaymentMethod (eta squared = 0.16, large). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 1.971e-246 (FDR adjusted q: 6.689e-246)

### OnlineBackup vs PaymentMethod
- **Explanation:** OnlineBackup and PaymentMethod are associated (Cramér's V = 0.28, medium; n = 7,043). The largest departure from independence: more records with OnlineBackup = No internet service and PaymentMethod = Mailed check than expected if the columns were unrelated (741 observed vs 349.27 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 1.162e-239 (FDR adjusted q: 3.873e-239)

### tenure vs Partner
- **Explanation:** Among 7,043 records, the average tenure was 23.36 for Partner = No and 42.02 for Partner = Yes (difference -18.66, CI -19.72 to -17.59). On average, tenure is higher for Partner = Yes. The difference is large (Hedges' g = -0.82, CI -0.87 to -0.77). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 1.091e-238 (FDR adjusted q: 3.573e-238)

### TotalCharges vs PaymentMethod
- **Explanation:** Values of TotalCharges tend to differ across the 4 groups of PaymentMethod: highest for Bank transfer (automatic) (median 2,474.65) and lowest for Mailed check (median 467.35). About 15.3% of the variation in the ranks of TotalCharges is associated with PaymentMethod (epsilon squared = 0.15, large). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). The data were not close enough to the shape a parametric test needs, so a rank-based test was used instead. This is an association, not evidence of cause and effect.
- **P-value:** 3.544e-233 (FDR adjusted q: 1.141e-232)

### tenure vs Churn
- **Explanation:** Among 7,043 records, the average tenure was 37.57 for Churn = No and 17.98 for Churn = Yes (difference 19.59, CI 18.49 to 20.69). On average, tenure is higher for Churn = No. The difference is large (Hedges' g = 0.85, CI 0.80 to 0.91). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 1.195e-232 (FDR adjusted q: 3.786e-232)

### PaymentMethod vs StreamingMovies
- **Explanation:** PaymentMethod and StreamingMovies are associated (Cramér's V = 0.27, medium; n = 7,043). The largest departure from independence: more records with PaymentMethod = Mailed check and StreamingMovies = No internet service than expected if the columns were unrelated (741 observed vs 349.27 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 2.559e-226 (FDR adjusted q: 7.972e-226)

### PaymentMethod vs StreamingTV
- **Explanation:** PaymentMethod and StreamingTV are associated (Cramér's V = 0.27, medium; n = 7,043). The largest departure from independence: more records with PaymentMethod = Mailed check and StreamingTV = No internet service than expected if the columns were unrelated (741 observed vs 349.27 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 1.144e-224 (FDR adjusted q: 3.471e-224)

### tenure vs DeviceProtection
- **Explanation:** The average tenure differs across the 3 groups of DeviceProtection: highest for Yes (mean 44.60) and lowest for No (mean 23.70). About 14.1% of the variation in tenure is associated with DeviceProtection (eta squared = 0.14, large). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 1.151e-224 (FDR adjusted q: 3.471e-224)

### tenure vs OnlineBackup
- **Explanation:** The average tenure differs across the 3 groups of OnlineBackup: highest for Yes (mean 44.57) and lowest for No (mean 23.68). About 14.1% of the variation in tenure is associated with OnlineBackup (eta squared = 0.14, large). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 4.416e-223 (FDR adjusted q: 1.311e-222)

### InternetService vs PaperlessBilling
- **Explanation:** InternetService and PaperlessBilling are associated (Cramér's V = 0.38, medium; n = 7,043). The largest departure from independence: fewer records with InternetService = Fiber optic and PaperlessBilling = No than expected if the columns were unrelated (701 observed vs 1,262.49 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 9.625e-220 (FDR adjusted q: 2.813e-219)

### Contract vs PaymentMethod
- **Explanation:** Contract and PaymentMethod are associated (Cramér's V = 0.27, medium; n = 7,043). The largest departure from independence: more records with Contract = Month-to-month and PaymentMethod = Electronic check than expected if the columns were unrelated (1,850 observed vs 1,301.20 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 4.068e-213 (FDR adjusted q: 1.171e-212)

### MultipleLines vs StreamingMovies
- **Explanation:** MultipleLines and StreamingMovies are associated (Cramér's V = 0.26, medium; n = 7,043). The largest departure from independence: more records with MultipleLines = No and StreamingMovies = No internet service than expected if the columns were unrelated (1,184 observed vs 734.51 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 1.416e-208 (FDR adjusted q: 4.015e-208)

### MultipleLines vs StreamingTV
- **Explanation:** MultipleLines and StreamingTV are associated (Cramér's V = 0.26, medium; n = 7,043). The largest departure from independence: more records with MultipleLines = No and StreamingTV = No internet service than expected if the columns were unrelated (1,184 observed vs 734.51 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 1.135e-207 (FDR adjusted q: 3.170e-207)

### Contract vs OnlineBackup
- **Explanation:** Contract and OnlineBackup are associated (Cramér's V = 0.26, medium; n = 7,043). The largest departure from independence: more records with Contract = Month-to-month and OnlineBackup = No than expected if the columns were unrelated (2,288 observed vs 1,698.99 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 1.475e-202 (FDR adjusted q: 4.061e-202)

### MonthlyCharges vs PaperlessBilling
- **Explanation:** Among 7,043 records, the average MonthlyCharges was 51.99 for PaperlessBilling = No and 73.55 for PaperlessBilling = Yes (difference -21.56, CI -22.92 to -20.20). On average, MonthlyCharges is higher for PaperlessBilling = Yes. The difference is medium (Hedges' g = -0.77, CI -0.81 to -0.72). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 9.303e-196 (FDR adjusted q: 2.525e-195)

### Churn vs OnlineSecurity
- **Explanation:** Churn and OnlineSecurity are associated (Cramér's V = 0.35, medium; n = 7,043). The largest departure from independence: fewer records with Churn = No and OnlineSecurity = No than expected if the columns were unrelated (2,037 observed vs 2,569.74 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 2.661e-185 (FDR adjusted q: 7.121e-185)

### DeviceProtection vs MultipleLines
- **Explanation:** DeviceProtection and MultipleLines are associated (Cramér's V = 0.25, medium; n = 7,043). The largest departure from independence: more records with DeviceProtection = No internet service and MultipleLines = No than expected if the columns were unrelated (1,184 observed vs 734.51 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 1.033e-183 (FDR adjusted q: 2.725e-183)

### MultipleLines vs OnlineBackup
- **Explanation:** MultipleLines and OnlineBackup are associated (Cramér's V = 0.24, medium; n = 7,043). The largest departure from independence: more records with MultipleLines = No and OnlineBackup = No internet service than expected if the columns were unrelated (1,184 observed vs 734.51 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 6.073e-182 (FDR adjusted q: 1.581e-181)

### Churn vs TechSupport
- **Explanation:** Churn and TechSupport are associated (Cramér's V = 0.34, medium; n = 7,043). The largest departure from independence: fewer records with Churn = No and TechSupport = No than expected if the columns were unrelated (2,027 observed vs 2,551.37 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 1.443e-180 (FDR adjusted q: 3.705e-180)

### OnlineSecurity vs PaperlessBilling
- **Explanation:** OnlineSecurity and PaperlessBilling are associated (Cramér's V = 0.34, medium; n = 7,043). The largest departure from independence: more records with OnlineSecurity = No internet service and PaperlessBilling = No than expected if the columns were unrelated (1,080 observed vs 622.27 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 2.130e-179 (FDR adjusted q: 5.396e-179)

### tenure vs OnlineSecurity
- **Explanation:** The average tenure differs across the 3 groups of OnlineSecurity: highest for Yes (mean 45.05) and lowest for No (mean 25.85). About 11.3% of the variation in tenure is associated with OnlineSecurity (eta squared = 0.11, medium). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 8.534e-176 (FDR adjusted q: 2.133e-175)

### PaperlessBilling vs StreamingTV
- **Explanation:** PaperlessBilling and StreamingTV are associated (Cramér's V = 0.34, medium; n = 7,043). The largest departure from independence: more records with PaperlessBilling = No and StreamingTV = No internet service than expected if the columns were unrelated (1,080 observed vs 622.27 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 1.897e-173 (FDR adjusted q: 4.681e-173)

### tenure vs TechSupport
- **Explanation:** The average tenure differs across the 3 groups of TechSupport: highest for Yes (mean 44.82) and lowest for No (mean 25.84). About 11.1% of the variation in tenure is associated with TechSupport (eta squared = 0.11, medium). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 5.856e-173 (FDR adjusted q: 1.426e-172)

### Contract vs StreamingMovies
- **Explanation:** Contract and StreamingMovies are associated (Cramér's V = 0.24, medium; n = 7,043). The largest departure from independence: more records with Contract = Month-to-month and StreamingMovies = No than expected if the columns were unrelated (2,047 observed vs 1,532.28 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 2.585e-172 (FDR adjusted q: 6.217e-172)

### PaperlessBilling vs StreamingMovies
- **Explanation:** PaperlessBilling and StreamingMovies are associated (Cramér's V = 0.33, medium; n = 7,043). The largest departure from independence: more records with PaperlessBilling = No and StreamingMovies = No internet service than expected if the columns were unrelated (1,080 observed vs 622.27 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 2.062e-169 (FDR adjusted q: 4.897e-169)

### Contract vs StreamingTV
- **Explanation:** Contract and StreamingTV are associated (Cramér's V = 0.24, medium; n = 7,043). The largest departure from independence: more records with Contract = Month-to-month and StreamingTV = No than expected if the columns were unrelated (2,053 observed vs 1,546.04 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 2.384e-168 (FDR adjusted q: 5.592e-168)

### PaperlessBilling vs TechSupport
- **Explanation:** PaperlessBilling and TechSupport are associated (Cramér's V = 0.33, medium; n = 7,043). The largest departure from independence: more records with PaperlessBilling = No and TechSupport = No internet service than expected if the columns were unrelated (1,080 observed vs 622.27 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 8.543e-167 (FDR adjusted q: 1.980e-166)

### tenure vs MultipleLines
- **Explanation:** The average tenure differs across the 3 groups of MultipleLines: highest for Yes (mean 41.91) and lowest for No (mean 24.13). About 11.8% of the variation in tenure is associated with MultipleLines (eta squared = 0.12, medium). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 1.123e-166 (FDR adjusted q: 2.572e-166)

### TotalCharges vs Partner
- **Explanation:** Among 7,032 records, the average TotalCharges was 1,584.96 for Partner = No and 3,032.27 for Partner = Yes (difference -1,447.31, CI -1,548.69 to -1,345.94). On average, TotalCharges is higher for Partner = Yes. The difference is medium (Hedges' g = -0.67, CI -0.72 to -0.63). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 1.042e-162 (FDR adjusted q: 2.357e-162)

### MultipleLines vs TechSupport
- **Explanation:** MultipleLines and TechSupport are associated (Cramér's V = 0.23, medium; n = 7,043). The largest departure from independence: more records with MultipleLines = No and TechSupport = No internet service than expected if the columns were unrelated (1,184 observed vs 734.51 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 3.450e-160 (FDR adjusted q: 7.711e-160)

### Churn vs InternetService
- **Explanation:** Churn and InternetService are associated (Cramér's V = 0.32, medium; n = 7,043). The largest departure from independence: fewer records with Churn = No and InternetService = Fiber optic than expected if the columns were unrelated (1,799 observed vs 2,274.41 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 9.572e-160 (FDR adjusted q: 2.115e-159)

### MultipleLines vs OnlineSecurity
- **Explanation:** MultipleLines and OnlineSecurity are associated (Cramér's V = 0.23, medium; n = 7,043). The largest departure from independence: more records with MultipleLines = No and OnlineSecurity = No internet service than expected if the columns were unrelated (1,184 observed vs 734.51 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 2.063e-159 (FDR adjusted q: 4.505e-159)

### DeviceProtection vs PaperlessBilling
- **Explanation:** DeviceProtection and PaperlessBilling are associated (Cramér's V = 0.32, medium; n = 7,043). The largest departure from independence: more records with DeviceProtection = No internet service and PaperlessBilling = No than expected if the columns were unrelated (1,080 observed vs 622.27 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 6.194e-159 (FDR adjusted q: 1.337e-158)

### OnlineBackup vs PaperlessBilling
- **Explanation:** OnlineBackup and PaperlessBilling are associated (Cramér's V = 0.32, medium; n = 7,043). The largest departure from independence: more records with OnlineBackup = No internet service and PaperlessBilling = No than expected if the columns were unrelated (1,080 observed vs 622.27 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 2.330e-158 (FDR adjusted q: 4.975e-158)

### tenure vs StreamingMovies
- **Explanation:** The average tenure differs across the 3 groups of StreamingMovies: highest for Yes (mean 41.20) and lowest for No (mean 24.71). About 9.0% of the variation in tenure is associated with StreamingMovies (eta squared = 0.09, medium). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 2.846e-141 (FDR adjusted q: 6.007e-141)

### Churn vs PaymentMethod
- **Explanation:** Churn and PaymentMethod are associated (Cramér's V = 0.30, medium; n = 7,043). The largest departure from independence: fewer records with Churn = No and PaymentMethod = Electronic check than expected if the columns were unrelated (1,294 observed vs 1,737.40 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 3.682e-140 (FDR adjusted q: 7.688e-140)

### Contract vs Partner
- **Explanation:** Contract and Partner are associated (Cramér's V = 0.30, small; n = 7,043). The largest departure from independence: more records with Contract = Month-to-month and Partner = No than expected if the columns were unrelated (2,495 observed vs 2,003.25 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 9.271e-135 (FDR adjusted q: 1.915e-134)

### tenure vs StreamingTV
- **Explanation:** The average tenure differs across the 3 groups of StreamingTV: highest for Yes (mean 41.07) and lowest for No (mean 24.99). About 8.5% of the variation in tenure is associated with StreamingTV (eta squared = 0.09, medium). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 2.978e-134 (FDR adjusted q: 6.084e-134)

### Churn vs OnlineBackup
- **Explanation:** Churn and OnlineBackup are associated (Cramér's V = 0.29, small; n = 7,043). The largest departure from independence: fewer records with Churn = No and OnlineBackup = No than expected if the columns were unrelated (1,855 observed vs 2,268.54 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 2.080e-131 (FDR adjusted q: 4.204e-131)

### Contract vs InternetService
- **Explanation:** Contract and InternetService are associated (Cramér's V = 0.21, small; n = 7,043). The largest departure from independence: more records with Contract = Month-to-month and InternetService = Fiber optic than expected if the columns were unrelated (2,128 observed vs 1,703.39 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 3.290e-129 (FDR adjusted q: 6.579e-129)

### MonthlyCharges vs tenure
- **Explanation:** MonthlyCharges and tenure are positively associated (Spearman rank correlation rho = 0.28; n = 7,043). The relationship is monotonic and may not be linear. The association is small. After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). The data were not close enough to the shape a parametric test needs, so a rank-based test was used instead. This is an association, not evidence of cause and effect.
- **P-value:** 1.027e-123 (FDR adjusted q: 2.033e-123)

### Churn vs DeviceProtection
- **Explanation:** Churn and DeviceProtection are associated (Cramér's V = 0.28, small; n = 7,043). The largest departure from independence: fewer records with Churn = No and DeviceProtection = No than expected if the columns were unrelated (1,884 observed vs 2,273.68 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 5.505e-122 (FDR adjusted q: 1.078e-121)

### InternetService vs SeniorCitizen
- **Explanation:** InternetService and SeniorCitizen are associated (Cramér's V = 0.26, small; n = 7,043). The largest departure from independence: fewer records with InternetService = Fiber optic and SeniorCitizen = 0 than expected if the columns were unrelated (2,265 observed vs 2,593.99 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 2.174e-108 (FDR adjusted q: 4.216e-108)

### MonthlyCharges vs SeniorCitizen
- **Explanation:** Among 7,043 records, the average MonthlyCharges was 61.85 for SeniorCitizen = 0 and 79.82 for SeniorCitizen = 1 (difference -17.97, CI -19.55 to -16.39). On average, MonthlyCharges is higher for SeniorCitizen = 1. The difference is medium (Hedges' g = -0.61, CI -0.68 to -0.55). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 3.826e-98 (FDR adjusted q: 7.343e-98)

### PaperlessBilling vs PaymentMethod
- **Explanation:** PaperlessBilling and PaymentMethod are associated (Cramér's V = 0.25, small; n = 7,043). The largest departure from independence: fewer records with PaperlessBilling = No and PaymentMethod = Electronic check than expected if the columns were unrelated (623 observed vs 964.40 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 4.115e-94 (FDR adjusted q: 7.819e-94)

### Contract vs Dependents
- **Explanation:** Contract and Dependents are associated (Cramér's V = 0.24, small; n = 7,043). The largest departure from independence: more records with Contract = Month-to-month and Dependents = No than expected if the columns were unrelated (3,086 observed vs 2,714.10 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 6.153e-92 (FDR adjusted q: 1.157e-91)

### Churn vs StreamingMovies
- **Explanation:** Churn and StreamingMovies are associated (Cramér's V = 0.23, small; n = 7,043). The largest departure from independence: more records with Churn = No and StreamingMovies = No internet service than expected if the columns were unrelated (1,413 observed vs 1,121.05 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 2.668e-82 (FDR adjusted q: 4.969e-82)

### Churn vs StreamingTV
- **Explanation:** Churn and StreamingTV are associated (Cramér's V = 0.23, small; n = 7,043). The largest departure from independence: more records with Churn = No and StreamingTV = No internet service than expected if the columns were unrelated (1,413 observed vs 1,121.05 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 5.529e-82 (FDR adjusted q: 1.020e-81)

### MultipleLines vs PaymentMethod
- **Explanation:** MultipleLines and PaymentMethod are associated (Cramér's V = 0.17, small; n = 7,043). The largest departure from independence: fewer records with MultipleLines = Yes and PaymentMethod = Mailed check than expected if the columns were unrelated (348 observed vs 680.00 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 1.137e-81 (FDR adjusted q: 2.077e-81)

### SeniorCitizen vs TechSupport
- **Explanation:** SeniorCitizen and TechSupport are associated (Cramér's V = 0.22, small; n = 7,043). The largest departure from independence: fewer records with SeniorCitizen = 0 and TechSupport = No than expected if the columns were unrelated (2,643 observed vs 2,909.86 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 1.690e-77 (FDR adjusted q: 3.058e-77)

### TotalCharges vs Churn
- **Explanation:** Among 7,032 records, the average TotalCharges was 2,555.34 for Churn = No and 1,531.80 for Churn = Yes (difference 1,023.55, CI 916.81 to 1,130.28). On average, TotalCharges is higher for Churn = No. The difference is small (Hedges' g = 0.46, CI 0.41 to 0.51). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 1.152e-75 (FDR adjusted q: 2.066e-75)

### MonthlyCharges vs Churn
- **Explanation:** Among 7,043 records, the average MonthlyCharges was 61.27 for Churn = No and 74.44 for Churn = Yes (difference -13.18, CI -14.58 to -11.77). On average, MonthlyCharges is higher for Churn = Yes. The difference is small (Hedges' g = -0.45, CI -0.50 to -0.39). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 8.592e-73 (FDR adjusted q: 1.526e-72)

### Dependents vs SeniorCitizen
- **Explanation:** Dependents and SeniorCitizen are associated (Cramér's V = 0.21, small; n = 7,043). The largest departure from independence: fewer records with Dependents = No and SeniorCitizen = 0 than expected if the columns were unrelated (3,882 observed vs 4,133.13 expected). The odds ratio is 0.17 (CI 0.13 to 0.21). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 2.777e-70 (FDR adjusted q: 4.885e-70)

### OnlineSecurity vs SeniorCitizen
- **Explanation:** OnlineSecurity and SeniorCitizen are associated (Cramér's V = 0.21, small; n = 7,043). The largest departure from independence: fewer records with OnlineSecurity = No and SeniorCitizen = 0 than expected if the columns were unrelated (2,690 observed vs 2,930.81 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 7.339e-69 (FDR adjusted q: 1.279e-68)

### Dependents vs OnlineSecurity
- **Explanation:** Dependents and OnlineSecurity are associated (Cramér's V = 0.19, small; n = 7,043). The largest departure from independence: more records with Dependents = No and OnlineSecurity = No than expected if the columns were unrelated (2,754 observed vs 2,450.04 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 1.249e-58 (FDR adjusted q: 2.157e-58)

### PaymentMethod vs SeniorCitizen
- **Explanation:** PaymentMethod and SeniorCitizen are associated (Cramér's V = 0.19, small; n = 7,043). The largest departure from independence: fewer records with PaymentMethod = Electronic check and SeniorCitizen = 0 than expected if the columns were unrelated (1,771 observed vs 1,981.52 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 2.381e-58 (FDR adjusted q: 4.075e-58)

### Churn vs PaperlessBilling
- **Explanation:** Churn and PaperlessBilling are associated (Cramér's V = 0.19, small; n = 7,043). The largest departure from independence: more records with Churn = No and PaperlessBilling = No than expected if the columns were unrelated (2,403 observed vs 2,109.86 expected). The odds ratio is 2.59 (CI 2.30 to 2.91). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 2.615e-58 (FDR adjusted q: 4.435e-58)

### SeniorCitizen vs StreamingMovies
- **Explanation:** SeniorCitizen and StreamingMovies are associated (Cramér's V = 0.19, small; n = 7,043). The largest departure from independence: more records with SeniorCitizen = 0 and StreamingMovies = No internet service than expected if the columns were unrelated (1,474 observed vs 1,278.56 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 2.463e-55 (FDR adjusted q: 4.141e-55)

### SeniorCitizen vs StreamingTV
- **Explanation:** SeniorCitizen and StreamingTV are associated (Cramér's V = 0.18, small; n = 7,043). The largest departure from independence: more records with SeniorCitizen = 0 and StreamingTV = No internet service than expected if the columns were unrelated (1,474 observed vs 1,278.56 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 2.115e-53 (FDR adjusted q: 3.526e-53)

### DeviceProtection vs SeniorCitizen
- **Explanation:** DeviceProtection and SeniorCitizen are associated (Cramér's V = 0.18, small; n = 7,043). The largest departure from independence: more records with DeviceProtection = No internet service and SeniorCitizen = 0 than expected if the columns were unrelated (1,474 observed vs 1,278.56 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 5.535e-52 (FDR adjusted q: 9.145e-52)

### OnlineBackup vs SeniorCitizen
- **Explanation:** OnlineBackup and SeniorCitizen are associated (Cramér's V = 0.18, small; n = 7,043). The largest departure from independence: more records with OnlineBackup = No internet service and SeniorCitizen = 0 than expected if the columns were unrelated (1,474 observed vs 1,278.56 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 8.120e-52 (FDR adjusted q: 1.330e-51)

### Dependents vs TechSupport
- **Explanation:** Dependents and TechSupport are associated (Cramér's V = 0.18, small; n = 7,043). The largest departure from independence: more records with Dependents = No and TechSupport = No than expected if the columns were unrelated (2,711 observed vs 2,432.53 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 1.352e-51 (FDR adjusted q: 2.195e-51)

### PhoneService vs StreamingTV
- **Explanation:** PhoneService and StreamingTV are associated (Cramér's V = 0.18, small; n = 7,043). The largest departure from independence: fewer records with PhoneService = No and StreamingTV = No internet service than expected if the columns were unrelated (0 observed vs 147.77 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 1.618e-50 (FDR adjusted q: 2.605e-50)

### Dependents vs InternetService
- **Explanation:** Dependents and InternetService are associated (Cramér's V = 0.18, small; n = 7,043). The largest departure from independence: more records with Dependents = No and InternetService = Fiber optic than expected if the columns were unrelated (2,434 observed vs 2,168.47 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 2.001e-50 (FDR adjusted q: 3.195e-50)

### Contract vs PaperlessBilling
- **Explanation:** Contract and PaperlessBilling are associated (Cramér's V = 0.18, small; n = 7,043). The largest departure from independence: fewer records with Contract = Month-to-month and PaperlessBilling = No than expected if the columns were unrelated (1,289 observed vs 1,580.15 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 5.451e-49 (FDR adjusted q: 8.631e-49)

### PhoneService vs StreamingMovies
- **Explanation:** PhoneService and StreamingMovies are associated (Cramér's V = 0.18, small; n = 7,043). The largest departure from independence: fewer records with PhoneService = No and StreamingMovies = No internet service than expected if the columns were unrelated (0 observed vs 147.77 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 6.373e-49 (FDR adjusted q: 1.001e-48)

### PhoneService vs TechSupport
- **Explanation:** PhoneService and TechSupport are associated (Cramér's V = 0.18, small; n = 7,043). The largest departure from independence: fewer records with PhoneService = No and TechSupport = No internet service than expected if the columns were unrelated (0 observed vs 147.77 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 1.256e-48 (FDR adjusted q: 1.957e-48)

### OnlineSecurity vs PhoneService
- **Explanation:** OnlineSecurity and PhoneService are associated (Cramér's V = 0.18, small; n = 7,043). The largest departure from independence: fewer records with OnlineSecurity = No internet service and PhoneService = No than expected if the columns were unrelated (0 observed vs 147.77 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 3.017e-48 (FDR adjusted q: 4.660e-48)

### OnlineBackup vs PhoneService
- **Explanation:** OnlineBackup and PhoneService are associated (Cramér's V = 0.17, small; n = 7,043). The largest departure from independence: fewer records with OnlineBackup = No internet service and PhoneService = No than expected if the columns were unrelated (0 observed vs 147.77 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 2.108e-46 (FDR adjusted q: 3.229e-46)

### DeviceProtection vs PhoneService
- **Explanation:** DeviceProtection and PhoneService are associated (Cramér's V = 0.17, small; n = 7,043). The largest departure from independence: fewer records with DeviceProtection = No internet service and PhoneService = No than expected if the columns were unrelated (0 observed vs 147.77 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 3.873e-46 (FDR adjusted q: 5.887e-46)

### TotalCharges vs PhoneService
- **Explanation:** Among 7,032 records, the average TotalCharges was 1,500.43 for PhoneService = No and 2,367.11 for PhoneService = Yes (difference -866.67, CI -982.73 to -750.62). On average, TotalCharges is higher for PhoneService = Yes. The difference is small (Hedges' g = -0.38, CI -0.46 to -0.31). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 9.101e-45 (FDR adjusted q: 1.372e-44)

### Churn vs Dependents
- **Explanation:** Churn and Dependents are associated (Cramér's V = 0.16, small; n = 7,043). The largest departure from independence: fewer records with Churn = No and Dependents = No than expected if the columns were unrelated (3,390 observed vs 3,623.93 expected). The odds ratio is 0.40 (CI 0.35 to 0.46). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 3.276e-43 (FDR adjusted q: 4.901e-43)

### DeviceProtection vs Partner
- **Explanation:** DeviceProtection and Partner are associated (Cramér's V = 0.17, small; n = 7,043). The largest departure from independence: fewer records with DeviceProtection = Yes and Partner = No than expected if the columns were unrelated (995 observed vs 1,252.09 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 3.696e-43 (FDR adjusted q: 5.486e-43)

### MultipleLines vs PaperlessBilling
- **Explanation:** MultipleLines and PaperlessBilling are associated (Cramér's V = 0.17, small; n = 7,043). The largest departure from independence: fewer records with MultipleLines = Yes and PaperlessBilling = No than expected if the columns were unrelated (932 observed vs 1,211.52 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 4.826e-43 (FDR adjusted q: 7.108e-43)

### TotalCharges vs PaperlessBilling
- **Explanation:** Among 7,032 records, the average TotalCharges was 1,851.74 for PaperlessBilling = No and 2,579.84 for PaperlessBilling = Yes (difference -728.11, CI -831.59 to -624.62). On average, TotalCharges is higher for PaperlessBilling = Yes. The difference is small (Hedges' g = -0.33, CI -0.37 to -0.28). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 1.086e-42 (FDR adjusted q: 1.587e-42)

### Dependents vs OnlineBackup
- **Explanation:** Dependents and OnlineBackup are associated (Cramér's V = 0.16, small; n = 7,043). The largest departure from independence: fewer records with Dependents = No and OnlineBackup = No internet service than expected if the columns were unrelated (883 observed vs 1,068.83 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 3.060e-41 (FDR adjusted q: 4.438e-41)

### tenure vs Dependents
- **Explanation:** Among 7,043 records, the average tenure was 29.81 for Dependents = No and 38.37 for Dependents = Yes (difference -8.56, CI -9.80 to -7.33). On average, tenure is higher for Dependents = Yes. The difference is small (Hedges' g = -0.35, CI -0.40 to -0.30). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 3.911e-41 (FDR adjusted q: 5.630e-41)

### Partner vs PaymentMethod
- **Explanation:** Partner and PaymentMethod are associated (Cramér's V = 0.16, small; n = 7,043). The largest departure from independence: fewer records with Partner = No and PaymentMethod = Bank transfer (automatic) than expected if the columns were unrelated (637 observed vs 798.20 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 3.345e-40 (FDR adjusted q: 4.778e-40)

### PaperlessBilling vs SeniorCitizen
- **Explanation:** PaperlessBilling and SeniorCitizen are associated (Cramér's V = 0.16, small; n = 7,043). The largest departure from independence: more records with PaperlessBilling = No and SeniorCitizen = 0 than expected if the columns were unrelated (2,606 observed vs 2,406.31 expected). The odds ratio is 2.60 (CI 2.25 to 3.02). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 2.038e-39 (FDR adjusted q: 2.889e-39)

### Dependents vs DeviceProtection
- **Explanation:** Dependents and DeviceProtection are associated (Cramér's V = 0.16, small; n = 7,043). The largest departure from independence: fewer records with Dependents = No and DeviceProtection = No internet service than expected if the columns were unrelated (883 observed vs 1,068.83 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 1.067e-38 (FDR adjusted q: 1.502e-38)

### Churn vs SeniorCitizen
- **Explanation:** Churn and SeniorCitizen are associated (Cramér's V = 0.15, small; n = 7,043). The largest departure from independence: more records with Churn = No and SeniorCitizen = 0 than expected if the columns were unrelated (4,508 observed vs 4,335.05 expected). The odds ratio is 2.31 (CI 2.03 to 2.64). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 9.478e-37 (FDR adjusted q: 1.324e-36)

### OnlineBackup vs Partner
- **Explanation:** OnlineBackup and Partner are associated (Cramér's V = 0.15, small; n = 7,043). The largest departure from independence: fewer records with OnlineBackup = Yes and Partner = No than expected if the columns were unrelated (1,019 observed vs 1,255.71 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 1.100e-36 (FDR adjusted q: 1.525e-36)

### Churn vs Partner
- **Explanation:** Churn and Partner are associated (Cramér's V = 0.15, small; n = 7,043). The largest departure from independence: fewer records with Churn = No and Partner = No than expected if the columns were unrelated (2,441 observed vs 2,674.79 expected). The odds ratio is 0.50 (CI 0.45 to 0.56). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 1.519e-36 (FDR adjusted q: 2.091e-36)

### OnlineSecurity vs Partner
- **Explanation:** OnlineSecurity and Partner are associated (Cramér's V = 0.15, small; n = 7,043). The largest departure from independence: fewer records with OnlineSecurity = Yes and Partner = No than expected if the columns were unrelated (816 observed vs 1,043.76 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 4.581e-36 (FDR adjusted q: 6.261e-36)

### Dependents vs PaymentMethod
- **Explanation:** Dependents and PaymentMethod are associated (Cramér's V = 0.15, small; n = 7,043). The largest departure from independence: more records with Dependents = No and PaymentMethod = Electronic check than expected if the columns were unrelated (1,886 observed vs 1,656.47 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 1.794e-34 (FDR adjusted q: 2.434e-34)

### Dependents vs StreamingTV
- **Explanation:** Dependents and StreamingTV are associated (Cramér's V = 0.15, small; n = 7,043). The largest departure from independence: fewer records with Dependents = No and StreamingTV = No internet service than expected if the columns were unrelated (883 observed vs 1,068.83 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 8.219e-34 (FDR adjusted q: 1.107e-33)

### MultipleLines vs SeniorCitizen
- **Explanation:** MultipleLines and SeniorCitizen are associated (Cramér's V = 0.15, small; n = 7,043). The largest departure from independence: fewer records with MultipleLines = Yes and SeniorCitizen = 0 than expected if the columns were unrelated (2,306 observed vs 2,489.26 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 1.295e-33 (FDR adjusted q: 1.733e-33)

### MultipleLines vs Partner
- **Explanation:** MultipleLines and Partner are associated (Cramér's V = 0.14, small; n = 7,043). The largest departure from independence: fewer records with MultipleLines = Yes and Partner = No than expected if the columns were unrelated (1,289 observed vs 1,535.91 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 2.148e-32 (FDR adjusted q: 2.854e-32)

### Contract vs SeniorCitizen
- **Explanation:** Contract and SeniorCitizen are associated (Cramér's V = 0.14, small; n = 7,043). The largest departure from independence: fewer records with Contract = Month-to-month and SeniorCitizen = 0 than expected if the columns were unrelated (3,068 observed vs 3,246.68 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 2.213e-32 (FDR adjusted q: 2.920e-32)

### Dependents vs StreamingMovies
- **Explanation:** Dependents and StreamingMovies are associated (Cramér's V = 0.14, small; n = 7,043). The largest departure from independence: fewer records with Dependents = No and StreamingMovies = No internet service than expected if the columns were unrelated (883 observed vs 1,068.83 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 2.817e-31 (FDR adjusted q: 3.692e-31)

### Partner vs StreamingTV
- **Explanation:** Partner and StreamingTV are associated (Cramér's V = 0.14, small; n = 7,043). The largest departure from independence: fewer records with Partner = No and StreamingTV = Yes than expected if the columns were unrelated (1,186 observed vs 1,399.43 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 1.418e-29 (FDR adjusted q: 1.845e-29)

### Partner vs StreamingMovies
- **Explanation:** Partner and StreamingMovies are associated (Cramér's V = 0.13, small; n = 7,043). The largest departure from independence: more records with Partner = No and StreamingMovies = No than expected if the columns were unrelated (1,642 observed vs 1,439.75 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 2.103e-26 (FDR adjusted q: 2.718e-26)

### Partner vs TechSupport
- **Explanation:** Partner and TechSupport are associated (Cramér's V = 0.13, small; n = 7,043). The largest departure from independence: fewer records with Partner = No and TechSupport = Yes than expected if the columns were unrelated (865 observed vs 1,056.68 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 1.211e-25 (FDR adjusted q: 1.554e-25)

### Dependents vs PaperlessBilling
- **Explanation:** Dependents and PaperlessBilling are associated (Cramér's V = 0.11, small; n = 7,043). The largest departure from independence: fewer records with Dependents = No and PaperlessBilling = No than expected if the columns were unrelated (1,835 observed vs 2,011.58 expected). The odds ratio is 0.61 (CI 0.55 to 0.68). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 9.011e-21 (FDR adjusted q: 1.149e-20)

### MonthlyCharges vs Dependents
- **Explanation:** Among 7,043 records, the average MonthlyCharges was 67.00 for Dependents = No and 59.52 for Dependents = Yes (difference 7.48, CI 5.91 to 9.05). On average, MonthlyCharges is higher for Dependents = No. The difference is small (Hedges' g = 0.25, CI 0.20 to 0.30). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 1.276e-20 (FDR adjusted q: 1.616e-20)

### Contract vs MultipleLines
- **Explanation:** Contract and MultipleLines are associated (Cramér's V = 0.08, small; n = 7,043). The largest departure from independence: more records with Contract = Two year and MultipleLines = Yes than expected if the columns were unrelated (873 observed vs 715.01 expected). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 7.796e-19 (FDR adjusted q: 9.809e-19)

### TotalCharges vs SeniorCitizen
- **Explanation:** Among 7,032 records, the average TotalCharges was 2,181.09 for SeniorCitizen = 0 and 2,810.47 for SeniorCitizen = 1 (difference -629.38, CI -778.00 to -480.75). On average, TotalCharges is higher for SeniorCitizen = 1. The difference is small (Hedges' g = -0.28, CI -0.34 to -0.22). After correcting for 190 tests, the association is statistically supported (adjusted p <0.001). This is an association, not evidence of cause and effect.
- **P-value:** 2.121e-16 (FDR adjusted q: 2.651e-16)
