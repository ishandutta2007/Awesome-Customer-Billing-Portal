# Awesome-Customer-Billing-Portal

## Top Customer Billing Portal Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Self-Service Subscription Management, Payment Method Updates, Invoice Downloads, Plan Upgrades/Downgrades & Usage Billing Portals*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Customer Billing Portals**. These tools give end customers a branded, self-service interface to view and download tax-compliant PDF invoices, update credit cards or ACH/SEPA mandates, switch subscription tiers or seat counts, inspect real-time metered usage, and manage cancellations or pause workflows without support tickets.



**Examples** include Stripe Customer Billing Portal, Chargebee Self-Serve Portal, Recurly Hosted Pages, Zuora Self-Service, Paddle Checkout & Retention, Maxio Billing Portal, Zoho Billing (Subscriptions) Portal, FreshBooks Client Portal, Lago Portal, and Billflow (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for open-source recurring & usage-based billing portals (`Lago`, `Kill Bill & Kaui`, `Invoice Ninja`, `Crater Invoice`, `SolidInvoice`, `Hyperswitch`), open-source ERP & client billing portals (`ERPNext`, `Odoo`, `Dolibarr`, `Akaunting`), self-hosted SaaS billing & entitlement boilerplates (`OpenSaaS`, `BoxyHQ / Saas-UI`, `Stigg / UniBill`), and payment-orchestration checkout widgets — ideal for SaaS founders, FinTech engineers, and billing architects building sovereign customer self-service experiences.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Product | Description | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Stripe Customer Billing Portal](https://stripe.com)** | No-code hosted customer portal enabling subscribers to upgrade/downgrade plans, update payment methods, apply promo codes, download invoices, and cancel or pause subscriptions. | 0.7% of billing volume (+ 2.9% + $0.30 standard card processing) | No forever-free tier; free sandbox/test mode with no live volume | ~$159B valuation (~$6.8B est. annual revenue) |
| **[Zoho Billing (formerly Zoho Subscriptions) Client Portal](https://zoho.com)** | Hosted self-service customer portal featuring GST/VAT-ready invoice downloads, hosted payment pages, subscription upgrades, and automated dunning retries. | ~$20–$30/mo (Standard/Basic paid tier, scales by customer count) | 14-day free trial on paid plans (Zoho Invoice is forever free; Zoho Books Free capped at 1,000 invoices/yr) | ~$12.5B est. valuation (~$1.5B annual revenue) |
| **[Chargebee Self-Serve Portal](https://chargebee.com)** | Embeddable and hosted subscription management portal supporting multi-currency plan changes, add-on management, tax ID updates, and automated retention offers. | $599/mo (Performance, billed annually) after free tier | Forever-free Starter tier up to $250,000 cumulative lifetime billing (0.75% overage fee thereafter) | $3.5B valuation (~$200M+ ARR) |
| **[Zuora Self-Service & Payment Pages](https://zuora.com)** | Enterprise subscriber self-service portal supporting complex B2B contract amendments, seat additions, usage breakdowns, and multi-entity payment gateways. | Custom quote-based (Launch tier supports up to ~25,000 active subscribers) | No forever-free tier; sales-requested developer sandbox / limited trial | $1.7B acquisition valuation (~$400M+ ARR) |
| **[Paddle Billing & Customer Portal](https://paddle.com)** | Merchant-of-Record (MoR) billing platform providing localized checkout overlays and self-service subscriber portals with global sales tax/VAT handling built in. | 5% + $0.50 per transaction (Essentials pay-as-you-go MoR) | No forever-free tier; free sandbox environment (live payouts require $100 minimum balance) | $1.4B valuation (~$105M est. annual revenue) |
| **[FreshBooks Client Portal](https://freshbooks.com)** | Client-facing billing and project portal enabling customers to review estimates, approve proposals, pay recurring invoices online, and download statements. | $23/mo (Lite plan, or ~$20.70/mo billed annually; +$11/mo per extra user) | 30-day free trial (no credit card required, full features); Lite capped at 5 billable clients | $1B+ valuation (Series E unicorn) |
| **[Maxio Billing Portal](https://maxio.com)** | B2B SaaS billing and customer portal offering self-service invoice payments, ACH/card updates, usage visibility, and NetSuite/QuickBooks synchronization. | $599/mo (Grow plan, up to $100k/mo billings) | Free Build/Sandbox plan (30-day evaluation / developer API testing, no live billing) | ~$169M total funding (private late-stage) |
| **[Recurly Hosted Payment & Account Management Pages](https://recurly.com)** | PCI-compliant hosted account management pages allowing customers to update billing info, view invoice histories, and manage multi-subscription accounts. | $249/mo (Starter plan, includes first $40k/mo billing volume; 0.9% overage) | 90-day free trial on Starter plan | Private (enterprise-backed, billions in TPV) |
| **[Lago Cloud (Hosted Customer Portal)](https://getlago.com)** | Managed cloud edition of open-source Lago featuring an embeddable customer billing portal for real-time metered usage tracking, wallet top-ups, and invoice history. | 0.7% of processed billings + $20/M events (Launch PAYG); Scale from $1,000/mo ($12k/yr) | Launch tier: first $100,000 processed billings & 5M events free; Self-hosted OSS core is forever free (AGPLv3) | Private startup (YC S21, undisclosed valuation/ARR) |
| **[Billflow (formerly Servicebot)](https://billflow.io)** | Embeddable no-code Stripe billing UI components (pricing tables, checkout, and customer portals) designed to drop self-service subscription management into SaaS apps. | Historically tiered by MRR volume (discontinued as standalone) | Historically 7–14 day free trial (now integrated into Stripe) | Acquired by Stripe in Dec 2021 (undisclosed terms; standalone ops ceased) |



## Open-Source GitHub Projects



- **[Lago](https://github.com)**  

  Modern open-source metering and usage-based billing platform featuring a built-in, embeddable Customer Portal for real-time usage graphs, prepaid credit wallets, and PDF invoice downloads.



- **[Kill Bill & Kaui](https://github.com)**  

  Enterprise-grade open-source subscription billing and payments platform paired with Kaui admin/portal UIs for managing plans, payment methods, invoices, and account credits.



- **[Invoice Ninja](https://github.com)**  

  Leading open-source invoicing and billing platform featuring a full white-label Client Portal where customers view quotes, pay recurring invoices, manage auto-bill cards, and download statements.



- **[Hyperswitch (by Juspay)](https://github.com)**  

  Fast, open-source payment switch written in Rust providing unified PCI-compliant payment sheets, saved payment method vaults, and multi-PSP checkout orchestration.



- **[Crater Invoice](https://github.com)**  

  Open-source invoicing web and mobile application built on Laravel and Vue with a dedicated Customer Portal for viewing invoices, estimates, and online payments.



- **[ERPNext (Frappe Customer Portal & Subscriptions)](https://github.com)**  

  Full-featured open-source ERP offering a built-in web Customer Portal for viewing quotes, sales orders, recurring subscription invoices, and payment receipts.



- **[Odoo (Customer Portal, Subscriptions & Invoicing)](https://github.com)**  

  Modular open-source business suite providing an out-of-the-box `/my` Customer Portal where subscribers manage recurring plans, update payment tokens, and pay invoices online.



- **[SolidInvoice](https://github.com)**  

  Self-hosted open-source invoicing and client management system featuring client-facing quote approval links, online invoice payment pages, and custom templates.



- **[Akaunting](https://github.com)**  

  Free, open-source online accounting software with a Client Portal extension allowing customers to log in, inspect billing history, and settle open invoices.



- **[Dolibarr ERP & CRM](https://github.com)**  

  Lightweight, modular open-source ERP featuring customer self-service invoice payment links, recurring contract billing, and SEPA direct-debit mandate management.



- **[BTCPay Server](https://github.com)**  

  Self-hosted, zero-fee open-source payment processor offering hosted checkout pages, recurring pull-payment subscriptions, and customer receipt portals.



- **[OpenSaaS (Wasp)](https://github.com)**  

  Popular open-source full-stack SaaS starter kit integrating end-to-end subscription tier management, webhook handling, and customer billing portal flows.



- **[BoxyHQ SaaS Starter Kit](https://github.com)**  

  Enterprise-ready open-source Next.js SaaS boilerplate combining SAML SSO, RBAC, and self-service team subscription billing portal workflows.



- **[Medusa](https://github.com)** & **[Saleor](https://github.com)**  

  Open-source headless commerce platforms supporting customer account portals, saved payment methods, recurring orders, and localized tax invoices.



- **[Formance Ledger](https://github.com)**  

  Open-source programmable financial ledger used behind customer billing portals to display real-time prepaid credit balances, usage drawdowns, and refund histories.



### Additional Strong Open-Source Options



- **[Invopop (GOBL)](https://github.com)** for generating legally compliant e-invoices (PEPPOL, Factur-X, ZATCA, CFDI) downloadable inside customer portals.

- **[Gotenberg](https://github.com)** and **[WeasyPrint](https://github.com)** for rendering branded HTML/CSS invoice and usage statement PDFs on demand.

- **[Keycloak](https://github.com)** and **[Authentik](https://github.com)** for securing customer portal logins with magic links, MFA, and B2B organization SSO.

- **[n8n](https://github.com)** for automating failed-payment dunning emails, card-expiration reminders, and Slack notifications when customers upgrade or cancel.

- Many community **Stripe / LemonSqueezy / Razorpay Next.js Billing Portal** starter templates for rapid SaaS integration.



**Frameworks for building custom systems**: Combine **Lago** or **Kill Bill** (subscription & metered billing engine), **Hyperswitch** (PCI-compliant payment vault & checkout UI), **WeasyPrint / Gotenberg** (on-demand PDF invoice generation), and **Next.js + Keycloak** (customer self-service portal) for a sovereign Customer Billing Portal stack.



## How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- Customer billing portals handle payment card tokens, bank mandates, and tax records; ensure strict PCI-DSS compliance (via hosted fields/vaulting), TLS encryption, and regional e-invoicing/tax compliance (EU VAT, US Sales Tax, Indian GST).

- Self-hosted open-source portals must enforce strong tenant isolation and signed, expiring session tokens so customers can never access another organization's invoices or billing details.



---
