# US 2026 Form 1099-NEC Split-Threshold Rules & Synthetic Vendor Ledger Fixtures

Machine-readable 2026 Form 1099-NEC threshold triage reference (`$2,000` federal vs. `$600` non-conforming state triggers in WI, MS, VT, and MA, plus 1099-K credit-card/PayPal exclusions and attorney exceptions) with synthetic vendor ledger CSV test cases.

- **Free 100% Browser-Local 2026 Vendor Ledger Triage Tool (0 KB uploaded, zero TINs leave your browser):** https://threshold1099.com/
- **$600 State Exceptions Guide (WI, MS, VT, MA):** https://threshold1099.com/600-dollar-state-1099-exceptions-wi-ms-vt-ma
- **1099-K Card/PayPal Exclusion Guide:** https://threshold1099.com/1099-k-card-paypal-exclusion-quickbooks-csv

## Files
- `rules-2026.json`: Structured JSON summary of 2026 federal vs. state split triggers and exclusions.
- `fixtures/sample-2026-vendor-ledger.csv`: Synthetic 8-row vendor payout ledger covering federal >= `$2,000`, WI/MA `$600-$1,999` state-only flags (CF/SF blind spot), credit card / PayPal 1099-K exclusions, attorney fees, and duplicate vendor name casing.

*Disclaimer: Informational reference only, not tax or legal advice. Always verify current state DOR instructions with your CPA or tax preparer.*
