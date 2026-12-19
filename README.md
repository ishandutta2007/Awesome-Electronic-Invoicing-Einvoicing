# Awesome-Electronic-Invoicing-Einvoicing

## Top Electronic Invoicing (eInvoicing) Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on PEPPOL BIS 3.0, OASIS UBL, EN 16931, Factur-X / ZUGFeRD, Continuous Transaction Controls (CTC), India GST IRP / ZATCA Compliance & Automated AP/AR E-Invoicing*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Electronic Invoicing (eInvoicing)**. These platforms, PEPPOL Access Points, and validation libraries automate structured machine-readable invoice exchange (XML, UBL 2.1, CII, Factur-X/ZUGFeRD hybrid PDF/A-3, EDI), government tax portal clearance (India GST IRP, Saudi ZATCA, Italy SDI, Mexico CFDI, EU ViDA), digital signatures, and straight-through Accounts Payable / Accounts Receivable processing.



**Examples** include Xero eInvoicing, Pagero (Thomson Reuters), Basware, Tradeshift, Coupa, Tungsten Network (Kofax), Avalara E-Invoicing, Sovos, Billtrust, and Tipalti (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, PEPPOL Access Point & AS4 messaging engines (phase4, Oxalis), European EN 16931 / ZUGFeRD / Factur-X / UBL generators and validators (Mustangproject, peppol-commons, KoSIT Validator, Factur-X Python), and full-stack open-source ERPs with regional e-invoicing — ideal for fintech engineers, ERP developers, tax compliance architects, and CFOs.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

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



## Open-Source GitHub Projects



- **[phase4 (PEPPOL & AS4 Messaging Engine)](https://github.com)**  

  Flagship open-source Java library and standalone server implementing the AS4 messaging profile and PEPPOL eDelivery network specifications for certified PEPPOL Access Points.



- **[Oxalis (OpenPEPPOL Access Point)](https://github.com)**  

  Industry-standard, community-maintained open-source PEPPOL Access Point and SMP (Service Metadata Publisher) client for exchanging standardized UBL e-invoices across Europe and APAC.



- **[Mustangproject (ZUGFeRD & Factur-X Engine)](https://github.com)**  

  Comprehensive open-source Java library, CLI, and REST microservice for reading, writing, and validating hybrid PDF/A-3 + XML electronic invoices compliant with EN 16931, ZUGFeRD, and Factur-X.



- **[peppol-commons & phive (`phax/phive`)](https://github.com)**  

  Leading open-source Java validation engine and rule repository for verifying OASIS UBL, UN/CEFACT CII, PEPPOL BIS Billing 3.0, XRechnung, and EN 16931 electronic invoices.



- **[KoSIT Validator (XRechnung & EN 16931)](https://github.com)**  

  Official open-source XML schema and Schematron validation engine developed by Germany's Coordination Office for IT Standards (KoSIT) for validating XRechnung and European e-invoices.



- **[Factur-X Python (`akretion/factur-x`)](https://github.com)**  

  Clean open-source Python library and CLI for generating and extracting Factur-X and ZUGFeRD hybrid PDF/A-3 + XML electronic invoices in ERP and billing pipelines.



- **[Ecosio / OpenPEPPOL SMP (`phax/peppol-smp-server`)](https://github.com)**  

  Open-source PEPPOL Service Metadata Publisher (SMP) server enabling service providers to publish participant capabilities and routing endpoints on the PEPPOL network.



- **[ERPNext (Frappe Regional E-Invoicing & India Compliance)](https://github.com)**  

  Full-featured open-source ERP featuring native electronic invoicing, IRN/QR code generation for India GST e-Invoicing, Saudi ZATCA Phase 2 clearance, and UBL/PEPPOL exports.



- **[Odoo Community Edition (EDI & Electronic Invoicing)](https://github.com)**  

  Modular open-source business suite offering built-in UBL 2.1, Factur-X, XRechnung, PEPPOL integration, and regional fiscal localization modules.



- **[Invoice Ninja](https://github.com)**  

  Flagship open-source invoicing and client portal platform supporting structured UBL/XML e-invoice generation alongside branded PDF delivery and 40+ payment gateways.



- **[Dolibarr ERP & CRM](https://github.com)**  

  Lightweight open-source ERP and invoicing system supporting Factur-X hybrid PDF/XML e-invoices, UBL exports, and automated customer billing workflows.



- **[UblSharp & UBL-2.1 Libraries (`UblSharp/UblSharp`)](https://github.com)**  

  Open-source .NET C# object model and XML serializer/deserializer for strongly typed creation and parsing of OASIS Universal Business Language (UBL 2.0 / 2.1) e-invoices.



- **[Node-UBL / E-Invoice Tools (`invopop/gobl`)](https://github.com)**  

  Modern open-source Go library and JSON schema format (GOBL - Go Business Language) designed to normalize tax calculations and convert cleanly into UBL, CII, Factur-X, CFDI, and ZATCA formats.



- **[veraPDF](https://github.com)**  

  Industry-standard open-source PDF/A validator backed by the PDF Association—essential for verifying that hybrid Factur-X and ZUGFeRD invoices strictly meet ISO 19005 PDF/A-3 archival standards.



- **[eIDAS DSS (Digital Signature Services - European Commission)](https://github.com)**  

  Official open-source Java library for creating and validating XAdES and PAdES cryptographic electronic signatures required by government e-invoicing clearance portals (such as ZATCA and SDI).



- **[Gotenberg](https://github.com)**  

  Docker-powered stateless open-source API microservice converting HTML templates into PDF/A-compliant documents ready for XML attachment and Factur-X/ZUGFeRD packaging.



- **[WeasyPrint](https://github.com)**  

  Open-source HTML/CSS-to-PDF rendering engine widely used with `factur-x` and `pypdf` to generate programmable PDF/A-3b human-readable invoice layers.



- **[FatturaPA / SDI Open Tools (`italia/fatturapa-validation` & Python/PHP libraries)](https://github.com)**  

  Open-source libraries and XSD/Schematron validators for generating, signing (`CAdES`/`XAdES`), and parsing Italian FatturaPA XML e-invoices.



- **[ZATCA E-Invoicing SDK Open Wrappers (`zatca-xml` / `fatoora` tools)](https://github.com)**  

  Community open-source libraries in Python, Node.js, PHP, and Go automating Saudi ZATCA Phase 2 cryptographic stamping (CSID), TLV QR code encoding, and clearance API submission.



- **[India GST E-Invoice & IRP Open-Source SDKs (`gst-einvoice` / `irn-generator`)](https://github.com)**  

  Open-source libraries for constructing NIC/IRP-compliant JSON payloads, signing QR codes, and reconciling GSTR-1 / e-Way Bill records in Python, Node.js, and Java.



### Additional Strong Open-Source Options



- **[Paperless-ngx](https://github.com)** — Self-hosted open-source document management system widely used to archive incoming PDF/XML e-invoices with OCR, tagging, and audit retention.

- **[Apache Camel (with AS4, SFTP, XML & XSLT Components)](https://github.com)** — Enterprise open-source integration framework used to bridge legacy ERP flat files (IDoc, EDIFACT, CSV) into standardized UBL/CII e-invoice formats.
