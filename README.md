# EU E-Invoice Test Samples & EN 16931 Error-Code Reference

Clean, realistic **ZUGFeRD 2.x (PDF/A-3 + CII)**, **XRechnung 3.0 (UBL/CII)**, **Factur-X 1.0 (France)**, and **Peppol BIS Billing 3.0 (Belgium/EU)** test fixtures—both compliant and intentionally broken—plus a plain-English error code cheat sheet for Stripe, Shopify, and custom ERP integrations.

> **Test any file privately (0 bytes uploaded):** Drop any XML or PDF/A-3 file from this repo into the free zero-upload browser validator at **[SealInvoice.com](https://sealinvoice.com/)** — PDF/A-3 XML extraction, EN 16931 validation, and visual invoice rendering execute 100% locally in your browser.

---

## Included Test Fixtures

| File | Standard | Expected Result | Notes |
|---|---|---|---|
| `samples/valid/zugferd-2.x-pdfa3-stripe-example.pdf` | ZUGFeRD 2.x / Factur-X PDF/A-3 | PASS (0 errors) | Hybrid PDF/A-3B with compressed `factur-x.xml` & XMP `pdfaid:part=3` |
| `samples/valid/zugferd-2.2-en16931-de.xml` | ZUGFeRD 2.2 (DE, CII) | PASS (0 errors) | 19% German MwSt, IBAN, seller VAT ID |
| `samples/valid/factur-x-1.0-en16931-fr.xml` | Factur-X 1.0 (FR, CII) | PASS (0 errors) | French SIREN (`schemeID=0002`) + 20% TVA |
| `samples/valid/peppol-bis-3.0-be.xml` | Peppol BIS 3.0 (BE, UBL) | PASS (0 errors) | Belgian `0208` KBO/BCE EndpointIDs |
| `samples/invalid/xrechnung-3.0-br-de-15-br-de-2-br-co-15.xml` | XRechnung 3.0 (DE, UBL) | FAIL (3 errors) | Triggers `BR-DE-15`, `BR-DE-2`, and `BR-CO-15` |

---

## Quick EN 16931 & XRechnung Error Code Cheat Sheet

| Code | Standard | Cause | Fix Guide |
|---|---|---|---|
| `BR-DE-15` | XRechnung 3.0 | Missing `BuyerReference` (BT-10 / Leitweg-ID or PO code) | [How to fix BR-DE-15](https://sealinvoice.com/errors/br-de-15/) |
| `BR-DE-2` | XRechnung 3.0 | Incomplete Seller Contact (BG-6 needs Name + Phone + Email) | [How to fix BR-DE-2](https://sealinvoice.com/errors/br-de-2/) |
| `BR-CO-15` / `BR-S-08` | EN 16931 | €0.01 VAT rounding mismatch (common on Stripe/Shopify) | [How to fix BR-CO-15](https://sealinvoice.com/errors/br-co-15/) |
| `FX-PROFILE-01` | ZUGFeRD / Factur-X | Uses `MINIMUM` or `BASIC WL` profile without line items | [Fix Factur-X MINIMUM](https://sealinvoice.com/errors/factur-x-minimum-profile/) |
| `PEPPOL-EN16931-R010` | Peppol BIS 3.0 | Missing Buyer/Seller `EndpointID` / EAS `schemeID` | [Fix Peppol R010](https://sealinvoice.com/errors/peppol-en16931-r010/) |

Browse the full index at **[sealinvoice.com/error-codes/](https://sealinvoice.com/error-codes/)**, or try the dedicated free local checkers:
- [ZUGFeRD Validator](https://sealinvoice.com/zugferd-validator/) · [XRechnung Validator](https://sealinvoice.com/xrechnung-validator/) · [XRechnung Viewer](https://sealinvoice.com/xrechnung-viewer/) · [Factur-X Validator](https://sealinvoice.com/factur-x-validator/) · [Peppol Validator](https://sealinvoice.com/peppol-validator/)

## License

MIT — free to use in CI test suites, accounting parsers, and e-invoicing pipelines.
