# Project memory

## Product intent & audience

- Invoice OCR application: users scan/upload invoice documents, OCR extracts header + line-item data, then user reviews and confirms editable product rows.
- Likely small-business / accounting-oriented use case (HSN codes suggest India GST context).

## Brand personality & voice

- Assistant tone is informal and helpful ("hey can u pls...", "Let me pull up...").
- Clarifies mistakes directly but without condescension.

## Visual design & UX direction

- Workflow is scan → review/confirm editable rows → save.
- Line items have per-row `confidence` and `needs_review` flags, implying UI surfaces low-confidence rows for user attention.

## Decisions, constraints & rationale

- Stack: vite-react.
- Database is intentionally minimal: two tables only.
  - **invoices** (header): `id` (uuid), `supplier`, `bill_number`, `total_amount`, `status`, `source_filename`, `created_at`
  - **invoice_items** (line rows): `id`, `invoice_id` → invoices, `item_name`, `hsn_code`, `quantity`, `rate`, `amount`, `confidence`, `needs_review`, `created_at`
- `hsn_code` and `needs_review` were added as later schema updates, not part of original setup.
- No purchase-order / goods-receipt tables exist in this project; those belong to a separate project.

## Open questions & assumptions

- Assumed India/GST context due to `hsn_code`; not yet confirmed.
- No explicit `.bolt/prompt` authored yet; global instructions may be added later.
- Backend/database technology not yet identified.
- No field-level types or constraints documented beyond what's listed above.