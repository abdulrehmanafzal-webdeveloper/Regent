<div align="center">

# Regent

**Purchasing, production, stock, sales and accounts for collar manufacturers, in one Windows program.**

![Platform: Windows 10 and 11](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6)
![Version 1.0.0](https://img.shields.io/badge/version-1.0.0-14213d)
![Works offline](https://img.shields.io/badge/internet-not%20needed-15803d)

[Download](https://github.com/abdulrehmanafzal-webdeveloper/Regent/releases/latest) · [Install](#installation) · [First steps](#step-by-step-guide) · [Help](#troubleshooting)

<img src="docs/screenshots/overview.png" alt="Regent's Overview page with stock, sales, profit, cash and a revenue chart" width="900">

<em>The Overview: stock, sales, profit and cash, with anything that needs attention in colour.</em>

</div>

> [!NOTE]
> All names and figures in the screenshots are made up. A new installation starts empty.

## Contents

- [What Regent does](#what-regent-does)
- [Key features](#key-features)
- [Technology stack](#technology-stack)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [Step-by-step guide](#step-by-step-guide)
- [Backups](#backups)
- [Troubleshooting](#troubleshooting)
- [Known limits](#known-limits)

## What Regent does

Regent follows a collar from raw material to money in the bank. You record each step once, and Regent updates stock, costs, balances and the accounting entries for you.

```mermaid
flowchart LR
  A[Buy bukram] --> B[Make collars] --> C[Sell on an invoice] --> D[Collect payment] --> E[Read your reports]
```

*Bukram* is the stiff interlining fabric that collars are made from.

Regent runs on your own computer. Your records stay there, and it works without internet.

## Key features

| Area | What you can do |
|---|---|
| **Purchasing** | Record bukram by the reel, with freight and other costs included in its stock cost. Return material to a supplier. |
| **Production** | Post batches with material used, good collars, scrap and rejects. See the cost of each batch, and get a warning when too much bukram was used. |
| **Inventory** | See quantities and values for bukram and finished collars, every movement, and grades below their reorder point. |
| **Sales** | Create cash or credit invoices, handle returns and credit notes, and set credit limits. Regent refuses to sell more than you have in stock. |
| **Money** | Follow what customers owe and how late it is, what you owe suppliers, expenses, and the cash and bank books. |
| **Accounting** | Balanced entries are posted automatically. Includes the general ledger, trial balance, profit and loss, cash flow, balance sheet and 12 reconciliation checks. |
| **Reports** | Export 21 reports as PDF or CSV. Print invoices, credit notes and payment receipts. |
| **Control** | Give each person a role. Mistakes are corrected with a reversal, so the original stays visible, and an audit trail records changes. |

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/inventory.png" alt="Inventory page with a low-stock warning"><br><em>Inventory warns when a bukram grade runs low.</em></td>
    <td width="50%"><img src="docs/screenshots/receivables.png" alt="Receivables page with overdue amounts for each customer"><br><em>Receivables show who owes you, and for how long.</em></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/reconciliation.png" alt="Reconciliation page with 12 of 12 checks agreeing"><br><em>Reconciliation compares the ledger with the records behind it.</em></td>
    <td><img src="docs/screenshots/dark-mode.png" alt="The Overview page in dark mode"><br><em>Dark mode: use the moon button at the top right.</em></td>
  </tr>
</table>

## Technology stack

You don't need to install any of these. The installer contains everything.

| Part | Technology |
|---|---|
| Windows program | [Electron](https://www.electronjs.org/) 45, installer made with electron-builder (NSIS) |
| Application | [Next.js](https://nextjs.org/) 16, [React](https://react.dev/) 19, [TypeScript](https://www.typescriptlang.org/) 5 |
| Screens | [Tailwind CSS](https://tailwindcss.com/) 4, Radix UI, TanStack Table, Recharts |
| Records | SQLite database file, through libSQL and [Drizzle ORM](https://orm.drizzle.team/) |
| Input checks | [Zod](https://zod.dev/) 4, React Hook Form |

## Prerequisites

- Windows 10 or 11, 64-bit. Regent 1.0.0 was tested on Windows 11.
- About 500 MB of free disk space, plus room for your records and backups.
- Internet only to download the installer (104 MB).
- A printer is optional.

## Installation

1. Open the [latest release](https://github.com/abdulrehmanafzal-webdeveloper/Regent/releases/latest).
2. Under **Assets**, download the file that ends in `.exe`. The "Source code" files there are not the program.
3. Open the downloaded file.
4. If Windows shows **Windows protected your PC**, choose **More info**, then **Run anyway**. This appears because the installer has no paid signing certificate.
5. Follow the steps. Installing can take a few minutes.
6. Open **Regent** from the desktop or the Start menu.

**To update,** close Regent and run the newer installer. **To uninstall,** use Windows Settings → Apps. Your records are kept in both cases.

## Configuration

### First start

Regent asks for your business and creates your account, which has full access.

<img src="docs/screenshots/setup.png" alt="The set-up page with business, books and account details" width="760">

*The set-up page, shown once on the first start.*

1. Enter your **business name**. The phone and address are printed on your documents.
2. Check the **currency** and the date your **books start on**. You can't change the currency after your first entry, or record anything before the start date.
3. Enter your name, email and a password. The email is only used to sign in.
4. Choose **Start using Regent**.
5. Write down the **recovery code** and keep it somewhere safe.

> [!IMPORTANT]
> The recovery code lets you back in if you forget your password. Without the password, the code and a second Super Admin, nobody can open your records.

Already have records in Regent on another computer? Choose **Restore a backup instead** and select the backup file.

### Settings

<img src="docs/screenshots/settings.png" alt="The Settings page with business details and currency" width="760">

*Settings hold your business details and the lists the other pages use.*

| Setting | What it is for |
|---|---|
| **Business** | Letterhead, currency, fiscal year, sales tax, default credit limit and payment terms, wastage limits, daily reminders |
| **Chart of accounts** | The accounts used for bookkeeping. A standard set is ready to use. |
| **Products** | The collars you make, their prices, and the bukram each one should use |
| **Bukram grades** | The materials you buy, and when to reorder them |
| **Units** | Units such as meter, reel and box |
| **Backups** | Create, check, download and restore backups |

### Staff accounts

Go to **Users and roles** → **Add user**. Give each person their own account.

| Role | Access |
|---|---|
| Super Admin | Everything, including users and period locks |
| Admin | All operations, approvals, settings and reports |
| Accountant | Ledger, payments, expenses and statements |
| Production Operator | Receipts and batches, without cost figures |
| Sales Operator | Customers, invoices and collections |
| Editor | Sales and customers, without cost figures |
| Viewer | Read-only, without cost figures |

<img src="docs/screenshots/users-and-roles.png" alt="The Users and roles page listing four staff accounts" width="760">

*Users and roles: change a role, reset a password or suspend an account.*

## Step-by-step guide

Fields marked with a red star are required. The panel on the right shows the result before you save.

### 1. Enter your starting point

1. **Settings → Bukram grades → Add grade:** add each material you buy.
2. **Settings → Products → Add product:** add each collar, its price and its standard use of bukram.
3. **Purchasing → Suppliers → Add supplier** and **Customers → Add customer:** add who you trade with.
4. **Journal entries → New journal entry → Opening balance:** enter the cash and bank money you start with.

<img src="docs/screenshots/products.png" alt="The product list with prices and bukram per unit" width="760">

*Products, with their list price, lowest price and standard use of bukram.*

### 2. Buy bukram

1. Open **Purchasing** and choose **Record receipt**.
2. Choose the grade and the supplier.
3. Enter the number of reels, the total length and the price. Add freight if you paid any.
4. Choose how it is paid, then **Record receipt**.

<img src="docs/screenshots/purchase-receipt.png" alt="A bukram receipt for ten reels, with the landed cost calculated" width="760">

*Freight becomes part of the cost per meter.*

### 3. Record production

1. Open **Production** and choose **Post batch**.
2. Choose the product, then enter the bukram used and the good collars made.
3. Add scrap and rejects if there were any. Leave labour and overhead blank to use your standard rates.
4. Choose **Post batch**.

<img src="docs/screenshots/production-batch.png" alt="A production batch with the bukram check at 2.1 percent variance" width="760">

*The bukram check compares what you used with the standard.*

### 4. Create an invoice

1. Open **Sales invoices** and choose **New invoice**.
2. Choose the customer, and a cash or credit sale.
3. Add the products and quantities. The list price is filled in for you.
4. Enter a payment if the customer pays something now, then choose **Post invoice**.

<img src="docs/screenshots/new-invoice.png" alt="A new invoice for 25 boxes of collars" width="760">

*A new invoice, with the total and what the customer will owe.*

Open an invoice to **Print** it. Under **More** you can record a return or reverse the invoice.

<img src="docs/screenshots/invoice.png" alt="A paid invoice with its items and the payment applied" width="760">

*A paid invoice. The **Print** button leaves out the margin and your costs.*

### 5. Record money in and out

- **Customer payment:** **Receivables → Record payment**. It settles the oldest invoices first, unless you choose otherwise.
- **Supplier payment:** **Payables → Pay a supplier**.
- **Expense:** **Expenses → Record expense**.
- **Cash to bank, or back:** **Cash and bank → Transfer funds**.

<img src="docs/screenshots/record-payment.png" alt="A customer payment that settles three invoices" width="760">

*Before you save, you see which invoices the payment settles.*

### 6. Read your results

1. Open **Financial statements** for profit and loss, cash flow and the balance sheet.
2. Choose the dates, then **Update**.
3. Use the **Exports** tab to download reports as PDF or CSV.
4. Check that **Reconciliation** says **Reconciled**.
5. When a month is finished, close it under **Periods** to prevent changes to it.

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/profit-and-loss.png" alt="Profit and loss statement"><br><em>Profit and loss for any dates you choose.</em></td>
    <td width="50%"><img src="docs/screenshots/balance-sheet.png" alt="Balance sheet with equal totals"><br><em>The balance sheet, with a check that it balances.</em></td>
  </tr>
</table>

### Handy to know

- Press <kbd>Ctrl</kbd> + <kbd>K</kbd> to search or jump to any page.
- Press <kbd>Ctrl</kbd> + <kbd>P</kbd> to print the page exactly as you see it, including any costs shown. For customers, use the **Print** button.
- Made a mistake? Look for **Reverse** on that entry or in its menu, then enter it again correctly.

## Backups

<img src="docs/screenshots/backups.png" alt="The Backups page with one automatic backup" width="760">

*Settings → Backups: check, download or restore a backup.*

Regent makes one backup on each day it is open and keeps the last 30. They are on the same disk as your records, so also keep a copy elsewhere:

1. Open **Settings → Backups** and choose **Create backup now**.
2. Choose **Download** and save the file to a USB drive.

Your records are in `%APPDATA%\Regent\data`. Regent does not send them anywhere.

> [!WARNING]
> A backup contains all your business records. Store it as carefully as your account books.

## Troubleshooting

| Problem | What to do |
|---|---|
| Windows blocks the installer | Choose **More info**, then **Run anyway**. Download it only from this repository. |
| Too many wrong sign-in attempts | Wait 15 minutes, then try again. |
| Forgotten password | On the sign-in page, choose **Forgotten your password?** and enter your recovery code. Staff can ask a Super Admin for a new password. |
| "Not enough stock" on an invoice | Post the production batch first, and check that its date is not after the invoice date. |
| A date is refused | It is before your books start, in the future, or in a closed period. |
| A page or button is missing | Your role doesn't include it. Ask a Super Admin. |
| Regent doesn't open | Restart the computer. If it still fails, look at the log in `%APPDATA%\Regent\logs`. |

## Known limits

- Regent works on one computer. Copies on different computers don't share records.
- PDF exports show Urdu text as "?". Printed pages and CSV files show it correctly.
- Regent doesn't import bank statements.
- Regent warns you if cash falls below zero, but does not stop you.
