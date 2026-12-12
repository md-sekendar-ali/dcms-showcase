# DCMS: Diagnostic Center Management System

![DCMS](images/dcms-banner.png)

Ready-made Windows software for diagnostic centres, designed and developed by [Md Sekendar Ali](https://github.com/md-sekendar-ali) under the name AynSoft.

DCMS follows a patient from registration to the delivered report, and the money from the first bill to the end of the shift.

> **The source code is private.** This repository shows the product only. The screens and prints are from the real software. Every patient name and figure in them is made up.

## Screens

### Dashboard

The day's money, reports still pending, and stock that is running low.

![Dashboard](images/dashboard.webp)

### Invoices

Find a bill by name, phone, invoice number or patient code. The total and the balance due are in the same row.

![Invoices](images/invoices.webp)

### Closing a shift

Reception counts the cash and DCMS works out the difference. If it is not zero, the shift cannot be closed without a note. A closed shift is never changed.

![Closing a shift](images/shift-close.webp)

### Lab report

Each result prints beside its normal range. The top of the page stays empty for the centre's own letterhead.

<img src="images/report.webp" alt="Lab report" width="560">

## What it does

| Area | What DCMS handles |
|---|---|
| Patients and billing | Registration, tests and packages, discounts, payments and dues |
| Invoices | One print gives three copies: customer, counter and lab |
| Lab | Sample collection, results, verification and delivery |
| Stock | Reagents go down as tests are done, with low stock and expiry warnings |
| Cash | Shifts, expenses, refunds and a counted close |
| Owner's reports | Daily and monthly collection, dues, expenses and discounts |
| Control | Separate logins for admin, reception and lab, with an audit log |
| Safety | Backup and restore, and records that stay on the centre's own computer |

The internet is not needed for billing, reports or cash. It is needed only to send SMS.

## Built with

| Layer | Tools |
|---|---|
| Screens | Python, Qt (PySide6) |
| Database | MySQL, SQLAlchemy |
| Prints | ReportLab PDF |
| Installer | PyInstaller, Inno Setup |

## Ask for a demo

You can see DCMS working with sample data before you decide.

- Website: [mdsekendarali.pages.dev](https://mdsekendarali.pages.dev)
- WhatsApp: [+880 1879-156945](https://wa.me/8801879156945)
- Email: aynsoftltd@gmail.com

---

Copyright (c) 2026 Md Sekendar Ali. All rights reserved. The text and pictures here may not be reused without written permission.
