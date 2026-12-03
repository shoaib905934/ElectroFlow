# ElectroFlow: Electrical Goods GST Billing and Stock

The same app as MedFlow, converted for electrical heavy items (wire, cable, conductor, transformers, poles, insulators, switchgear, fittings). It prints a GST **Tax Invoice** in the standard supplier format: firm block, transporter and e-way bill, Buyer (Bill to) and Consignee (Ship to), items table with HSN, CGST/SGST or IGST, received and balance amounts, an HSN summary and a signature.

Files: `index.html` (the app), `sw.js`, `manifest.json`, `icon-192.png`, `icon-512.png`, plus `.github/workflows/build-apk.yml` for the Android app. Keep the first five in the same folder.

## Put it live on GitHub Pages
1. Create a **new** repo named exactly `ElectroFlow` (keep MedFlow in its own repo).
2. Upload `index.html`, `sw.js`, `manifest.json`, `icon-192.png`, `icon-512.png` to the root.
3. Upload `build-apk.yml` to `.github/workflows/build-apk.yml`.
4. Repo → Settings → Pages → Deploy from a branch → `main` / `(root)` → Save.
5. After about a minute the app is at `https://shoaib905934.github.io/ElectroFlow/`.

If you use a different repo name, change `SITE_URL` in `build-apk.yml` and `APK_DOWNLOAD_URL` in `index.html`.

## Separate from MedFlow
ElectroFlow uses its own phone storage (`ElectroFlowDB`), its own MEGA folder (`ElectroFlow Backups`) and its own Android package (`com.electroflow.app`). MedFlow and ElectroFlow can be on the same phone and the same GitHub account without mixing data.

## First start
The welcome screen asks for the **firm name and address**. Add your **GSTIN** too: its first two digits set your state, which decides CGST + SGST (same state) or IGST (other state). Later, in **Business**, you can set:
- **Invoice number prefix** and **next invoice number** (for example, start at 240 to continue your current book). Numbers run in one series and are never reused.
- **Bank details** and **terms**, printed in the box beside the totals.
- **Invoice colour**: Classic (black and white, like a standard GST invoice), Navy, Green or Orange. The layout is the same in all four.

## Stamp and signature
Business → **Stamp and signature**: upload a photo of your signature and of your company stamp (on white paper). The app removes the white background and trims the edges, then prints both above "Signature" on the screen invoice, printouts and PDFs. Untick "Print stamp and signature on invoices" to turn them off.

## Making an invoice
1. **Buyer (Bill to)**: name, GSTIN, address. Past buyers are suggested as you type and fill their details. Typing the GSTIN sets the place of supply automatically.
2. **Consignee (Ship to)**: tick "Same as buyer", or untick to enter a different delivery site.
3. **Transport and E-way bill** (optional): transporter, vehicle no., e-way bill no. and date.
4. **Items**: pick from stock or type any item. Choosing or typing a stock item fills its **rate, HSN, unit and GST % automatically** (typing the first few letters is enough when only one item matches). After adding, you can still change the qty, rate, discount and GST % of any line right in the items table; "Use stock rate" puts the stock rate back. Each line has its own HSN, unit (KGS, MTR, NOS, SET...), quantity (decimals allowed, e.g. 200.5 KGS), rate, discount and GST %.
5. **Payment**: Cash, UPI / Bank or Credit. Leave "Received amount" empty for full payment (Cash/UPI) or nothing received (Credit); type a figure for part payment. The balance prints on the invoice.

## Editing an invoice
- **Before saving:** change anything in the form or the items table. The preview updates as you type.
- **After saving (any time before or after printing):** tap the pencil **Edit** button on the invoice in Sales, or **Edit** in the invoice viewer. The invoice opens in the billing form with an amber "Editing invoice" bar. Save it again and it keeps the **same invoice number**; the stock is corrected automatically (old quantities go back, new ones come out, both shown in Stock History). "Cancel edit" leaves it unchanged. Voided invoices cannot be edited.

## Invoice fields (add or remove anything)
Business → **Invoice fields** (also the "Invoice fields" button on the Billing screen):
- **Switch parts on or off:** GST, Discount, HSN column, HSN summary, Transport/E-way bill, Consignee (Ship to), Received/Balance, Amount in words, Bank details, and Round off to the nearest rupee. With GST off, no tax is added and a "Tax Invoice" heading prints as "Invoice".
- **Your own invoice fields** (PO No., Work order no., Site, DC No. …): filled in on the Billing screen, printed in the top-right box.
- **Extra details for each item** (Size, Make, Model …): typed when adding an item, printed under its name.
- **Extra charges and deductions** (Freight, Loading, Installation, Advance received …): choose Add or Less, optional GST % (a taxed charge is added like an item and appears in the HSN summary), and an optional default amount.
Saved invoices keep the layout they were made with, so changing these never alters old invoices.

## Look
The default app colour is now **Business** (navy with an amber "New invoice" button). The old orange look and other colours are under Business → App colour.

## Stock
- Categories: Wire & Cable, Conductor, Transformer, Poles & Structures, Insulators, Switchgear & Meters, Hardware & Fittings, Lighting, Service / Labour (no stock), Other.
- **Upload invoice** reads a supplier's tax invoice (Excel, CSV, PDF or photo) and picks up product, HSN, qty, unit, rate and GST %. The rate on a purchase invoice is your buying rate, so change it to your selling rate before tapping Add to stock.
- Overselling is blocked. Every stock change is in the Stock History.

## Sales and GST
- Sales shows invoices, GST collected and credit due.
- **Export Excel (CSV)** gives invoice-wise taxable value, CGST, SGST, IGST, totals and balances, plus an **HSN-wise summary** for GSTR-1.
- **Sales register** prints the filtered invoices with GST columns (A4 landscape).
- **Void** keeps the invoice marked cancelled (best for GST). **Delete** removes it. Both can put the stock back. A number is never reused.

## Backup (MEGA)
Business → Connect MEGA → sign in with your own MEGA account. Every change uploads automatically to an `ElectroFlow Backups` folder, with one dated copy per day (last 30 kept). On a new phone: welcome screen → Restore my data from MEGA.

## Android APK
The workflow `build-apk.yml` builds `ElectroFlow.apk` on GitHub and publishes it at
`https://github.com/shoaib905934/ElectroFlow/releases/download/android/ElectroFlow.apk`.
Run it from the repo's **Actions** tab (Build Android APK → Run workflow). To let future APKs install over the old one, save a signing key as the repo secret `ELECTROFLOW_KEYSTORE` (base64 of the .jks file), as you did for MedFlow.

## Printing
Business → Printer paper: **A4** (normal printer, the full tax-invoice format) or **80 mm** (thermal receipt with the GST split). Downloaded and shared PDFs are always A4.
