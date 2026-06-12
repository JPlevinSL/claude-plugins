# Invoice Reconciliation

A BizOps plugin that reconciles vendor **invoices** against **purchase orders (POs)** and produces a clear reconciliation report flagging any mismatches.

## What it does

Given a set of invoice and PO PDFs, the plugin:

1. Extracts the key fields from each invoice and PO (vendor, PO number, currency, line items, quantities, and amounts).
2. Matches each invoice to its corresponding purchase order.
3. Compares amounts, quantities, and line items.
4. Produces a reconciliation report summarising matches and flagging discrepancies.

## Inputs

- **Invoice PDFs** and **Purchase Order PDFs**, provided from a **local folder**.
- The user may reference invoices/POs received via **email**.

## Output

A **reconciliation report** that includes:

- A summary of invoices reconciled.
- ✅ Clean matches.
- ⚠️ Flagged discrepancies (amount, quantity, or line-item mismatches).
- 🚫 Items escalated for human review (see below).

## Escalation rules

The plugin **flags and escalates rather than guessing** when it encounters:

- An invoice with **no matching PO** (or a PO with no matching invoice).
- **Unreadable or scanned-image PDFs** it cannot reliably parse.
- **Currency mismatches** between an invoice and its PO.
- **Duplicate invoice numbers** (possible double-billing).
- Any **mismatch in amount, quantity, or line items** — reported, never silently reconciled.

## Usage

```
/bizops:reconcile
```

Point the command at the folder containing the invoice and PO PDFs, and it will produce the reconciliation report.

## Target team

Business Operations (BizOps).
