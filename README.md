# Meba Dental Clinic

A no-install dental clinic dashboard prototype for exploring common front-desk workflows.

## Run it

Open `index.html` in a modern browser. There is no build step or package installation.

## Included demo workflows

- Browse appointment lists, provider day schedules, weekly agendas, and monthly calendars, including clinic and home visits.
- Add and edit patient details; search by name, phone, email, or patient ID.
- Book, edit, postpone, reschedule, confirm, check in, complete, cancel, or mark appointments as no-shows, with provider/time conflict checks.
- Record home-visit addresses and optional access instructions. Home visits reserve a fixed 30-minute travel buffer before and after the provider's appointment; no maps or route calculations are included.
- Review appointment change history. The demo records that patient notifications were not sent; it has no messaging integration.
- Open patient charts with demo medical history, allergies, medication history, and emergency contacts.
- Use the dedicated prescriptions workspace to search patient-linked medication records, review draft / active / completed / discontinued status, and document clinician-entered strength, dose, route, timing, duration, quantity, refills, dates, prescriber, pharmacy, indication, and directions. Drafts can be updated from the workspace or patient chart.
- Record tooth statuses on an adult Universal-numbering dental chart.
- Add clinical notes, attach and download X-rays or scans as images, PDFs, or DICOM files, and create prescription drafts.
- Review searchable treatment plans in Proposed, Active care, and Completed tabs. Proposed details can be edited; accepted details lock, and completing care requires a note that remains editable afterward.
- Manage products with SKUs, supplier links, unit costs, reorder points, target quantities, storage locations, and notes. Click a product row for its details or use the far-right Open page button to open its product record.
- Keep supplier contacts, account numbers, addresses, terms, and notes; record supplier bills, due dates, partial stock receipts, lot / expiry details, and partial or full supplier payments. Review outstanding and overdue balances by supplier, purchase and payment history, and a stock movement ledger; export product, purchase, and stock-history CSVs.
- Purchase entries capture one product line each. For a multi-product supplier invoice, record each line with the same invoice reference; payments are recorded against each line entry.
- Track patient-level and invoice-level charges, payments received, remaining balances, due dates, and overdue amounts. Patient account rows open the account or record a payment against its next due invoice.
- Create itemized patient invoices with quantities, unit fees, tax / fees, discounts, and an estimated insurance contribution. The patient responsibility is calculated in cents; insurer amounts are estimates and are not submitted as claims.
- Completing a checked-in appointment or an in-progress treatment plan can create its invoice, record an immediate payment, and calculate the remaining balance. Duplicate invoices are prevented for the same completed record.
- Filter and sort billing records; search invoices and payments; print invoices, receipts, and patient statements or save them as PDF through the browser print dialog.
- Reverse a payment by recording a reason; the original payment remains in history, and the balance and net collection reports update. Billing history records invoice, payment, reversal, and follow-up events.
- The header reminder lists balances due today, overdue, or due in the next seven days. Follow-up contacts can be logged without sending messages. Invoice due dates default to 30 days and can be changed.
- Log simulated recall contacts without sending messages.
- Use larger controls, clearer labels, keyboard focus indicators, and readable status text.
- Export billing details, inventory, or the selected performance report.
- Compare billed charges and collected payments across daily, weekly, monthly, quarterly, or yearly buckets; review completed visits and distinct patients seen per bucket, plus procedure and provider summaries in separate report tabs.
- View a team directory with illustrative roles and permissions.

Demo record data is stored in the browser's `localStorage`, and imaging attachments are stored in IndexedDB. The seeded names and all example records are fictional. Existing inventory records are migrated to product records when loaded; opening stock is logged as an opening balance, without creating supplier debts.

New invoices default to a due date 30 days after issue, which can be changed when creating the invoice. Existing demo invoices without a stored due date use the same 30-day estimate. Reports group charges by invoice date and net collections by the date of each payment or reversal; patient-volume counts include completed appointments only.

Payment reminders are in-app only: they update while the clinic page is open and are visible when the page is next opened. The demo does not send patient messages, email, SMS, or operating-system notifications.

## Important limitations

This is a front-end demo, not a production clinic management system. All records and uploaded files must remain fictional. Imaging attachments are stored in this browser's IndexedDB; they are not encrypted or backed up. The demo has no clinical image viewer or imaging server and does not import records from other systems or support real patient data. Role labels do not enforce access; there is no authentication, server-side database, encrypted backup, tamper-proof audit trail, electronic prescribing, medication database, allergy / interaction checking, e-signature, pharmacy transmission, messaging, insurer claims integration, payment processing, or bank reconciliation. Prescription entries are local documentation only; their status does not mean they have been reviewed, signed, sent, or dispensed. Billing history is a browser-local activity log, not a regulatory audit trail. Insurance contributions are estimates that staff must verify; the demo does not submit claims or adjudicate coverage. The sidebar's Sign out button explains that no authenticated session exists; it does not log out or clear browser-local records. Supplier balances are calculated only from purchase records entered in this browser; they are not connected to supplier accounts, purchase orders, bank feeds, payment processing, or a full accounting ledger. Financial summaries are illustrative and are not bookkeeping, tax, or audited accounting records. The home-visit travel buffer is a fixed scheduling precaution, not a route estimate. Browser-local storage is not a secure medical-record store. Do not use it for clinical care, prescribing, billing, or regulatory compliance.
