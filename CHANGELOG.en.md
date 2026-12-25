# Changelog

The major new features in Gestrics, version by version.

Versioning is [semantic](https://semver.org/).

Spanish version: [CHANGELOG.md](CHANGELOG.md)

---

## [1.1.3] — 2026-12-26

- **One CAT match-rate grid per client**, instead of a single one.
- **A corrective invoice can fix the whole document**: amounts, taxes, the client's details and yours.
- **The original invoice can be downloaded again** after you correct it.
- **Invoices issued from France carry the statements** required there.
- **Before restoring a backup**, the app compares it with what you have and saves a copy of your current data.
- **A two-column invoice**: your details on the left, the client's on the right.
- **In the accounting export, corrective invoices are listed as differences**, so each column adds up to the period's figure.
- **VAT also stated in euros when you invoice in another currency**: you enter the exchange rate and the invoice shows the amount.
- **Under the Spain tax profile, VAT and withholding follow the law**: the client's details say whether they are a business or a private individual, their territory and whether their VAT number was checked in VIES, and the invoice proposes the rates and the statement that apply, including the VAT exemption for translating literary, scientific or artistic works.
- **Preview of the invoice and of the corrective invoice** before issuing them: the exact PDF, marked as a draft, before it gets a number.
- **Quotes to private clients include VAT and the total** with the Spain tax profile, in the PDF and in the email.
- **Mandatory e-invoicing notice for 16 more countries**, including Belgium, Croatia, Norway and Slovakia.
- **A warning if your changes are not being saved** to disk. And if the database is damaged, the app repairs it or, when it cannot, lets you set it aside and restore your backup.
- **Your email password only travels encrypted**: if the server does not offer a secure connection, Gestrics does not send it and tells you.
- **The app's engine is up to date** with security patches. On Mac, macOS 13 or later is required.

## [1.1.2] — 2026-10-28

- **Hourly income per client** in Metrics, and a timer on every job.
- **Dated notes in a contact's history**, also found by the search box.
- **Fixed-price projects**, for work not billed by the word or the hour.
- **Correct an invoice's amount, or cancel it.**
- **A new invoice suggests the terms of the previous one** for the same client.
- **Warnings on issuing** when VAT, or its absence, does not match the client's country.
- **A single reminder for all of a client's overdue invoices.**
- **Expenses with the supplier invoice details**, and the accounting export in Excel too.
- **A time of day on delivery deadlines.**
- **A billing email** on each contact and the **purchase order (PO) number** on the invoice.
- **Restore a backup from the welcome screen** on a new computer.

## [1.1.1] — 2026-10-03

- **Import of memoQ and Wordfast Pro analyses.**
- **Payment terms are written once** and printed on the invoice PDF.

## [1.1.0] — 2026-09-21

- **A 14-day trial**, with no key and no card.
- **Gestrics for Mac**, on Apple Silicon or Intel.
- **Send deliverables and invoices** straight from the project card.
- **Charts in Metrics** and a main currency of your choice.
- **A notice when a new version is available.**
- **A complete visual redesign.**

## [1.0.0] — 2026-08-09

- **Outreach**: contacts, email templates, batch sending, status and history.
- **Projects**: rates, CAT analysis, time tracking, deliverables and a glossary per client.
- **Invoicing**: VAT and withholding, its own PDF, a chained ledger, corrective invoices, tax profiles by country and Stripe payment links.
- **Metrics** for income, expenses and clients.
- **Full backups**, and contacts in CSV, TSV, Excel and ODS.

[1.1.0]: https://github.com/elfurrita/gestrics/releases/tag/v1.1.0
[1.0.0]: https://github.com/elfurrita/gestrics/releases/tag/v1.0.0
