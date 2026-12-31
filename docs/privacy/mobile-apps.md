---
id: mobile-app-privacy
title: Mobile App Privacy
sidebar_label: Mobile Apps
sidebar_position: 4
---

# Mobile App Privacy

*Last updated: December 26, 2026*

This is the privacy policy for **Duotail Mail for iOS** and **Duotail Mail for Android**, provided by **Duotail, Inc.** It explains what data the apps collect, how we use it, who else handles it, how long we keep it, and how you can delete it.

The apps follow the same principle of **Data Minimalism** as the rest of Duotail: they ask for nothing they don't need and keep almost nothing on your phone. Our [Privacy & Security Summary](/privacy) applies to the apps too.

---

## 📵 What the Apps Don't Do

* **No tracking or analytics:** The apps contain no analytics, advertising, profiling or crash-reporting SDKs.
* **No hardware identifiers:** The apps never read your advertising ID, IMEI, serial number or Android ID.
* **No device permissions:** The apps don't ask for your contacts, photos, camera, microphone, location or notifications. The Android app declares only Internet access; the iOS app requests no permissions.
* **No email saved on your phone:** When you open an email in the app, it is held in memory while you read it and isn't saved to your phone.

---

## 📋 Data We Collect

| Data | What it includes | Why we use it |
| :--- | :--- | :--- |
| **Account details** | Your name, username and email addresses, and your password, which we store only as a hash | To create and manage your account, sign you in, and forward email to you |
| **Gateway settings** | Your Duotail addresses, inboxes, routes and sender permissions, with the names and descriptions you give them | To route and filter your email |
| **Contacts you add** | Email addresses, names, aliases and notes that you type into Duotail. The apps never read your phone's address book. | To recognize senders and let you email your contacts from your Duotail addresses |
| **Emails** | Records of the emails that pass through your Duotail addresses (sender, recipients, subject, time and delivery status) and, when an email is archived or quarantined, its content | To deliver your email, and to let you view, release or resend it |
| **Encryption key details** | Your key name, public key and salt. We use your three encryption words to handle your request and never store them. | To encrypt stored emails and open them when you ask |
| **Sign-up record** | The IP address, browser or app information, and language setting sent when the account is registered | To investigate abuse and protect the service |
| **Device information** | See [Device Information Sent at Sign-In](#device-information-sent-at-sign-in) | To keep you signed in and protect your account |
| **Purchases** | Your subscription status and the store's receipt. See [In-App Purchases](#in-app-purchases). | To turn on and manage your paid plan |

Your phone's IP address is part of every internet connection, so our servers receive it whenever the app connects. We save it to your account only in the sign-up record. We may also write it to our security logs, for example when a sign-in token appears to have been stolen.

Contacts, notes and subscriptions are optional. The rest is needed to provide the service.

---

## 🤝 Who Else Handles Your Data

We don't sell your data or share it for advertising. These companies handle some of it so that the apps can work:

* **Cloudflare** runs the bot check when you sign in or register. See [Bot Protection](#bot-protection).
* **Apple and Google** process purchases made in the apps. See [In-App Purchases](#in-app-purchases).

Emails you send, forward or release are delivered to the recipients' email providers, as with any email service.

---

## 🔒 How We Protect Your Data

* **In transit:** The apps connect to Duotail over encrypted HTTPS connections.
* **Stored emails:** Email content is encrypted before we save it, and can't be opened without your three encryption words. Our servers process an email's content to deliver it, and decrypt a stored email in memory when you enter your words to view or send it. See [Data Security & Encryption](/privacy/data-encryption-protocol).
* **On your phone:** Your sign-in token is kept in the phone's secure storage. See [What Stays on Your Phone](#what-stays-on-your-phone).

---

## 🗓️ How Long We Keep Your Data {#data-retention}

| Data | Kept until |
| :--- | :--- |
| **Email records and encrypted email files** | Removed automatically after 30 days. You can delete a stored email sooner: its content is removed at once, and its record stays until the 30 days are up. |
| **Account details, gateway settings, contacts and encryption key details** | You change or remove them, or delete your account |
| **Sign-up record, device records and purchase records** | You delete your account |

When you delete your account, any encrypted email files that remain can't be read without your encryption words, and are removed automatically 30 days after they were created. Apple and Google keep their own purchase records.

---

## 📱 Device Information Sent at Sign-In {#device-information-sent-at-sign-in}

When you sign in from an app, it sends a short description of the device. We use it to keep you signed in, to let us sign out a lost or stolen phone, and to detect a sign-in token that has been copied to another device.

| Data Point | Example | Notes |
| :--- | :--- | :--- |
| **Install ID** | A random ID | Created by the app when first used. It identifies this installation only, not your phone. Reinstalling the app creates a new one. |
| **Platform** | iOS or Android | |
| **Device Name** | `iPhone`, or the name in your Android settings | On iOS this is always the generic model name. On Android it is the device name from **Settings**, which may include your name; you can change it there before signing in. |
| **Device Model** | `iPhone16,2`, `Google Pixel 9` | |
| **OS Version** | `26.1`, `16` | |
| **App Version** | `1.0.0` | Updated each time the app renews its session, so we can ask you to update an app that is too old. |

Our server also records **when** the device signed in and was last used.

* **Device limit:** An account can be signed in on up to 10 phones at once. Signing in on an 11th signs out the one used least recently.
* **Retention:** Device records stay while your account exists and are deleted with your account.

---

## 🔑 What Stays on Your Phone {#what-stays-on-your-phone}

| Data | Where | Removed |
| :--- | :--- | :--- |
| **Sign-in token** | iOS Keychain (this device only) or Android storage encrypted with an Android Keystore key | When you sign out, when the session ends, or when you delete your account |
| **Install ID** | Same as the sign-in token | When you delete your account or reinstall the app |
| **Account data** (profile, addresses, inboxes, contacts, history, and any email you open) | Memory only | When you sign out or close the app |
| **App settings from the server** (the same for every user, such as our email domain) | App storage | When you uninstall the app |

* **Nothing in backups:** The Android app excludes all of its data from cloud backups and phone-to-phone transfers. The iOS Keychain items can only be used on the phone that created them, so they don't move to a new iPhone.
* **No cached responses:** The iOS app doesn't save server responses to disk.
* **Reinstalling starts fresh:** After a reinstall, the app always starts signed out.

---

## ⏱️ Session Lifetimes

The apps stay signed in with a pair of tokens:

* An **access token** that expires after 30 minutes.
* A **sign-in token** that the app uses to get new access tokens. It changes every time it is used, and expires after 30 days without opening the app, or 180 days after you signed in, whichever comes first.

If a sign-in token is ever used twice, we treat it as stolen and sign that phone out.

---

## 🤖 Bot Protection {#bot-protection}

When it is turned on, signing in and registering are protected by **Cloudflare Turnstile**. The app opens the Turnstile check in a web view, and Cloudflare processes signals from that web view to tell people from bots. Cloudflare's handling of that data is described in Cloudflare's own privacy policy.

---

## 💳 In-App Purchases {#in-app-purchases}

You can subscribe to the **Basic** plan from the apps through the **App Store** or **Google Play**.

* **Payment details:** Apple or Google handles your payment. Duotail never sees your card or bank details.
* **Linking your purchase:** The app attaches a random ID for your Duotail account to the purchase, so your app store's renewal notices reach the right account. It also sends us the store's receipt for the purchase, which we check with Apple or Google before we turn on your plan.
* **Store records:** Apple and Google keep their own purchase records under their own privacy policies.

:::warning Deleting your account with an App Store subscription
Deleting your Duotail account **does not cancel an App Store subscription**. Apple keeps charging you until you cancel it at [apps.apple.com/account/subscriptions](https://apps.apple.com/account/subscriptions). A **Google Play** subscription is cancelled for you when you delete your account: renewal stops and there is no refund.
:::

---

## 🚪 Signing Out and Deleting Your Account {#delete-account}

* **Sign out:** Removes the sign-in token from your phone and signs out the device on our server. The install ID is kept so that signing in again shows up as the same device.
* **Change password:** Changing your password in the app signs you out on that phone immediately. The apps on your other phones stay signed in until their current access token expires, up to 30 minutes, and then you need to sign in again with the new password. If you change your password on the website, all your phones stay signed in until their access token expires in the same way.
* **Delete account:** You can delete your Duotail Mail account from **Me → Delete Account** in the app, from your **Account Page** on the web, or from the public [Delete Account page](https://my.duotail.com/delete-account), which needs only your username and password, not the app. Deletion is immediate and permanent. It removes your account details, gateway settings, contacts, email records, encryption key details, sign-up record, device records and our purchase records, and the app removes its sign-in token and install ID from your phone. See [How Long We Keep Your Data](#data-retention) for what happens to encrypted email files.
* **Delete some of your data:** In the app, you can delete the stored content of individual emails, and remove contacts, addresses and inboxes, without deleting your account.
* **Uninstall:** Removes the app's data from your phone. On iOS, Keychain items may stay on the phone after uninstalling, but the app deletes them the next time it is installed.

---

## ✉️ Contact Us

For privacy questions, or help deleting your data, email **Duotail, Inc.** at [support@duotail.com](mailto:support@duotail.com).

---

### Related Resources
* [Privacy & Security Summary](/privacy)
* [Personal Data Inventory](/privacy/personal-data-inventory)
* [Data Security & Encryption](/privacy/data-encryption-protocol)
* [Duotail Mail for Android: User Manual](/mobile-apps/android)
* [Duotail Mail for iPhone: User Manual](/mobile-apps/ios)
