Simp Money calculator repair audit - 2026-08-14

Fixed:
- Added page-wide language selector on site-header pages.
- Added Google Translate integration for English, Hindi, Bengali, Marathi, Tamil, Telugu and Gujarati.
- Added persistent language selection.
- Added browser-region based currency auto-detection with manual currency override.
- Added shared currency formatting for calculator results.
- Added shared calculator core and normalized calculator page scripts.
- Repaired Income Tax Calculator element/JS mismatch and implemented AY 2026-27 slabs/rebate/cess.
- Repaired calculator pages whose HTML IDs no longer matched their old JavaScript.
- Added shared calculation handlers for EMI, loans, investments, deposits, GST, tax, retirement, inflation, DTI and other calculators.
- Redirected legacy income-tax.html, simple-interest.html and nvestment-calculator.html aliases to canonical pages.

Validation:
- All JavaScript files pass node --check.
- 23 canonical calculator pages were executed against a DOM test harness; no calculator-core runtime errors were detected and representative result fields populated.
- Currency formatting was tested for INR, USD and GBP.
