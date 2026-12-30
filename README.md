<div align="center">

<img src="media/icon.png" alt="Massrofi Android app icon" width="92" />

# Massrofi | Arabic Expense Tracker for Android

**Plan your salary, track spending and manage monthly commitments in Egyptian pounds.**

[**Download the stable Android APK · V2.3.2**](https://github.com/Jenzo0/Massrofi-Releases/releases/download/v2.3.2/Massrofi-v2.3.2-release.apk) &nbsp; · &nbsp; [Verify SHA-256](https://github.com/Jenzo0/Massrofi-Releases/releases/download/v2.3.2/SHA256SUMS.txt) &nbsp; · &nbsp; [Latest release](https://github.com/Jenzo0/Massrofi-Releases/releases/latest)

Android 7.0+ &nbsp; · &nbsp; Arabic interface &nbsp; · &nbsp; EGP &nbsp; · &nbsp; Developed by **Jenzo**

</div>

## How much can you spend today?

Massrofi is an offline personal finance app for Android built for everyday life in Egypt. Enter your monthly salary, set money aside for bills and check the daily spending estimate. The dashboard separates paid expenses, upcoming payments and debts so you can see where the month stands before making your next purchase.

## What's new in V2.3.2

- See your active savings circles on the dashboard. The available balance reserves your contribution for the selected month.
- Review unpaid circle contributions and installments alongside personal debts. Paying a scheduled amount clears that item without a second deduction.
- Paired buttons and summary cards stay the same size, including when Arabic labels wrap.

For example, a salary of EGP 10,000 with a monthly circle contribution of EGP 2,000 and an installment of EGP 500 leaves EGP 7,500 available. Paying both clears EGP 2,500 in dues and keeps the same EGP 7,500 available.

## Inside Massrofi

Switch between Mint Light, Emerald Light, Emerald Night and Navy Champagne from Appearance in Settings. Screenshots use a clean Android emulator and illustrative amounts.

<p align="center">
  <img width="31%" src="media/dashboard.png" alt="Monthly budget with EGP 7,500 remaining after reserving a savings circle contribution and an installment" />
  <img width="31%" src="media/wallets.png" alt="Egyptian bank and mobile wallet tracker with CSV statement import" />
  <img width="31%" src="media/appearance.png" alt="Arabic appearance settings with four themes including Navy Champagne" />
</p>

### Follow a payment from debts to your savings circle

<p align="center">
  <img width="31%" src="media/debts.png" alt="Unpaid phone installment and savings circle contribution totaling EGP 2,500" />
  <img width="31%" src="media/circle.png" alt="Monthly Gam'eya contribution and payout controls" />
</p>

## Budgeting tools for Egypt

- **Salary planning.** Adjust the 50/30/20 split for needs, wants and savings. Set category limits to catch overspending.
- **Daily expenses.** Record purchases, additional income and unpaid bills. Search your ledger and compare months.
- **Installments and subscriptions.** Schedule recurring costs and keep track of payment dates.
- **Savings circles.** Track your monthly Gam'eya contribution, payout turn and payments already recorded.
- **Bank statements.** Review CSV transactions before import. Export monthly PDF reports or CSV files when you need a copy.

### Mobile wallets

Keep manual balance snapshots for Vodafone Cash, Orange Cash, Etisalat Cash and wallets from CIB, NBE, Banque Misr, ALEXBANK and QNB. Select a saved wallet when entering a ledger transaction. Monthly wallet activity is separate from your manually entered balance.

Older simulated accounts stay hidden. Enter the actual balance of each wallet you want to track. Massrofi does not connect to a bank or move money. Never enter a card number, bank password or one-time code.

## Install and update

1. [Download Massrofi for Android](https://github.com/Jenzo0/Massrofi-Releases/releases/download/v2.3.2/Massrofi-v2.3.2-release.apk). Open the APK and confirm installation. If prompted, allow installation from the app you used to download it.
2. Enter your salary or restore a password-protected backup. Keep your backup password in a separate safe place.
3. The official app checks for stable releases on startup and daily when online. To check manually, open **More → Settings → GitHub updates**. Android asks you to confirm installation.

You do not need a GitHub account or token. Only install the APK. GitHub's automatic archives contain the public download page and its media at the tagged revision. The application source stays private.

### Moving from an older installation

The current stable channel uses a permanent signing identity. If Android accepts the upgrade, install it over the existing app to keep your records. To migrate, use **Reports → Export encrypted backup** in the older app. Save the `.masroofi` file outside the app directory and restore it from the welcome screen. If you have a debug build or an older installation with a different signature, export an encrypted backup and verify that it restores on another device before uninstalling. Removing the old app also removes its local data.

<details>
<summary>Verify the signing certificate</summary>

Package ID · <code>com.jenzo.masroofi</code>

Certificate SHA-256

<code>e12b274e833c6a8d70a3db7e932df34d248f5b9e0642d6f6f8ffef669ecd63aa</code>

The [download checksum](https://github.com/Jenzo0/Massrofi-Releases/releases/download/v2.3.2/SHA256SUMS.txt) identifies this specific APK. The certificate fingerprint above identifies the signer across releases.

</details>

## Privacy and support

Financial records are stored in an encrypted database on your device. Local budgeting works offline. Optional cloud analysis requires your consent and a personal Gemini key. Update checks contact GitHub without uploading your financial records.

Use [GitHub Issues](https://github.com/Jenzo0/Massrofi-Releases/issues) for feedback. Include the app version, Android version and steps to reproduce the issue. Remove personal details, balances and account information from screenshots.
