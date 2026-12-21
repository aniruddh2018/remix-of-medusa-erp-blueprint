# MedikaRP ERP

**A pharmacy-first ERP foundation for teams that want control over their workflows, data, and roadmap.**

MedikaRP brings day-to-day pharmacy operations together with purchasing, sales, batch inventory, GST workflows, reporting, and assisted data migration. The same codebase can also be configured for pharmacy B2B, electronics distribution, and general trading.

It is an open-source product foundation—not a hosted service or a promise of out-of-the-box parity with every established ERP. Deploy it on infrastructure you control, configure the integrations you need, and validate your local operational and regulatory requirements before going live.

## Why teams are interested

- **Pharmacy workflows are central, not bolted on.** Products, batches, expiry dates, prescriptions, and scheduled-drug records have first-class support.
- **A path away from manual re-entry.** Import tooling for Tally/Marg data and staged review workflows can help teams plan a controlled migration.
- **One adaptable foundation across business types.** Switch between pharmacy, pharmacy B2B, electronics B2B, and general trading configurations.
- **Your roadmap stays yours.** The MIT-licensed source can be inspected, extended, self-hosted, or used as the basis for a tailored commercial deployment.
- **Automation where it can save repetitive work.** AI-assisted document extraction, product matching, data mapping, and natural-language query workflows are included in the codebase and can be enabled with the required provider configuration.

## Product capabilities

### Pharmacy and inventory operations

- Product catalog with pharmacy-specific attributes such as manufacturer, generic name, composition, strength, dosage form, and drug schedule.
- Batch-level stock, purchase cost and MRP tracking, stock thresholds, and expiry visibility.
- First-expiry-first-out (FEFO) batch allocation during sales, with safeguards to skip expired stock.
- Scheduled-drug register workflows for applicable pharmacy configurations.
- Product and transaction history to help staff review stock movement.
- Customer, supplier, doctor, and prescription workflows.

### Purchasing, sales, and customer operations

- Purchase orders with delivery-challan-to-invoice workflows and goods receiving into inventory.
- Sales orders and quick counter sales, with configurable GST-inclusive or GST-exclusive pricing.
- Payment recording, customer and supplier balances, credit notes, and debit notes.
- Quotations and configurable bill generation, including print, PDF, HTML, and CSV output.
- Draft saving for supported order workflows, helping reduce lost form and cart work.

### GST and finance workflows

- GST-aware products, invoices, tax calculations, and GST reporting/export workflows.
- Accounts and payment ledger views, outstanding balances, and financial-year management.
- GST e-invoice and e-way bill integration points, including credential configuration, status tracking, and cancellation workflows.
- E-invoice functionality requires valid NIC/GSP credentials and deployment configuration. Without credentials, the integration can run in clearly marked mock mode; mock output is not a valid tax invoice or government filing.

### Migration and data onboarding

- Tally/Marg-oriented XML parsing and mapping for supported master and inventory data.
- CSV and spreadsheet parsing/import workflows for common business records.
- Import sessions use a **stage → review → confirm** workflow rather than writing parsed data straight into production tables.
- Validation and error review, mapping assistance, dependency-aware import ordering, and rollback support are part of the migration design.
- AI-assisted schema detection and field-mapping suggestions can accelerate preparation; users should review the mappings and staged records before confirming.

Migration scope and data quality vary by source version and configuration. Run a trial import, reconcile totals, and retain a verified backup before moving a live business.

### AI-assisted workflows and analytics

- Invoice image/PDF scanning to extract supplier and line-item details for review.
- Prescription image extraction into structured medicine data for review.
- Product matching that can combine exact names, supplier aliases, product fingerprints, semantic similarity, and fuzzy text matching.
- Natural-language ERP queries, query analysis, custom calculations, and export workflows.
- Dashboard and report views for sales, purchases, inventory, doctors, and other operational data.

AI features use external providers and require their own API credentials, deployed edge functions, and appropriate network access. AI-generated extractions, mappings, and query results should be reviewed; they are not a substitute for accounting, pharmacy, or compliance review.

### Access, configuration, and deployment control

- Multi-company data model with role-based access and Supabase row-level security.
- Business-specific feature flags and terminology for four configurations:
  - **Pharmacy** — batches, expiry, prescriptions, and scheduled drugs.
  - **Pharmacy B2B** — pharmacy workflows with customer GST requirements.
  - **B2B Electronics** — electronics-oriented catalog and GST workflows without pharmacy batch features.
  - **General Trading** — configurable trading workflows with expiry support.
- Company settings for invoice details, GST pricing behavior, business type, and financial years.
- Installable Progressive Web App (PWA) experience.
- Environment-specific Supabase and provider configuration: maintainers and deployers can use their own projects and credentials.

## Why this can be a goldmine

The value is in the **combination of domain workflows and an editable foundation**, not in a guaranteed financial return:

1. **A meaningful head start.** Product, purchasing, sales, stock, GST, migration, and reporting workflows are already represented in one application.
2. **Specialized operational detail.** Pharmacy concerns such as batch expiry, FEFO allocation, scheduled medicines, and prescription-linked workflows are reflected in the product model.
3. **A practical modernization angle.** Staged imports and review tools provide a starting point for teams moving data from legacy systems instead of treating migration as a one-off spreadsheet exercise.
4. **Room to differentiate.** Teams can adapt terminology, business rules, integrations, and UI to their own customers rather than waiting for a vendor’s product roadmap.
5. **Open technology choices.** The React, TypeScript, and Supabase stack is widely understood, and the MIT license permits commercial use subject to its terms.

For a pharmacy operator, the opportunity may be better workflow fit and control. For a software company or implementation partner, it may be a reusable starting point for vertical ERP products, migration services, or integrations. Actual value depends on product quality, customer validation, support, security, and ongoing maintenance.

## How to compare it with Marg, Tally, and larger pharmacy platforms

Established products have their own mature capabilities, support models, integrations, and customer ecosystems. This repository should be evaluated on specific workflows—not marketed as feature-for-feature parity with any named vendor.

| Evaluation area | What this repository offers | What to validate in a comparison |
|---|---|---|
| Pharmacy operations | Batch/expiry inventory, FEFO sales allocation, prescription-related workflows, and scheduled-drug records | Fit against your exact dispensing, purchasing, returns, and compliance procedures |
| Migration | Tally/Marg-oriented parsing and staged import concepts | Your source version, custom fields, opening balances, historical transactions, reconciliation, and rollback plan |
| Accounting | GST, payment, ledger, and financial-year workflows | Whether your statutory accounting, audit, payroll, banking, and filing requirements are fully covered |
| Ownership and extensibility | MIT-licensed source that can be inspected and customized | Who will host, secure, upgrade, support, and maintain your deployment |
| Integrations | Supabase and configurable AI, messaging, and tax-provider integrations | Availability, cost, credentials, provider terms, and regional support for each integration |
| Operations at scale | Multi-tenant application architecture and role controls | Performance, backups, monitoring, disaster recovery, access reviews, and support SLAs under your expected load |

Use a representative pilot: import sample data, run a purchase through receiving and sale, test returns and GST outputs, and compare the resulting records with your current system. Get professional advice for local regulatory and tax obligations.

## Technology

- React 18, TypeScript, and Vite
- Tailwind CSS and shadcn/ui
- Supabase Auth, PostgreSQL, Row Level Security, Storage, and Edge Functions
- Fireworks AI and Amazon Bedrock integrations for configured AI workflows
- Progressive Web App support

## Run locally

Requirements: Node.js and npm.

```sh
cp .env.example .env
# Add your own frontend configuration to .env
npm install
npm run dev
```

Create a production frontend build with:

```sh
npm run build
```

The frontend requires a Supabase project. Backend features also require the relevant database migrations and edge functions to be deployed, plus provider-specific secrets where applicable. See [`.env.example`](.env.example) for variable names. Never commit `.env` or production credentials.

## Deployment and production readiness

This repository contains application code; it does not provision or operate production infrastructure for you. Before serving real users:

1. Create and configure your own Supabase project and hosting environment.
2. Apply and review the database migrations, then deploy the required Edge Functions.
3. Configure secrets separately for each environment and enable only the integrations you use.
4. Test tenant isolation, user roles, backups and restoration, imports, invoice outputs, and external integrations.
5. Validate applicable pharmacy, tax, privacy, and record-retention requirements with qualified professionals.

Existing deployments are not changed by cloning or building this repository. Deploy code and database changes to production only through your normal release process.

## Further reading

- [Developer handbook](DEVELOPER_HANDBOOK.md) — product modules, architecture, access model, and development patterns.
- [Migration engine design](docs/SYSTEM_DESIGN_ERP_MIGRATION_ENGINE.md) — Tally/Marg import flow and staging safeguards.
- [ERP query engine design](docs/SYSTEM_DESIGN_ERP_QUERY_ENGINE.md) — natural-language queries, analysis, calculations, and current deployment notes.

## License

Licensed under the [MIT License](LICENSE).
