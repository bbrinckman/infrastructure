# ADR-0002 — Business system: custom core, integrate the commodity parts

- **Status:** Proposed (to be detailed in architecture step 5)
- **Date:** 2026-11-26

## Context
Odoo Community is installed but barely used; most work still runs on files. The owner leans towards a system built specifically for the business. There are three legal entities (BE, AT, KZ), each with its own external accountant. BE exchanges data through Billit; AT and KZ through a Nextcloud share. The operations budget is about 5 h/month.

## Options considered
1. **Adopt Odoo Community fully.** It covers a lot. Full accounting and localization for three countries needs Enterprise or extra community modules, and it's a heavy platform to keep up to date.
2. **Build everything from scratch, including bookkeeping.** Fits the business perfectly. Bookkeeping, VAT and e-invoicing for three jurisdictions is a lot of work to build and keep current.
3. **Custom core plus integrations.** Build the business-specific workflow and integrate with existing services for invoicing and accountants.

## Decision
Option 3.
- **Build:** quotes, orders, configured lab equipment, supplier purchasing, logistics.
- **Don't build** bookkeeping or e-invoicing. Push BE invoices to Billit, and generate accountant packs for AT and KZ on Nextcloud.

## Justification
- The value is in the business-specific workflow, which no off-the-shelf ERP fits well.
- Each entity's accountant already keeps the books.
- Billit already handles Belgian invoicing and the accountant exchange.
- Keeps the maintenance load within the operations budget.

## Consequences
- Depends on Billit's API and on the accountants' accepted formats.
- Multi-entity and multi-currency support (EUR, KZT) is needed in the custom data model.
