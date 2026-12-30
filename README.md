![Awesome Electronic Invoicing Banner](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Electronic-Invoicing-Einvoicing/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Electronic-Invoicing-Einvoicing?style=flat-square" alt="GitHub_Stars"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Electronic-Invoicing-Einvoicing/commits/main"><img src="https://img.shields.io/github/last-commit/ishandutta2007/Awesome-Electronic-Invoicing-Einvoicing?style=flat-square" alt="Last commit"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🧾 Awesome Electronic Invoicing (eInvoicing)

> **Curated directory of SaaS e-invoicing platforms, PEPPOL Access Points, and open-source GitHub projects** for **PEPPOL BIS 3.0**, **OASIS UBL 2.1**, **EN 16931**, **Factur-X / ZUGFeRD**, **Continuous Transaction Controls (CTC)**, **India GST IRP**, **Saudi ZATCA**, **EU ViDA**, and **automated AP/AR e-invoicing**.  
> **Last updated: December 2026**

This repository tracks leading **SaaS/commercial e-invoicing platforms** and **open-source e-invoicing projects** that automate structured machine-readable invoice exchange (XML, UBL 2.1, UN/CEFACT CII, Factur-X/ZUGFeRD hybrid PDF/A-3, EDI), real-time government tax clearance (India GST IRP, Saudi ZATCA Phase 2, Italy SDI, Mexico CFDI, Poland KSeF, EU ViDA), digital signatures (XAdES/PAdES/CAdES), and straight-through Accounts Payable (AP) / Accounts Receivable (AR) processing.

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [💼 SaaS/Hosted Platforms](#-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

---

## 📊 Sector Overview & Market Dynamics

The global electronic invoicing (e-invoicing) market is estimated at **$8.35 billion–$11.5 billion in 2025** and projected to reach **$9.65 billion–$21+ billion in 2026** (14%–28%+ CAGR), propelled by mandatory B2B/B2G Continuous Transaction Controls (CTC) across Europe, Latin America, the Middle East, and APAC. The sector is **highly fragmented** at the vendor and regional level—with hundreds of local tax-clearance specialists, ERP plugins, and PEPPOL Access Points—while showing **moderate concentration** at the enterprise tier where global compliance networks (such as Thomson Reuters/Pagero, Avalara, Coupa, Basware, and Sovos) capture a significant share of multinational spend.

---

## 💼 SaaS/Hosted Platforms

| Product | Description | Starting Pricing | Free Tier / Trial Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Xero eInvoicing](https://xero.com)** | Cloud accounting platform with built-in PEPPOL e-invoicing enabling businesses across Australia, New Zealand, Singapore, and Europe to send and receive structured invoices directly between accounting systems. | Starts at **$20/month** (Early/Starter plan; up to $32/mo by region, capped at 20 invoices & 5–10 bills/mo) | **30-day free trial** (full feature access, no credit card required; read-only after 30 days) | **$9B–$13.5B+ Market Cap** (~NZ$2.8B / ~$1.6B–$1.9B USD FY26 revenue) |
| **[Avalara E-Invoicing and Live Reporting](https://avalara.com)** | Global tax compliance and real-time e-invoicing API unifying PEPPOL, EU ViDA, Latin American clearance models, and automated indirect tax calculations. | Starts at **$79/month per state** (AvaTax base); mid-market e-invoicing ~$7,400+/year | **90-day developer free trial** (capped at 1,000 total transactions, ~5 orders & 5 invoices/min); free U.S. domestic e-invoicing via DBNAlliance | **$8.4B Valuation** (Vista Equity Partners acquisition; ~$780M–$800M+ ARR) |
| **[Tipalti](https://tipalti.com)** | Global payables automation platform combining supplier tax form validation, OCR/e-invoice capture, approval workflows, and cross-border mass payouts. | Starts at **$99/month** (core AP platform; Mass Payments from $249/month) | **0-day free trial** (no self-serve trial; custom sales-guided pilot/demo only) | **$8.3B Valuation** (Series F; >$200M ARR) |
| **[Coupa](https://coupa.com)** | Business Spend Management (BSM) platform offering compliant global e-invoicing, supplier portals, automated PO-to-invoice matching, and tax authority clearance across dozens of jurisdictions. | Starts at **~$15,000/year** (mid-market BSM implementations; enterprise $100,000+/year) | **0-day free trial** for buyers; **free-forever** Coupa Supplier Network portal for suppliers (capped free AI invoice uploads) | **$8.0B Valuation** (Thoma Bravo acquisition; ~$800M+ ARR) |
| **[Tradeshift](https://tradeshift.com)** | Cloud-based supply chain payments and B2B e-invoicing marketplace enabling digital invoice exchange, dynamic discounting, and government tax clearance workflows. | Starts at **$0.80/transaction** for suppliers (31–300 invoices/quarter); buyer plans quote-based | **Free-forever** for suppliers up to **30 invoices/quarter**; **0-day free trial** for enterprise buyers (custom PoC/demo only) | **$2.5B Valuation** (Series F peak; ~$1.24B total funding) |
| **[Billtrust](https://billtrust.com)** | B2B Accounts Receivable automation platform streamlining multi-channel electronic invoice presentment, customer billing portals, and automated cash application. | Starts at **~$15,000–$25,000+/year** (enterprise AR & payments, varies by invoice/payment volume) | **0-day free trial** (no self-serve trial; custom consultation & demo only) | **$1.7B Valuation** (EQT acquisition; ~$180M–$200M annual revenue) |
| **[Pagero (by Thomson Reuters)](https://pagero.com)** | Global smart business network and PEPPOL Access Point automating cross-border e-invoicing, Continuous Transaction Controls (CTC) tax clearance, and ERP format translation across 140+ countries. | Starts at **$0/month** (Pagero Free tier); paid enterprise plans custom-quoted by ERP & volume | **Free-forever Pagero Free tier** (basic account, Smart Business Network connection, light document exchange) | **~$800M Valuation** (Thomson Reuters acquisition; ~$71M ARR pre-acquisition) |
| **[Tungsten Network (by Kofax / Tungsten Automation)](https://tungstenautomation.com)** | Global B2B e-invoicing network providing compliant electronic invoice delivery, tax archiving, and AP automation for multinational enterprises. | Starts at **~$4,200/year** (SMB TotalAgility) or **$800/year + $0.45/invoice** (suppliers); buyer network $145,000+/year | **10-day free trial** (for Tungsten Transact/TotalAgility IDP); **0-day trial** for enterprise network (custom PoC) | **~$500M Annual Revenue** (Tungsten Automation combined; Tungsten Network ~£36M pre-acquisition) |
| **[Sovos](https://sovos.com)** | Enterprise tax compliance software suite offering Continuous Transaction Controls (CTC), real-time e-invoice clearance, VAT reporting, and global e-archiving. | Starts at **~$15,000/year** (core tax compliance; enterprise $15,000–$250,000+/year) | **0-day free trial** (no self-serve trial; custom sales demo & PoC evaluation only) | **~$350M–$500M+ Annual Revenue** (private equity-backed by Hg & TA Associates) |
| **[Basware](https://basware.com)** | Enterprise Accounts Payable automation and e-invoicing network connecting buyers and suppliers globally with automated invoice capture, 3-way matching, and global tax compliance. | Starts at **~£28,000/year** (~$35,000/year for ~6,000 invoices on UK G-Cloud; ~$100,000/year typical enterprise) | **0-day free trial** (no self-serve trial; custom live demo & ROI assessment only) | **~$180M–$250M Annual Revenue** (taken private by Accel-KKR) |

---

## 🛠️ Open-Source GitHub Projects

Sorted by GitHub Stars_Count (descending):

- **[Odoo Community Edition (`odoo/odoo`)](https://github.com/odoo/odoo)** <a href="https://github.com/odoo/odoo/stargazers"><img src="https://img.shields.io/github/stars/odoo/odoo?style=social&color=white" alt="GitHub_Stars"/></a>  
  Modular open-source ERP and business suite offering built-in UBL 2.1, Factur-X, XRechnung, PEPPOL integration, and regional fiscal localization modules.

- **[Paperless-ngx (`paperless-ngx/paperless-ngx`)](https://github.com/paperless-ngx/paperless-ngx)** <a href="https://github.com/paperless-ngx/paperless-ngx/stargazers"><img src="https://img.shields.io/github/stars/paperless-ngx/paperless-ngx?style=social&color=white" alt="GitHub_Stars"/></a>  
  Self-hosted open-source document management system widely used to archive incoming PDF/XML e-invoices with OCR, tagging, and audit retention.

- **[ERPNext (`frappe/erpnext`)](https://github.com/frappe/erpnext)** <a href="https://github.com/frappe/erpnext/stargazers"><img src="https://img.shields.io/github/stars/frappe/erpnext?style=social&color=white" alt="GitHub_Stars"/></a>  
  Full-featured open-source ERP featuring native electronic invoicing, IRN/QR code generation for India GST e-Invoicing, Saudi ZATCA Phase 2 clearance, and UBL/PEPPOL exports.

- **[Gotenberg (`gotenberg/gotenberg`)](https://github.com/gotenberg/gotenberg)** <a href="https://github.com/gotenberg/gotenberg/stargazers"><img src="https://img.shields.io/github/stars/gotenberg/gotenberg?style=social&color=white" alt="GitHub_Stars"/></a>  
  Docker-powered stateless open-source API microservice converting HTML templates into PDF/A-compliant documents ready for XML attachment and Factur-X/ZUGFeRD packaging.

- **[Invoice Ninja (`invoiceninja/invoiceninja`)](https://github.com/invoiceninja/invoiceninja)** <a href="https://github.com/invoiceninja/invoiceninja/stargazers"><img src="https://img.shields.io/github/stars/invoiceninja/invoiceninja?style=social&color=white" alt="GitHub_Stars"/></a>  
  Flagship open-source invoicing and client portal platform supporting structured UBL/XML e-invoice generation alongside branded PDF delivery and 40+ payment gateways.

- **[Akaunting (`akaunting/akaunting`)](https://github.com/akaunting/akaunting)** <a href="https://github.com/akaunting/akaunting/stargazers"><img src="https://img.shields.io/github/stars/akaunting/akaunting?style=social&color=white" alt="GitHub_Stars"/></a>  
  Free, open-source online accounting software for small businesses featuring double-entry accounting, multi-currency invoicing, and extensible tax/e-invoicing apps.

- **[WeasyPrint (`Kozea/WeasyPrint`)](https://github.com/Kozea/WeasyPrint)** <a href="https://github.com/Kozea/WeasyPrint/stargazers"><img src="https://img.shields.io/github/stars/Kozea/WeasyPrint?style=social&color=white" alt="GitHub_Stars"/></a>  
  Open-source HTML/CSS-to-PDF rendering engine widely used with `factur-x` and `pypdf` to generate programmable PDF/A-3b human-readable invoice layers.

- **[Dolibarr ERP & CRM (`Dolibarr/dolibarr`)](https://github.com/Dolibarr/dolibarr)** <a href="https://github.com/Dolibarr/dolibarr/stargazers"><img src="https://img.shields.io/github/stars/Dolibarr/dolibarr?style=social&color=white" alt="GitHub_Stars"/></a>  
  Lightweight open-source ERP and invoicing system supporting Factur-X hybrid PDF/XML e-invoices, UBL exports, and automated customer billing workflows.

- **[Apache Camel (`apache/camel`)](https://github.com/apache/camel)** <a href="https://github.com/apache/camel/stargazers"><img src="https://img.shields.io/github/stars/apache/camel?style=social&color=white" alt="GitHub_Stars"/></a>  
  Enterprise open-source integration framework with AS4, SFTP, XML, and XSLT components used to bridge legacy ERP flat files (IDoc, EDIFACT, CSV) into standardized UBL/CII e-invoice formats.

- **[Kill Bill (`killbill/killbill`)](https://github.com/killbill/killbill)** <a href="https://github.com/killbill/killbill/stargazers"><img src="https://img.shields.io/github/stars/killbill/killbill?style=social&color=white" alt="GitHub_Stars"/></a>  
  Open-source subscription billing and payments platform with extensible invoicing, tax integration plugins, and multi-currency ledger support.

- **[eIDAS DSS (`esig/dss`)](https://github.com/esig/dss)** <a href="https://github.com/esig/dss/stargazers"><img src="https://img.shields.io/github/stars/esig/dss?style=social&color=white" alt="GitHub_Stars"/></a>  
  Official European Commission open-source Java library for creating and validating XAdES, PAdES, and CAdES cryptographic electronic signatures required by government e-invoicing clearance portals.

- **[Mustangproject (`ZUGFeRD/mustangproject`)](https://github.com/ZUGFeRD/mustangproject)** <a href="https://github.com/ZUGFeRD/mustangproject/stargazers"><img src="https://img.shields.io/github/stars/ZUGFeRD/mustangproject?style=social&color=white" alt="GitHub_Stars"/></a>  
  Comprehensive open-source Java library, CLI, and REST microservice for reading, writing, and validating hybrid PDF/A-3 + XML electronic invoices compliant with EN 16931, ZUGFeRD, and Factur-X.

- **[veraPDF (`veraPDF/veraPDF-library`)](https://github.com/veraPDF/veraPDF-library)** <a href="https://github.com/veraPDF/veraPDF-library/stargazers"><img src="https://img.shields.io/github/stars/veraPDF/veraPDF-library?style=social&color=white" alt="GitHub_Stars"/></a>  
  Industry-standard open-source PDF/A validator backed by the PDF Association—essential for verifying that hybrid Factur-X and ZUGFeRD invoices strictly meet ISO 19005 PDF/A-3 archival standards.

- **[GOBL (`invopop/gobl`)](https://github.com/invopop/gobl)** <a href="https://github.com/invopop/gobl/stargazers"><img src="https://img.shields.io/github/stars/invopop/gobl?style=social&color=white" alt="GitHub_Stars"/></a>  
  Modern open-source Go library and JSON schema format (Go Business Language) designed to normalize tax calculations and convert cleanly into UBL, CII, Factur-X, CFDI, and ZATCA formats.

- **[Factur-X Python (`akretion/factur-x`)](https://github.com/akretion/factur-x)** <a href="https://github.com/akretion/factur-x/stargazers"><img src="https://img.shields.io/github/stars/akretion/factur-x?style=social&color=white" alt="GitHub_Stars"/></a>  
  Clean open-source Python library and CLI for generating and extracting Factur-X and ZUGFeRD hybrid PDF/A-3 + XML electronic invoices in ERP and billing pipelines.

- **[phase4 (`phax/phase4`)](https://github.com/phax/phase4)** <a href="https://github.com/phax/phase4/stargazers"><img src="https://img.shields.io/github/stars/phax/phase4?style=social&color=white" alt="GitHub_Stars"/></a>  
  Flagship open-source Java library and standalone server implementing the AS4 messaging profile and PEPPOL eDelivery network specifications for certified PEPPOL Access Points.

- **[OpenPEPPOL SMP (`phax/peppol-smp-server`)](https://github.com/phax/peppol-smp-server)** <a href="https://github.com/phax/peppol-smp-server/stargazers"><img src="https://img.shields.io/github/stars/phax/peppol-smp-server?style=social&color=white" alt="GitHub_Stars"/></a>  
  Open-source PEPPOL Service Metadata Publisher (SMP) server enabling service providers to publish participant capabilities and routing endpoints on the PEPPOL network.

- **[KoSIT Validator (`itplr-kosit/validator`)](https://github.com/itplr-kosit/validator)** <a href="https://github.com/itplr-kosit/validator/stargazers"><img src="https://img.shields.io/github/stars/itplr-kosit/validator?style=social&color=white" alt="GitHub_Stars"/></a>  
  Official open-source XML schema and Schematron validation engine developed by Germany's Coordination Office for IT Standards (KoSIT) for validating XRechnung and European EN 16931 e-invoices.

- **[Oxalis (`OxalisCommunity/oxalis`)](https://github.com/OxalisCommunity/oxalis)** <a href="https://github.com/OxalisCommunity/oxalis/stargazers"><img src="https://img.shields.io/github/stars/OxalisCommunity/oxalis?style=social&color=white" alt="GitHub_Stars"/></a>  
  Industry-standard, community-maintained open-source PEPPOL Access Point and SMP client for exchanging standardized UBL e-invoices across Europe and APAC.

- **[UblSharp (`UblSharp/UblSharp`)](https://github.com/UblSharp/UblSharp)** <a href="https://github.com/UblSharp/UblSharp/stargazers"><img src="https://img.shields.io/github/stars/UblSharp/UblSharp?style=social&color=white" alt="GitHub_Stars"/></a>  
  Open-source .NET C# object model and XML serializer/deserializer for strongly typed creation and parsing of OASIS Universal Business Language (UBL 2.0 / 2.1) e-invoices.

- **[phive (`phax/phive`)](https://github.com/phax/phive)** <a href="https://github.com/phax/phive/stargazers"><img src="https://img.shields.io/github/stars/phax/phive?style=social&color=white" alt="GitHub_Stars"/></a>  
  Leading open-source Java validation engine and rule repository for verifying OASIS UBL, UN/CEFACT CII, PEPPOL BIS Billing 3.0, XRechnung, and EN 16931 electronic invoices.

- **[pint-om-check (`sarvin-tech/pint-om-check`)](https://github.com/sarvin-tech/pint-om-check)** <a href="https://github.com/sarvin-tech/pint-om-check/stargazers"><img src="https://img.shields.io/github/stars/sarvin-tech/pint-om-check?style=social&color=white" alt="GitHub_Stars"/></a>  
  Open-source Node.js/TypeScript validator that checks Oman Peppol PINT OM (Fawtara) e-invoices against the official OpenPeppol Schematron rules, with no Java required.

---

## 🤝 How to Contribute

Contributions are welcome! Open a Pull Request to add or update SaaS platforms, open-source e-invoicing libraries, or regional compliance tools. Please keep descriptions factual and link to official websites or repositories.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Electronic-Invoicing-Einvoicing&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Electronic-Invoicing-Einvoicing&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Electronic Invoicing**! If you found this curated list helpful:

- ⭐ **Star** this repository to bookmark it and help others discover it.
- 🍴 **Fork** it to customize or contribute new e-invoicing tools.
- 📢 **Share** it with fintech engineers, ERP developers, and tax compliance teams.
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)** to support ongoing maintenance and updates.
