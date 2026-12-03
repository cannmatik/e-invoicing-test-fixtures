# Global E-Invoicing Test Fixtures (2027 Mandates)

Curated valid and intentionally invalid XML test fixtures alongside real ZUGFeRD 2.5, Factur-X 1.09, and Peppol/PINT AE PDF outputs published by [Sorgera Services](https://services.sorgera.com).

Use these files to benchmark validators, verify Schematron/XSD error handling in CI/CD, and test PDF/A-3B converters before **January 2027 legal mandates** (UAE PINT AE & Germany E-Rechnungspflicht).

---

## Repository Structure

| Folder | Standard / Jurisdiction | Included Valid & Negative Samples | Live Browser Validator / Tool |
| :--- | :--- | :--- | :--- |
| `samples/uae-pint-ae/` | **UAE FTA PINT AE** (`v1.0.5` & `2026-11`) | Extensive USD/AED FX, Exports, Reverse Charge, Bad TRN/VAT Rate, Wrong BIS Customization | [UAE PINT AE Validator](https://services.sorgera.com/peppol/pint-ae-validator) · [UAE 2027 Rules Guide](https://services.sorgera.com/guides/uae-pint-ae-validation-rules) |
| `samples/peppol-bis-3/` | **Peppol BIS 3.0 / 3.1** (EN 16931) | CreditNote, Multi-VAT Decimals, Self-Billing, `BR-CO-10`, `BR-CO-15`, German relative URI | [Peppol Validator](https://services.sorgera.com/peppol/xml-validator) · [BIS Error Guide](https://services.sorgera.com/guides/peppol-bis-3-validation-errors) |
| `samples/ksef-fa3/` | **Poland KSeF 2.0 FA(3)** (MF XSD) | Standard PLN VAT, Correction (`KOR`), EUR FX, Bad NIP (`12345`), Missing `P_2` | [KSeF FA(3) Validator](https://services.sorgera.com/ksef/validator) · [KSeF FA(3) Guide](https://services.sorgera.com/guides/ksef-fa3-validation-guide) |
| `samples/pint-global/` | **Global PINT** (AU/NZ, SG, JP, MY, OM, EU) | Valid invoices/credit notes & CustomizationID mismatch fixtures per country | [Compliance Guides Hub](https://services.sorgera.com/guides) |
| `samples/pdf-outputs/` | **ZUGFeRD 2.5, Factur-X 1.09 & Peppol PDF** | Real `zugferd-2.5.pdf` & `factur-x-1.09.pdf` Hybrid PDF/A-3B outputs + `source-ubl.xml` | [Germany ZUGFeRD Converter](https://services.sorgera.com/germany/ubl-to-zugferd) · [France Factur-X Converter](https://services.sorgera.com/france/xml-to-pdf) |

---

## Quick Testing via CLI, REST API & Remote MCP

### 1. Free Browser Validators (No Signup)
- **Germany ZUGFeRD 2.5 & XRechnung 3.0:** https://services.sorgera.com/germany/validator ([2027 Mandate Guide](https://services.sorgera.com/guides/germany-zugferd-xrechnung-2027))
- **Germany UBL to ZUGFeRD 2.5 Hybrid PDF/A-3B:** https://services.sorgera.com/germany/ubl-to-zugferd
- **UAE PINT AE Validator:** https://services.sorgera.com/peppol/pint-ae-validator
- **Peppol & UAE XML to PDF (12 Languages + Arabic RTL):** https://services.sorgera.com/peppol/xml-to-pdf-v2
- **France Factur-X & FNFE CTC Validator:** https://services.sorgera.com/france/validator
- **Poland KSeF FA(3) Validator & PDF Converter:** https://services.sorgera.com/ksef/validator

### 2. Agent-Native CLI (`@sorgera/cli`)
```bash
npx @sorgera/cli validate pint --jurisdiction ae --file samples/uae-pint-ae/pint-ae-valid-extensive.xml --json
npx @sorgera/cli validate peppol --file samples/peppol-bis-3/bis-invalid-totals-br-co-10.xml --json
npx @sorgera/cli validate ksef --file samples/ksef-fa3/ksef-invalid-bad-nip.xml --json
```

### 3. Remote Streamable HTTP MCP Server
- **Endpoint:** `https://services.sorgera.com/api/mcp`
- **Discovery Card:** `https://services.sorgera.com/.well-known/mcp.json`
- **LLM Context:** [`llms.txt`](https://services.sorgera.com/llms.txt) · [`llms-full.txt`](https://services.sorgera.com/llms-full.txt)

---

## License
MIT © [Sorgera Services](https://services.sorgera.com)
