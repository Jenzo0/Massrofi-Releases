<div align="center">

<img src="https://raw.githubusercontent.com/Jenzo0/Massrofi-Releases/main/media/icon.png" alt="Massrofi Android app icon" width="92" />

# Massrofi V3.0.0 | Arabic Expense Tracker for Android

**Plan your salary, track spending and manage monthly commitments in Egyptian pounds.**

[**Download the stable Android APK · V3.0.0**](https://github.com/Jenzo0/Massrofi-Releases/releases/download/v3.0.0/Massrofi-v3.0.0-release.apk) &nbsp; · &nbsp; [Verify SHA-256](https://github.com/Jenzo0/Massrofi-Releases/releases/download/v3.0.0/SHA256SUMS.txt) &nbsp; · &nbsp; [Latest release](https://github.com/Jenzo0/Massrofi-Releases/releases/latest)

Version code `9` &nbsp; · &nbsp; Room schema `v7` &nbsp; · &nbsp; Android 7.0+ &nbsp; · &nbsp; Arabic interface &nbsp; · &nbsp; EGP &nbsp; · &nbsp; Developed by **Jenzo**

</div>

## How much can you spend today?

Massrofi is an offline personal finance app for Android built for everyday life in Egypt. Enter your monthly salary, set money aside for bills and check the daily spending estimate. The dashboard separates paid expenses, upcoming payments and debts so you can see where the month stands before making your next purchase.

## What's new in V3.0.0

Use the four tabs at the bottom to move between tasks. Tap **+** from any section to add an expense, income, salary, transfer, installment plan, debt, savings circle or subscription.

| Tab | What you can do |
| --- | --- |
| Home · الرئيسية | See your recorded balance across all months, the amount left after this month’s commitments, a daily estimate, the next three dates and the last five entries. |
| Accounts · حساباتي | Search and filter transactions, choose where your salary goes, compare spending, import a bank statement or record a transfer. |
| Commitments · الالتزامات | Open a calendar entry to manage its debt, installment, savings circle, subscription or bill. |
| Planning · التخطيط | Set category limits, allocate your salary, track goals, view analytics, export reports and open the financial adviser. |

Tap the Massrofi logo on Home to find settings, notifications, security, backups, updates and app information.

## Inside Massrofi

These V3.0.0 screenshots show an Android emulator with illustrative balances. Choose Mint Light, Emerald Light, Emerald Night or Navy Champagne in Settings.

<p align="center">
  <img width="31%" src="https://raw.githubusercontent.com/Jenzo0/Massrofi-Releases/main/media/dashboard.png" alt="Home with a monthly budget and an illustrative salary of EGP 10,000" />
  <img width="31%" src="https://raw.githubusercontent.com/Jenzo0/Massrofi-Releases/main/media/accounts.png" alt="Accounts, salary entry and internal transfers in Arabic" />
  <img width="31%" src="https://raw.githubusercontent.com/Jenzo0/Massrofi-Releases/main/media/ledger.png" alt="Transaction ledger with search and income and expense entry" />
</p>
<p align="center">
  <img width="31%" src="https://raw.githubusercontent.com/Jenzo0/Massrofi-Releases/main/media/commitments.png" alt="Payment calendar, installments, savings circles and bills" />
  <img width="31%" src="https://raw.githubusercontent.com/Jenzo0/Massrofi-Releases/main/media/planning.png" alt="Salary allocation, monthly budget and savings goals" />
  <img width="31%" src="https://raw.githubusercontent.com/Jenzo0/Massrofi-Releases/main/media/wallets.png" alt="Bank and wallet balances with CSV statement import" />
</p>

## Budgeting tools for Egypt

- **Salary planning.** Adjust the 50/30/20 split for needs, wants and savings. Set category limits to catch overspending.
- **Daily expenses.** Record purchases, additional income and unpaid bills. Search your ledger and compare months.
- **Installments and subscriptions.** Schedule recurring costs and keep track of payment dates.
- **Savings circles.** Track your monthly Gam'eya contribution, payout turn and payments already recorded.
- **Bank statements.** Review CSV transactions before import. Export monthly PDF reports or CSV files from **Planning → Reports** when you need a copy.

### Mobile wallets

Set an initial manual balance for Vodafone Cash, Orange Cash, Etisalat Cash and wallets from CIB, NBE, Banque Misr, ALEXBANK and QNB. Select a saved wallet when entering a ledger transaction. Recorded salaries and paid transactions across all months update the linked balance. Unpaid commitments affect the monthly budget before they move money between balances. Unlinked movements count as cash. Internal transfers move the recorded amount between two accounts without changing monthly income or spending. Upgrading preserves existing manual balance snapshots.

Older simulated accounts stay hidden. Enter the actual balance of each wallet you want to track. Massrofi does not connect to a bank or move money. Never enter a card number, bank password or one-time code.

## Install and update

1. [Download Massrofi for Android](https://github.com/Jenzo0/Massrofi-Releases/releases/download/v3.0.0/Massrofi-v3.0.0-release.apk). Open the APK and confirm installation. If prompted, allow installation from the app you used to download it.
2. Enter your salary or restore a password-protected backup. Keep your backup password in a separate safe place.
3. With automatic checks enabled, the official app checks for stable releases on startup and daily when online. To check manually, tap the logo on Home and choose **Updates**. Android asks you to confirm installation.

You do not need a GitHub account or token. Only install the APK. GitHub's automatic archives contain the public download page and its media at the tagged revision. The application source stays private.

### Moving from an older installation

The current stable channel uses a permanent signing identity. If Android accepts the upgrade, install it over the existing app to keep your records. Before upgrading, export a password-protected backup using the installed app’s backup or reports screen. In the current app, tap the logo on Home and choose **Backup and restore**. Save the `.masroofi` file outside the app directory and restore it from the welcome screen. If you have a debug build or an older installation with a different signature, export an encrypted backup and verify that it restores on another device before uninstalling. Removing the old app also removes its local data.

<details>
<summary>Verify the signing certificate</summary>

Package ID · <code>com.jenzo.masroofi</code>

Certificate SHA-256

<code>e12b274e833c6a8d70a3db7e932df34d248f5b9e0642d6f6f8ffef669ecd63aa</code>

The [download checksum](https://github.com/Jenzo0/Massrofi-Releases/releases/download/v3.0.0/SHA256SUMS.txt) identifies this specific APK. The certificate fingerprint above identifies the signer across releases.

</details>

## Privacy and support

Financial records are stored in an encrypted database on your device. Password-protected backups and plain JSON exports are available through **Backup and restore**; plain exports contain readable financial data. Local budgeting works offline. Optional cloud analysis requires your consent and a personal Gemini key. Update checks contact GitHub without uploading your financial records.

Use [GitHub Issues](https://github.com/Jenzo0/Massrofi-Releases/issues) for feedback. Include the app version, Android version and steps to reproduce the issue. Remove personal details, balances and account information from screenshots.
