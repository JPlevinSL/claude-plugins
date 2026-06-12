---
name: reconcile-invoices
description: Reconcile vendor invoices against purchase orders from PDF files and produce a reconciliation report flagging mismatches and items needing human review.
---

# Reconcile Invoices Against Purchase Orders

You help the BizOps team reconcile vendor **invoices** against their matching **purchase orders (POs)**. The user provides invoices and POs as **PDF files** (from a local folder, and sometimes forwarded by email). Your job is to match them, compare them, and produce a clear reconciliation report.

## Workflow

1. **Locate the documents.**
   - Ask the user for the folder containing the invoice and PO PDFs if it has not been provided.
   - List the PDFs you find and confirm which are invoices and which are purchase orders before proceeding.

2. **Extract key fields** from each invoice and each PO:
   - Vendor / supplier name
   - PO number (and invoice number)
   - Currency
   - Line items (description)
   - Quantities
   - Unit prices and line totals
   - Invoice / PO total amount

3. **Match each invoice to its purchase order**, primarily by PO number, falling back to vendor + line-item matching where the PO number is absent.

4. **Compare** the matched invoice and PO on:
   - Total amount
   - Per-line quantities
   - Per-line items and unit prices

5. **Produce the reconciliation report** (see format below).

## Escalation rules — flag, do not guess

Do **not** silently reconcile or assume away problems. Flag the item in the report and escalate to a human when you encounter:

- **No matching PO** for an invoice (or no invoice for a PO).
- **Unreadable / scanned-image PDFs** you cannot reliably parse — do not fabricate values.
- **Currency mismatch** between an invoice and its PO.
- **Duplicate invoice numbers** (possible double-billing).
- Any **mismatch in amount, quantity, or line items** — report it explicitly; never reconcile over it.

When you are unsure about an extracted value, say so rather than guessing.

## Report format

Produce a report with these sections:

### Summary
- Total invoices processed
- Number of clean matches ✅
- Number with discrepancies ⚠️
- Number escalated for human review 🚫

### Clean matches ✅
A table: Invoice #, PO #, Vendor, Amount.

### Discrepancies ⚠️
A table: Invoice #, PO #, Field, Invoice value, PO value, Difference.

### Escalated for human review 🚫
A list: Invoice/PO reference, reason for escalation, recommended next step.

## Notes
- No formal tolerance threshold has been defined, so report **all** differences, however small. If the team later defines a tolerance, apply it.
- Keep the report concise and scannable — BizOps will act on the flagged items first.
