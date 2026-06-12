---
description: Reconcile vendor invoices against purchase orders and produce a reconciliation report.
allowed-tools: Read, Write, Bash
---

# /bizops:reconcile

Reconcile vendor **invoices** against their matching **purchase orders** using the `reconcile-invoices` skill.

Start the reconciliation workflow:

1. Ask the user for the folder containing the invoice and PO PDFs (if not already provided).
2. List the PDFs found and confirm which are invoices and which are purchase orders.
3. Follow the `reconcile-invoices` skill to extract fields, match invoices to POs, compare them, and flag discrepancies.
4. Escalate — rather than guess — on missing POs, unreadable PDFs, currency mismatches, duplicate invoice numbers, or any amount/quantity/line-item mismatch.
5. Produce the reconciliation report in the format defined by the skill.

If the user passed a folder path or context via `$ARGUMENTS`, use it as the starting point rather than asking from scratch.
