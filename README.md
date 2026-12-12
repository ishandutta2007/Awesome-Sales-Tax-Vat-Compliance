![Awesome Sales Tax & VAT Compliance Banner](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🧾 Awesome-Sales-Tax-Vat-Compliance

## 🌐 Top Sales Tax & VAT Compliance Ecosystem

**Curated List of SaaS/Hosted Platforms & Open-Source GitHub Projects**

*Focused on Automated Sales Tax, VAT & GST Calculation, E-Invoicing (Peppol/UBL/IRN), Tax Nexus & Rate Engines, ERP Localization Modules & Tax Return Reporting*

**Last updated: December 2026**

This repository tracks notable **SaaS/hosted platforms** and **open-source projects** for **Sales Tax & VAT Compliance**. These systems automate real-time indirect tax calculation at checkout, validate customer VAT/GST/EIN tax IDs, monitor economic nexus thresholds across jurisdictions, generate compliant e-invoices (UBL, Peppol, FatturaPA, GST IRN), and prepare audit-ready tax filings.

**Examples** include Xero Sales Tax Management, Avalara, TaxJar, Anrok, Sovos, Vertex, Sphere, Numeral, Zamp, and Quaderno (the category leaders).

**Open-source emphasis**: Direct government tax-remittance filing portals require commercial licensing, so this section is heavily expanded with every major active project for open-source tax calculation engines, e-invoicing & Peppol/UBL compliance toolkits, ERP indirect-tax localization suites (EU VAT, Indian GST, US Sales Tax), VAT ID validation libraries, and open-source accounting/commerce tax plugins — ideal for fintech engineers, e-commerce developers, CFO data teams, and ERP architects.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The global indirect tax and sales tax compliance software market is estimated at **$10B–$14B+ annually** (growing ~11–13% CAGR), driven by post-Wayfair US economic nexus rules and mandatory real-time e-invoicing (CTC) mandates across Europe, LATAM, and APAC. The sector is **moderately fragmented** rather than winner-take-all: enterprise incumbents (Avalara, Vertex, Sovos) dominate complex ERP deployments, while fast-growing vertical/API-first challengers (Anrok, Numeral, Sphere, Zamp) capture modern SaaS, AI, and e-commerce brands.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Pricing (Starting Tier) | Free Tier / Trial Limit | Company Size (Revenue / Valuation) |
| --- | --- | --- | --- | --- |
| **[Avalara (AvaTax & Returns)](https://avalara.com)** | Enterprise tax compliance automation suite delivering real-time rooftop-accurate sales tax, global VAT/GST determination, exemption certificate management, and automated returns. | $79/month per state ($799/state/year) for Avalara Select; $0/month for participating SST states | 90-day developer/API free trial (5 orders & 5 invoices/min, 1,000 total transactions/day cap; no self-serve production trial) | $8.4B valuation (Vista Equity Partners buyout, 2022) |
| **[Xero (Sales Tax, VAT & GST Management)](https://xero.com)** | Cloud accounting platform featuring automated sales tax calculations, Making Tax Digital (MTD) VAT filing, GST/BAS reporting, and native Avalara integration. | $27/month (Early plan, US) | 30-day free trial (full feature access, no credit card required; no permanent free tier) | ~$8.0B+ market cap (NZ$12B–$13.5B; ~US$1.6B–$1.7B / NZ$2.75B revenue) |
| **[Vertex](https://vertexinc.com)** | Enterprise indirect tax software providing high-volume sales tax, use tax, and global VAT calculation engines integrated with SAP, Oracle, and NetSuite. | $5,000+ estimated entry implementation (custom enterprise quote) | No public free trial (custom sales demo only) | ~$3.0B market cap (~$828.9M–$830.9M annual revenue guidance) |
| **[Sovos](https://sovos.com)** | Global tax compliance and continuous transaction controls (CTC) platform specializing in real-time e-invoicing mandates, VAT reporting, and enterprise tax determination. | Custom enterprise quote (plus 18–22% annual maintenance/support) | No free trial (custom sales demo only) | $1.5B+ valuation (~$400M–$475M+ est. annual revenue) |
| **[Anrok](https://anrok.com)** | Global sales tax, VAT, and GST compliance platform purpose-built for SaaS, digital goods, and AI companies with automated nexus monitoring and filing. | ~$499/month (Starter tier, plus ~30–40 bps per taxable transaction) | Evaluation/trial period available via sales demo (no self-serve permanent free tier) | $525M valuation (Series C; ~$50M est. ARR) |
| **[Numeral](https://numeralhq.com)** | Automated sales tax and VAT compliance platform handling economic nexus tracking, state/country registrations, real-time checkout calculation, and filings. | Free base nexus study; paid filing/calculation plans scale by volume & states | Free-forever nexus study (connect billing/store to audit exposure; no self-serve software trial) | $350M valuation (Series B; ~$5M est. ARR) |
| **[Zamp](https://zamp.com)** | Managed sales tax solution combining real-time tax calculation APIs, nexus monitoring, and concierge tax registration and filing for growing commerce brands. | ~$199/month (~$2,388/year) entry-level managed plan | Free API trial for developers (no permanent free tier for managed compliance) | ~$44M total funding (Series B; mid-millions est. ARR) |
| **[Sphere](https://getsphere.com)** | AI-native global tax engine automating cross-border VAT, GST, and sales tax registration, real-time calculation, and local filings for software and digital businesses. | $100/region/month (Starter plan, up to 50,000 transactions, <10 regions) | Sandbox/trial available via integrations (e.g., Stripe app); no permanent free tier | ~$25.3M total funding ($21M Series A; early-stage est. ARR) |
| **[TaxJar (a Stripe Company)](https://taxjar.com)** | Cloud sales tax automation platform tailored for e-commerce and SaaS businesses offering nexus tracking, real-time rate APIs, rooftop calculation, and AutoFile remittance. | $39/month (Starter plan; $99/month Professional; $50–$55 per AutoFile return) | 30-day free trial (no credit card required; scales by monthly order volume) | Acquired by Stripe (2021; undisclosed terms) |
| **[Quaderno](https://quaderno.io)** | Automated tax compliance platform for digital products and SaaS offering instant VAT/GST/sales tax calculation, compliant tax receipts, and threshold alerts. | $29/month (Hobby: 25 txns, 250 API calls/mo); $49/month (Startup: 250 txns/mo) | 7-day free trial (no credit card required; full plan limits apply) | Acquired by Visma (2023; ~$3.6M est. ARR) |

## 🛠️ Open-Source GitHub Projects

- **[n8n (`n8n-io/n8n`)](https://github.com/n8n-io/n8n)** [![GitHub_Stars](https://img.shields.io/github/stars/n8n-io/n8n?style=social&color=white)](https://github.com/n8n-io/n8n/stargazers)  
  Fair-code/open-source workflow automation platform used to monitor revenue thresholds across states/countries, validate VIES/GSTIN numbers on signup, and sync tax ledgers.

- **[Odoo Accounting & Fiscal Localizations (`odoo/odoo`)](https://github.com/odoo/odoo)** [![GitHub_Stars](https://img.shields.io/github/stars/odoo/odoo?style=social&color=white)](https://github.com/odoo/odoo/stargazers)  
  Modular open-source ERP providing 80+ country-specific fiscal localizations, automated tax mapping via Fiscal Positions, VIES VAT validation, and e-invoicing formats.

- **[ERPNext Tax & Localization Engine (`frappe/erpnext`)](https://github.com/frappe/erpnext)** [![GitHub_Stars](https://img.shields.io/github/stars/frappe/erpnext?style=social&color=white)](https://github.com/frappe/erpnext/stargazers)  
  Comprehensive open-source ERP featuring configurable tax templates, tax withholding rules, multi-tier compound taxes, and localized VAT/GST/Sales Tax compliance reports.

- **[Medusa (`medusajs/medusa`)](https://github.com/medusajs/medusa)** [![GitHub_Stars](https://img.shields.io/github/stars/medusajs/medusa?style=social&color=white)](https://github.com/medusajs/medusa/stargazers)  
  Modular open-source commerce engine featuring region-based VAT/sales tax configurations, tax-inclusive pricing support, and extensible `ITaxProvider` interfaces.

- **[Saleor (`saleor/saleor`)](https://github.com/saleor/saleor)** [![GitHub_Stars](https://img.shields.io/github/stars/saleor/saleor?style=social&color=white)](https://github.com/saleor/saleor/stargazers)  
  Composable open-source headless e-commerce platform offering built-in flat/country tax classes alongside pluggable Tax App webhooks for Avalara, TaxJar, and custom engines.

- **[Spree Commerce (`spree/spree`)](https://github.com/spree/spree)** [![GitHub_Stars](https://img.shields.io/github/stars/spree/spree?style=social&color=white)](https://github.com/spree/spree/stargazers)  
  Open-source Ruby on Rails e-commerce platform with zone-based tax categories, VAT/sales tax calculators, and extensions for Avalara AvaTax and TaxJar.

- **[Grist (`gristlabs/grist-core`)](https://github.com/gristlabs/grist-core)** [![GitHub_Stars](https://img.shields.io/github/stars/gristlabs/grist-core?style=social&color=white)](https://github.com/gristlabs/grist-core/stargazers)  
  Modern relational spreadsheet with Python formulas—ideal for building economic nexus threshold trackers across 50 US states and global jurisdictions.

- **[Lago (`getlago/lago`)](https://github.com/getlago/lago)** [![GitHub_Stars](https://img.shields.io/github/stars/getlago/lago?style=social&color=white)](https://github.com/getlago/lago/stargazers)  
  Open-source metering and usage-based billing platform supporting customer-level tax rates, multi-rate line-item taxation, and compliant PDF tax invoice generation.

- **[Invoice Ninja (`invoiceninja/invoiceninja`)](https://github.com/invoiceninja/invoiceninja)** [![GitHub_Stars](https://img.shields.io/github/stars/invoiceninja/invoiceninja?style=social&color=white)](https://github.com/invoiceninja/invoiceninja/stargazers)  
  Popular open-source invoicing platform supporting multi-tier invoice/item tax rates, tax-inclusive calculations, client VAT/TIN fields, and tax summary exports.

- **[WooCommerce (`woocommerce/woocommerce`)](https://github.com/woocommerce/woocommerce)** [![GitHub_Stars](https://img.shields.io/github/stars/woocommerce/woocommerce?style=social&color=white)](https://github.com/woocommerce/woocommerce/stargazers)  
  Leading open-source WordPress e-commerce platform featuring configurable jurisdiction tax tables, digital-goods VAT location rules, and automated tax calculation plugins.

- **[Akaunting (`akaunting/akaunting`)](https://github.com/akaunting/akaunting)** [![GitHub_Stars](https://img.shields.io/github/stars/akaunting/akaunting?style=social&color=white)](https://github.com/akaunting/akaunting/stargazers)  
  Free, open-source online accounting software built on Laravel featuring configurable tax rates, compound taxes, tax summary reports, and localized tax apps.

- **[PrestaShop (`PrestaShop/PrestaShop`)](https://github.com/PrestaShop/PrestaShop)** [![GitHub_Stars](https://img.shields.io/github/stars/PrestaShop/PrestaShop?style=social&color=white)](https://github.com/PrestaShop/PrestaShop/stargazers)  
  Open-source e-commerce platform supporting EU VAT rules, country/state tax rules, eco-tax handling, and localized fiscal compliance modules.

- **[Crater (`crater-invoice/crater`)](https://github.com/crater-invoice/crater)** [![GitHub_Stars](https://img.shields.io/github/stars/crater-invoice/crater?style=social&color=white)](https://github.com/crater-invoice/crater/stargazers)  
  Open-source invoicing app for individuals and small businesses with compound tax support, per-item tax rates, and tax summary reporting.

- **[Dolibarr ERP & CRM (`Dolibarr/dolibarr`)](https://github.com/Dolibarr/dolibarr)** [![GitHub_Stars](https://img.shields.io/github/stars/Dolibarr/dolibarr?style=social&color=white)](https://github.com/Dolibarr/dolibarr/stargazers)  
  All-in-one open-source ERP and CRM for SMBs supporting European VAT journals, reverse-charge rules, multi-rate sales taxes, and exportable tax audit files (FEC).

- **[Beancount (`beancount/beancount`)](https://github.com/beancount/beancount)** [![GitHub_Stars](https://img.shields.io/github/stars/beancount/beancount?style=social&color=white)](https://github.com/beancount/beancount/stargazers)  
  Programmatic plain-text double-entry ledger ideal for tracking collected VAT/GST liabilities and input tax credits separately from revenue.

- **[Kill Bill (`killbill/killbill`)](https://github.com/killbill/killbill)** [![GitHub_Stars](https://img.shields.io/github/stars/killbill/killbill?style=social&color=white)](https://github.com/killbill/killbill/stargazers)  
  Established open-source subscription billing and payments platform featuring plugin hooks for real-time external tax calculation and itemized tax invoice rendering.

- **[Solidus (`solidusio/solidus`)](https://github.com/solidusio/solidus)** [![GitHub_Stars](https://img.shields.io/github/stars/solidusio/solidus?style=social&color=white)](https://github.com/solidusio/solidus/stargazers)  
  Open-source Ruby on Rails e-commerce framework offering flexible tax zone/category modeling and integrations for Avalara and TaxJar.

- **[hledger (`simonmichael/hledger`)](https://github.com/simonmichael/hledger)** [![GitHub_Stars](https://img.shields.io/github/stars/simonmichael/hledger?style=social&color=white)](https://github.com/simonmichael/hledger/stargazers)  
  Fast, cross-platform plain-text accounting tool for auditing multi-currency VAT/GST ledgers and generating tax-ready financial statements.

- **[Bigcapital (`bigcapitalhq/bigcapital`)](https://github.com/bigcapitalhq/bigcapital)** [![GitHub_Stars](https://img.shields.io/github/stars/bigcapitalhq/bigcapital?style=social&color=white)](https://github.com/bigcapitalhq/bigcapital/stargazers)  
  Modern open-source double-entry accounting platform providing structured tax rate management, line-item tax calculations, and real-time tax liability ledgers.

- **[LedgerSMB (`ledgersmb/LedgerSMB`)](https://github.com/ledgersmb/LedgerSMB)** [![GitHub_Stars](https://img.shields.io/github/stars/ledgersmb/LedgerSMB?style=social&color=white)](https://github.com/ledgersmb/LedgerSMB/stargazers)  
  PostgreSQL-backed open-source ERP and double-entry accounting system featuring date-effective tax rate histories, multi-jurisdiction tax accounts, and auditable tax reports.

- **[Mustangproject (`ZUGFeRD/mustangproject`)](https://github.com/ZUGFeRD/mustangproject)** [![GitHub_Stars](https://img.shields.io/github/stars/ZUGFeRD/mustangproject?style=social&color=white)](https://github.com/ZUGFeRD/mustangproject/stargazers)  
  Open-source Java library and CLI for reading, writing, and validating ZUGFeRD and Factur-X hybrid PDF/XML e-invoices required for European VAT compliance.

- **[Node Sales Tax (`valeriansaliou/node-sales-tax`)](https://github.com/valeriansaliou/node-sales-tax)** [![GitHub_Stars](https://img.shields.io/github/stars/valeriansaliou/node-sales-tax?style=social&color=white)](https://github.com/valeriansaliou/node-sales-tax/stargazers)  
  Open-source Node.js library and community-curated tax rate datasets calculating global VAT, GST, and US/Canadian state sales taxes with reverse-charge logic.

- **[Invopop / GOBL (`invopop/gobl`)](https://github.com/invopop/gobl)** [![GitHub_Stars](https://img.shields.io/github/stars/invopop/gobl?style=social&color=white)](https://github.com/invopop/gobl/stargazers)  
  Open-source Global Open Business Language (Go library & JSON schema) designed to calculate taxes and convert business invoices into country-specific e-invoicing formats (Peppol, Verifactu, FatturaPA).

- **[India Compliance (`resilient-tech/india-compliance`)](https://github.com/resilient-tech/india-compliance)** [![GitHub_Stars](https://img.shields.io/github/stars/resilient-tech/india-compliance?style=social&color=white)](https://github.com/resilient-tech/india-compliance/stargazers)  
  Flagship open-source indirect tax compliance suite for Frappe/ERPNext automating Indian GST e-Invoicing (IRN), e-Waybills, GSTR-1/2B/3B reconciliation, and HSN/SAC rules.

- **[OpenFisca (`openfisca/openfisca-core`)](https://github.com/openfisca/openfisca-core)** [![GitHub_Stars](https://img.shields.io/github/stars/openfisca/openfisca-core?style=social&color=white)](https://github.com/openfisca/openfisca-core/stargazers)  
  Open-source legislation-as-code engine enabling teams to codify statutory tax brackets, exemptions, and regional tax rules.

- **[Tryton (`tryton/tryton`)](https://github.com/tryton/tryton)** [![GitHub_Stars](https://img.shields.io/github/stars/tryton/tryton?style=social&color=white)](https://github.com/tryton/tryton/stargazers)  
  Modular open-source business platform offering rule-based tax determination, European EC Sales Lists, Intrastat reporting, and localized chart-of-accounts modules.

- **[ph-ubl & Peppol / EN 16931 Toolkits (`phax/ph-ubl`)](https://github.com/phax/ph-ubl)** [![GitHub_Stars](https://img.shields.io/github/stars/phax/ph-ubl?style=social&color=white)](https://github.com/phax/ph-ubl/stargazers)  
  Comprehensive open-source Java libraries for generating, parsing, and validating OASIS UBL, CII, and European Peppol BIS e-invoices for mandatory B2B/B2G VAT compliance.

- **[pyvat (`iconfinder/pyvat`)](https://github.com/iconfinder/pyvat)** [![GitHub_Stars](https://img.shields.io/github/stars/iconfinder/pyvat?style=social&color=white)](https://github.com/iconfinder/pyvat/stargazers)  
  Open-source Python utility for validating European Union and UK VAT identification numbers against syntax rules and official VIES registries.

## 📈 Star History
<!--[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Sales-Tax-Vat-Compliance&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Sales-Tax-Vat-Compliance&type=date&legend=top-left)-->
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Sales-Tax-Vat-Compliance&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Sales-Tax-Vat-Compliance&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome-Sales-Tax-Vat-Compliance**! 🙏 If you found this curated list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with your engineering, finance, and tax teams

☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**
