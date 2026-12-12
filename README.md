# Awesome-Sales-Tax-Vat-Compliance

# Top Sales Tax & VAT Compliance Ecosystem

**Curated List of SaaS/Hosted Platforms & Open-Source GitHub Projects**  
*Focused on Automated Sales Tax, VAT & GST Calculation, E-Invoicing (Peppol/UBL/IRN), Tax Nexus & Rate Engines, ERP Localization Modules & Tax Return Reporting*  
**Last updated: December 2026**

This repository tracks notable **SaaS/hosted platforms** and **open-source projects** for **Sales Tax & VAT Compliance**. These systems automate real-time indirect tax calculation at checkout, validate customer VAT/GST/EIN tax IDs, monitor economic nexus thresholds across jurisdictions, generate compliant e-invoices (UBL, Peppol, FatturaPA, GST IRN), and prepare audit-ready tax filings.

**Examples** include Xero Sales Tax Management, Avalara, TaxJar, Anrok, Sovos, Vertex, Sphere, Numeral, Zamp, and Quaderno (the category leaders).

**Open-source emphasis**: Direct government tax-remittance filing portals require commercial licensing, so this section is heavily expanded with every major active project for open-source tax calculation engines, e-invoicing & Peppol/UBL compliance toolkits, ERP indirect-tax localization suites (EU VAT, Indian GST, US Sales Tax), VAT ID validation libraries, and open-source accounting/commerce tax plugins — ideal for fintech engineers, e-commerce developers, CFO data teams, and ERP architects.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Xero (Sales Tax, VAT & GST Management)](https://xero.com)**  
  Cloud accounting platform featuring automated sales tax calculations, Making Tax Digital (MTD) VAT filing, GST/BAS reporting, and native Avalara integration.

- **[Avalara (AvaTax & Returns)](https://avalara.com)**  
  Enterprise tax compliance automation suite delivering real-time rooftop-accurate sales tax, global VAT/GST determination, exemption certificate management, and automated returns.

- **[TaxJar (a Stripe Company)](https://taxjar.com)**  
  Cloud sales tax automation platform tailored for e-commerce and SaaS businesses offering nexus tracking, real-time rate APIs, rooftop calculation, and AutoFile remittance.

- **[Anrok](https://anrok.com)**  
  Global sales tax, VAT, and GST compliance platform purpose-built for SaaS, digital goods, and AI companies with automated nexus monitoring and filing.

- **[Sovos](https://sovos.com)**  
  Global tax compliance and continuous transaction controls (CTC) platform specializing in real-time e-invoicing mandates, VAT reporting, and enterprise tax determination.

- **[Vertex](https://vertexinc.com)**  
  Enterprise indirect tax software providing high-volume sales tax, use tax, and global VAT calculation engines integrated with SAP, Oracle, and NetSuite.

- **[Sphere](https://getsphere.com)**  
  AI-native global tax engine automating cross-border VAT, GST, and sales tax registration, real-time calculation, and local filings for software and digital businesses.

- **[Numeral](https://numeralhq.com)**  
  Automated sales tax and VAT compliance platform handling economic nexus tracking, state/country registrations, real-time checkout calculation, and filings.

- **[Zamp](https://zamp.com)**  
  Managed sales tax solution combining real-time tax calculation APIs, nexus monitoring, and concierge tax registration and filing for growing commerce brands.

- **[Quaderno](https://quaderno.io)**  
  Automated tax compliance platform for digital products and SaaS offering instant VAT/GST/sales tax calculation, compliant tax receipts, and threshold alerts.

## Open-Source GitHub Projects

- **[India Compliance (`resilient-tech/india-compliance`)](https://github.com)**  
  Flagship open-source indirect tax compliance suite for Frappe/ERPNext automating Indian GST e-Invoicing (IRN), e-Waybills, GSTR-1/2B/3B reconciliation, and HSN/SAC rules.

- **[ERPNext Tax & Localization Engine (`frappe/erpnext`)](https://github.com)**  
  Comprehensive open-source ERP featuring configurable tax templates, tax withholding rules, multi-tier compound taxes, and localized VAT/GST/Sales Tax compliance reports.

- **[Odoo Accounting & Fiscal Localizations (`odoo/odoo`)](https://github.com)**  
  Modular open-source ERP providing 80+ country-specific fiscal localizations, automated tax mapping via Fiscal Positions, VIES VAT validation, and e-invoicing formats.

- **[Dolibarr ERP & CRM (VAT & Multi-Tax Engine)](https://github.com)**  
  All-in-one open-source ERP and CRM for SMBs supporting European VAT journals, reverse-charge rules, multi-rate sales taxes, and exportable tax audit files (FEC).

- **[Akaunting (`akaunting/akaunting`)](https://github.com)**  
  Free, open-source online accounting software built on Laravel featuring configurable tax rates, compound taxes, tax summary reports, and localized tax apps.

- **[Bigcapital (`bigcapitalhq/bigcapital`)](https://github.com)**  
  Modern open-source double-entry accounting platform providing structured tax rate management, line-item tax calculations, and real-time tax liability ledgers.

- **[Saleor (`saleor/saleor`)](https://github.com)**  
  Composable open-source headless e-commerce platform offering built-in flat/country tax classes alongside pluggable Tax App webhooks for Avalara, TaxJar, and custom engines.

- **[Medusa (`medusajs/medusa`)](https://github.com)**  
  Modular open-source commerce engine featuring region-based VAT/sales tax configurations, tax-inclusive pricing support, and extensible `ITaxProvider` interfaces.

- **[Lago (`getlago/lago`)](https://github.com)**  
  Open-source metering and usage-based billing platform supporting customer-level tax rates, multi-rate line-item taxation, and compliant PDF tax invoice generation.

- **[Kill Bill (`killbill/killbill`)](https://github.com)**  
  Established open-source subscription billing and payments platform featuring plugin hooks for real-time external tax calculation and itemized tax invoice rendering.

- **[Invoice Ninja (`invoiceninja/invoiceninja`)](https://github.com)**  
  Popular open-source invoicing platform supporting multi-tier invoice/item tax rates, tax-inclusive calculations, client VAT/TIN fields, and tax summary exports.

- **[Invopop / GOBL (`invopop/gobl`)](https://github.com)**  
  Open-source Global Open Business Language (Go library & JSON schema) designed to calculate taxes and convert business invoices into country-specific e-invoicing formats (Peppol, Verifactu, FatturaPA).

- **[ph-ubl & Peppol / EN 16931 Toolkits (`phax/ph-ubl`)](https://github.com)**  
  Comprehensive open-source Java libraries for generating, parsing, and validating OASIS UBL, CII, and European Peppol BIS e-invoices for mandatory B2B/B2G VAT compliance.

- **[Mustangproject (`ZUGFeRD/mustangproject`)](https://github.com)**  
  Open-source Java library and CLI for reading, writing, and validating ZUGFeRD and Factur-X hybrid PDF/XML e-invoices required for European VAT compliance.

- **[pyvat (`iconfinder/pyvat`) & VAT Validation Libraries (`jsvat` / `go-vat`)](https://github.com)**  
  Open-source Python, JavaScript, and Go utilities for validating European Union and UK VAT identification numbers against syntax rules and official VIES registries.

- **[Sales Tax Rates Datasets (`valeriansaliou/node-sales-tax` & `tax-rates`)](https://github.com)**  
  Open-source Node.js library and community-curated tax rate datasets calculating global VAT, GST, and US/Canadian state sales taxes with reverse-charge logic.

- **[LedgerSMB (`ledgersmb/LedgerSMB`)](https://github.com)**  
  PostgreSQL-backed open-source ERP and double-entry accounting system featuring date-effective tax rate histories, multi-jurisdiction tax accounts, and auditable tax reports.

- **[Tryton (`tryton/tryton`)](https://github.com)**  
  Modular open-source business platform offering rule-based tax determination, European EC Sales Lists, Intrastat reporting, and localized chart-of-accounts modules.

- **[PrestaShop (`PrestaShop/PrestaShop`) & WooCommerce (`woocommerce/woocommerce`)](https://github.com)**  
  Leading open-source e-commerce platforms featuring configurable jurisdiction tax tables, digital-goods VAT location rules, and automated tax calculation plugins.

- **[n8n (`n8n-io/n8n`)](https://github.com)**  
  Fair-code/open-source workflow automation platform used to monitor revenue thresholds across states/countries, validate VIES/GSTIN numbers on signup, and sync tax ledgers.

### Additional Strong Open-Source Options

- **[OpenFisca (`openfisca/openfisca-core`)](https://github.com)** for an open-source legislation-as-code engine enabling teams to codify statutory tax brackets, exemptions, and regional tax rules.
- **[Beancount (`beancount/beancount`) & hledger (`simonmichael/hledger`)](https://github.com)** for programmatic plain-text double-entry ledgers ideal for tracking collected VAT/GST liabilities and input tax credits separately from revenue.
- **[Grist (`gristlabs/grist-core`)](https://github.com)** for a modern relational spreadsheet with Python formulas—ideal for building economic nexus threshold trackers across 50 US states and global jurisdictions.
