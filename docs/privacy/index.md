---
title: Privacy & Security
---

# Privacy & Security

:::tip The Duotail Privacy Manifesto
 **Your data isn't our gold; it's a risk we'd rather not hold.**
:::

Duotail is engineered on the principle of **Data Minimalism**. Our goal is to provide a secure gateway that protects your communication without becoming a point of failure for your privacy. This summary outlines how we handle your information and secure your communications.

---

## 🛡️ Zero-Knowledge Message Persistence

We do not operate like a traditional, permanent email archive. Our gateway acts as a secure, zero-knowledge buffer:

* **Zero-Knowledge Persistence:** We only persist processed emails in a zero-knowledge state using modern cryptographic primitives. Because we do not persist decryption keys, your messages are mathematically inaccessible to everyone — including us or any government entities.
* **Dual-Action Purge Protocol:** To minimize data liability, we provide two layers of deletion:
    1. **On-Demand:** You have the power to manually and permanently delete any encrypted record at any time via your dashboard.
    2. **Automated:** To ensure your digital footprint remains minimal, any message remaining in the buffer is automatically and permanently purged after 30 days.
* **Irrecoverable Deletion:** Once a purge is triggered—whether manually or automatically—the data is wiped from our active infrastructure and is completely unrecoverable.

*For a full technical breakdown of our post-quantum `X-Wing` (ML-KEM-768 + X25519), `AES-256`, and `Argon2id` implementation, please visit our [Encryption Documentation](/privacy/data-encryption-protocol).*

---

## 👤 Data Collection Practices

We collect the minimum amount of data required to maintain a secure and trustworthy network:

* **Real Names on the Basic Plan:** Our Free plan remains anonymous. On our paid Basic plan, we ask you to use your real name for your [identity channel](/concepts/channel#identity-channel). We don't routinely verify names, but using a fake name or impersonating someone else may result in your account being deleted without a refund.
* **Metadata Stripping:** Every email that passes through our gateway, whether it is a reply you send or a message forwarded to your inbox, keeps only the headers needed to deliver and display it: sender, recipients, subject, format and unsubscribe links. A reply also carries what's needed to join the sender's conversation. Everything else is removed, including the IP addresses and server trail recorded along the way and the name and version of the mail app used. Copied (Cc) addresses are either replaced with private ones or removed, so no real address is exposed.
* **Service-Only Data:** If information is not strictly necessary for routing or securing your email, we do not store it.

*For a full breakdown of the specific data points we collect for each plan, please see our [Personal Data Inventory](/privacy/personal-data-inventory).*

---

## 🍪 Cookie Policy

We believe your browsing behavior is your own business.

* **Essential Only:** We use essential session cookies only to keep you logged in and secure. 
* **No Tracking:** We do not use profiling scripts, tracking pixels, or cross-site advertising cookies.
* **Not For Sale:** Our revenue is generated through subscriptions, never through the monetization of user data.

*For an exhaustive list of the cookies used across our domains, please see our [Cookie Disclosure](/privacy/cookie-disclosure).*

---

## 📱 Mobile Apps

Our iOS and Android apps follow the same principle of data minimalism.

* **No Tracking:** The apps contain no analytics, advertising or crash-reporting SDKs, never read hardware identifiers, and ask for no device permissions.
* **Device Records:** When you sign in, the app sends a random install ID and basic device details (name, model, OS and app version). We also record when the device was last used, so we can keep you signed in and sign out a lost phone. These records are deleted with your account.
* **Little Kept on Your Phone:** Only your sign-in token and install ID are stored, in the iOS Keychain or Keystore-encrypted Android storage. Your account data is held in memory only, and nothing is included in backups.
* **Store Purchases:** Apple or Google handles your payment; Duotail never sees your card details.

*For the full details, including session lifetimes and in-app purchases, please see our [Mobile App Privacy](/privacy/mobile-app-privacy) page.*

---

## 🚪 Exit Policy & Sovereignty

You maintain full ownership of your routing logic and your presence on our infrastructure.

* **Portable Configuration:** You are never locked in. You may [download your full email configuration](/tutorials/manage-account#1-download-email-configuration) at any time directly from your **Account Page**.
* **Account Deletion:** You may [delete your account](/tutorials/manage-account#2-delete-account) at any time, from your **Account Page** or from the public **Delete Account** page with your username and password. Deletion is immediate and permanent: all active email routing stops at once, and your account, channels, routes, contacts and email history records are removed. Any paid subscription is cancelled at the same time.
* **Stored Email Files:** Encrypted email files are not deleted with the account. They remain unreadable without your encryption words and are removed automatically 30 days after they were created.
* **Billing Records:** Our payment provider keeps invoices and payment records for billing and tax purposes. After deletion, our database no longer links them to you.