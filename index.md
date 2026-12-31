# Privacy Policy for Paisa

**Effective date:** December 31, 2026
**Contact:** [INSERT_CONTACT_EMAIL]

Paisa (`in.paisa.ledger`) is an offline personal finance ledger for Android. This policy explains what information Paisa accesses on your device, how it is processed, and how you can control or delete it.

## 1. No Internet Access, Servers, or Sharing

- Paisa does **not** request the Android `INTERNET` permission.
- Paisa does **not** include analytics, advertising SDKs, crash-reporting services, remote models, or cloud sync.
- Android system backup is disabled (`allowBackup="false"`, `fullBackupContent="false"`).
- No data is transmitted off your device, sold, or shared with third parties.

## 2. Sensitive Permissions (Automatic Edition Only)

The **Manual** edition requests no Android permissions and has no background listener.

The **Automatic** edition optionally requests the following capabilities only after you review an in-app disclosure and agree:

### Bank SMS (`READ_SMS`)
- **What is accessed:** SMS inbox messages from the current calendar month and the preceding 12 calendar months, only when you explicitly tap **Scan inbox** or **Recheck bank alerts**. Paisa does not register a background SMS receiver.
- **How it is used:** Messages are checked locally against a bundled list of bank DLT sender IDs (promotional `P` headers are rejected). Recognized transaction alerts are parsed in memory on your device to extract ledger fields (amount, direction, date/time, payment rail, masked account label, counterparty, reference/UTR, reported balance, credit limit/due date, and category).
- **What is not kept:** Raw SMS message text is **not** saved to the database or logs.

### Payment Notifications (`BIND_NOTIFICATION_LISTENER_SERVICE`)
- **What is accessed:** Android's Notification Access permission is broad and delivers notifications to enabled listeners. Paisa checks the source package before reading text and processes only new notifications from the configured payment apps: Google Pay, PhonePe, Paytm, BHIM, Amazon Pay, CRED, Navi, super.money, MobiKwik, and WhatsApp Pay.
- **What is skipped:** Notifications from other apps, group summaries, multi-line inbox digests, and ordinary WhatsApp chat messages (`CATEGORY_MESSAGE`) are dropped.
- **How it is used:** Matching payment alerts are parsed in memory on your device when UPI alert imports are enabled in **Sources**.
- **What is not kept:** Raw notification text is **not** saved to the database or logs.

## 3. Data Stored Locally on Your Device

All data stays in Paisa's private app storage (`paisa.db`, `merchant-rules.json`, and app preferences):
- Extracted transaction records (amounts in paise, direction, timestamps, account type/bank label/last 4 digits when reported, payment rail, counterparty/category, reference/UTR, balance/due details, and source type).
- A SHA-256 replay hash derived from alert metadata and normalized text to prevent duplicate imports. When you remove a single entry, only this opaque hash marker is kept so the removed alert is not re-imported on the next scan.
- Your optional own account endings / UPI IDs (used locally to detect self-transfers), display settings, disclosure acceptance flags, and personal merchant category overrides.

Paisa's local SQLite database is protected by Android app sandboxing and is not independently encrypted.

## 4. Your Controls and Data Deletion

- **Pause notification imports:** Go to **Sources → UPI alerts → Pause imports**.
- **Revoke permissions:** Turn off **SMS** or **Notification access** for Paisa anytime in Android Settings.
- **Remove a single entry:** Tap the entry in **Activity** and select **Remove entry**.
- **Delete all local data:** Go to **Sources → Clear local data** to erase all ledger rows, replay hashes, personal merchant rules, and app preferences. Uninstalling the app also deletes its private storage.

## 5. Changes to This Policy

If Paisa's data handling changes in a future version, this policy will be updated and republished with a new effective date.

## 6. Contact

For privacy questions or support regarding Paisa, contact: **[INSERT_CONTACT_EMAIL]**.
