# VendorFlow v2.0 — GitHub Pages Android PWA

## Publish
1. Create a GitHub repository named `vendorflow`.
2. Upload the contents of this folder to the repository root (do not upload only the ZIP).
3. Open repository Settings → Pages.
4. Select **Deploy from a branch**, branch `main`, folder `/ (root)`, then Save.
5. After publishing, open `https://YOUR-USERNAME.github.io/vendorflow/` in Android Chrome.
6. While online, open Chrome menu → **Install app** or **Add to Home screen**.

## Use
- Add vendors and opening balances.
- Add purchase invoices with invoice and due dates.
- Record full/partial payments and optionally allocate them to invoices.
- View vendor ledger and outstanding/ageing reports.
- Use Backup → Download JSON Backup regularly.
- On another phone, transfer the JSON file and use Restore. Restore replaces that phone's records.

## Multiple devices
Each phone has a separate IndexedDB database. There is NO automatic synchronization or merge. Do not edit independently on multiple phones and expect records to combine. Use one designated device for data entry, or carefully coordinate full backup/restore transfers.

## Data safety
- GitHub Pages hosts only the application code; records are not uploaded to GitHub.
- Browser data clearing, device reset, app/browser removal, or storage eviction may erase local records.
- Keep at least two backups in separate safe locations.
- No login/PIN is included as requested. Anyone with access to the unlocked phone/browser profile can open the app.
- Do not put confidential financial records on a shared/unsecured device.

## Prototype scope
Includes vendors, opening balances, invoices, payment entries, optional invoice allocations, ledger, outstanding report, ageing, CSV export, JSON backup/restore and offline app-shell caching.
Not included: automatic cloud sync, merge, credit/debit notes, reversals, audit trail, transaction editing/deletion, multi-user permissions, or formal accounting controls. Test and reconcile with sample data before using real books.

## Edit and delete records
The updated version includes Edit and Delete buttons beside vendors, invoices and payments. Deletions ask for confirmation. A vendor with linked invoices/payments cannot be deleted. An invoice with allocated payments cannot be deleted, and its total cannot be reduced below the amount already allocated. Editing or deleting a payment recalculates balances when the app refreshes. The IndexedDB database name and store structure are unchanged, so publishing this update over the existing site preserves records stored in the same browser on that phone. Always export a JSON backup before updating.
