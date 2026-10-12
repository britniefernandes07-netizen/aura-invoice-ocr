# AURA Invoice OCR

AURA is a React + Vite invoice scanning app that reads invoice images, extracts supplier and line-item details, lets you review and correct the results, and saves confirmed invoices to Supabase.

## Open in VS Code

1. Install Node.js 18 or newer.
2. Extract the zip folder and open the extracted `aura-invoice-ocr` folder in VS Code.
3. Open the integrated terminal in that folder.
4. Install the project packages:

   ```bash
   npm install
   ```

5. Copy `.env.example` to a new file named `.env`.
6. Fill in the two Supabase browser connection values in `.env`.
7. Start the app from VS Code's run or terminal tools.

The app uses the existing Supabase project for saved invoices and the invoice parsing function. The database migrations and function source are included in this folder for future ERP integration.

## Included functionality

- Invoice image upload and OCR
- Supplier, bill number, HSN, quantity, rate, and amount extraction
- Confidence indicators and review flags
- Editable line items before saving
- Supabase persistence for invoices and invoice items
- Saved invoice history with search and filters
- CSV export
- Raw OCR and parser response debugging panels

## Before sharing the project

The downloadable project intentionally does not include `.env`. Keep that file private and do not commit it to source control. Use `.env.example` as the template for the local connection values.
