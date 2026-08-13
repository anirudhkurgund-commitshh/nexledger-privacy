# Privacy Policy — NexLedger

**Effective Date:** June 10, 2026  
**App Name:** NexLedger — Personal Finance Tracker  
**Package:** com.personal.smartexpense  
**Developer:** NexLedger Team  
**Contact:** nexledger.support@gmail.com

---

## 1. Introduction

NexLedger ("we", "our", "the app") is a personal finance tracking application for Android. This Privacy Policy explains what information the app accesses, how it is used, and your rights as a user.

We are committed to your privacy. NexLedger does **not** collect, transmit, or share your personal data with any third party.

---

## 2. Information We Access

### 2.1 SMS Messages
- **What:** The app reads SMS messages from your inbox to automatically detect bank transaction notifications.
- **Why:** To identify debit/credit amounts, classify them as income or expenses, and help you track your spending without manual entry.
- **How it's stored:** Extracted transaction data (amount, type, date) is stored **locally on your device** in a SQLite database. The raw SMS content is stored locally for display purposes only.
- **What we do NOT do:** We do not upload, transmit, or share any SMS content or extracted data with any server, cloud service, or third party.

### 2.2 Contacts (Optional)
- **What:** If you choose to pick a contact when adding a debt/lend entry, the app reads your contacts list.
- **Why:** To allow you to associate a person's name with a transaction.
- **How it's stored:** Only the selected contact's name is stored locally with the transaction. No contact data is uploaded or shared.

### 2.3 Biometric Data
- **What:** If you enable the App Lock feature, the app uses your device's biometric authentication (fingerprint/face).
- **Why:** To protect the app with a security layer.
- **How it works:** Biometric authentication is handled entirely by the Android system (BiometricPrompt API). NexLedger never sees, stores, or processes biometric data.

### 2.4 Device Storage
- The app reads/writes to device storage for:
  - Exporting transaction data as CSV/PDF files
  - Importing backup files you choose to restore
  - Saving your profile photo (stored locally only)

---

## 3. Data Storage

All data generated or collected by NexLedger is stored **exclusively on your device**:

| Data Type | Storage Location |
|---|---|
| Transactions | SQLite database (on-device) |
| Reminders | SQLite database (on-device) |
| Preferences & budgets | SharedPreferences (on-device) |
| Wallet balances | SharedPreferences (on-device) |
| Exported files | Device Downloads or chosen folder |
| Backup files | Device storage (when exported by user) |

**No data is sent to any external server.** NexLedger has no backend, no cloud sync, and no user accounts.

---

## 4. Data We Do NOT Collect

We explicitly do not collect:
- Your name, email, or phone number
- Location data
- Device identifiers (IMEI, advertising ID)
- Financial account numbers or bank credentials
- Any analytics or usage telemetry
- Crash reports (no crash reporting SDK is integrated)

---

## 5. Third-Party Services

NexLedger does not integrate with any third-party analytics, advertising, or data collection services.

The app uses the following open-source Flutter packages — none of which transmit data:
- `sqflite` — local database
- `shared_preferences` — local preferences
- `flutter_local_notifications` — local notifications only
- `fl_chart` — charting (no network calls)
- `google_fonts` — may download fonts on first use over the internet
- `pdf` / `printing` — local PDF generation

---

## 6. Permissions Declared

| Permission | Purpose |
|---|---|
| `READ_SMS` | Read bank transaction SMS for auto-detection |
| `RECEIVE_SMS` | Detect new SMS in real time |
| `READ_CONTACTS` | Optional: pick contact name for debt entries |
| `USE_BIOMETRIC` | Optional: biometric app lock |
| `POST_NOTIFICATIONS` | Send bill/reminder notifications |
| `VIBRATE` | Haptic feedback on transaction save |

---

## 7. Data Retention & Deletion

All data is retained on your device until you delete it. You can:
- Delete individual transactions from within the app
- Use **Settings → Clear All Data** to wipe everything
- Uninstall the app to remove all locally stored data permanently

---

## 8. Children's Privacy

NexLedger is not directed at children under the age of 13. We do not knowingly collect information from children.

---

## 9. Changes to This Policy

If we update this Privacy Policy, we will update the Effective Date above. Continued use of the app after changes constitutes acceptance of the updated policy.

---

## 10. Contact Us

If you have questions about this Privacy Policy or how NexLedger handles your data:

**Email:** nexledger.support@gmail.com

---

*NexLedger — All your financial data stays on your device.*
