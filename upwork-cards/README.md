# Upwork portfolio cards

Ready-to-upload attachments for the Upwork profile (`Data & Reporting Automation`).
Each image is **1200 × 800 PNG**, generated from the same source files as this portfolio.

| File | Upload as | Title | Attach to |
|---|---|---|---|
| `03-fund-control-tower.png` | 1st (strongest) | Fund Reconciliation & Control Tower | live screenshot, cropped |
| `01-approval-workflow.png` | 2nd | Approval Workflow Web App | workflow diagram |
| `02-field-data-collection.png` | 3rd | Field Visits with GPS & Photo Evidence | workflow diagram |
| `04-sales-inventory-erp.png` | 4th | Sales, Order, Inventory & Delivery ERP | rule diagram |
| `05-spreadsheet-to-database.png` | 5th | Spreadsheet to Database, and a Report That Refreshes | before/after |
| `06-offline-first-app.png` | 6th | Offline-First Business App (PWA + Android) | interface mockup |

`00-all-cards.png` is a contact sheet for previewing all six at once — do **not** upload it.

## Honesty notes

- Only card 03 is a real screenshot. The other five are explicitly labelled
  *workflow diagram* / *interface mockup* in the card footer, so nothing is passed off as a client screenshot.
- Card 03 is cropped above the "Liability by Entity" rows so no employer/entity name is visible.
- No beneficiary names, phone numbers or documents appear in any card.

## Regenerating

The cards are plain HTML rendered headlessly:

```
chrome --headless=new --hide-scrollbars --window-size=1200,800 \
       --screenshot=out.png card.html
```

Card 03 embeds `control-tower-cropped.png` (top 330 px of the internal dashboard screenshot).
