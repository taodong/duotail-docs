---
id: mobile-app-privacy
title: Mobile App Privacy
sidebar_label: Mobile Apps
sidebar_position: 4
---

# Mobile App Privacy

This page covers **Duotail Mail for iOS** and **Duotail Mail for Android**. The apps follow the same principle of **Data Minimalism** as the rest of Duotail: they ask for nothing they don't need, keep almost nothing on your phone, and send nothing to anyone but Duotail and, when you subscribe, your app store.

Everything on our [Privacy & Security Summary](/privacy) applies to the apps too. This page lists what is different about using Duotail from a phone.

---

## 📵 What the Apps Don't Do

* **No tracking or analytics:** The apps contain no analytics, advertising, profiling or crash-reporting SDKs.
* **No hardware identifiers:** The apps never read your advertising ID, IMEI, serial number or Android ID.
* **No device permissions:** The apps don't ask for your contacts, photos, camera, microphone, location or notifications. The Android app declares only Internet access; the iOS app requests no permissions.
* **No email on your phone:** The apps manage your gateway. They don't download or store your emails.

---

## 📱 Device Information Sent at Sign-In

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

## 🔑 What Stays on Your Phone

| Data | Where | Removed |
| :--- | :--- | :--- |
| **Sign-in token** | iOS Keychain (this device only) or Android storage encrypted with an Android Keystore key | When you sign out, when the session ends, or when you delete your account |
| **Install ID** | Same as the sign-in token | When you delete your account or reinstall the app |
| **Account data** (profile, addresses, inboxes, contacts, history) | Memory only | When you sign out or close the app |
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

## 🤖 Bot Protection

When it is turned on, signing in and registering are protected by **Cloudflare Turnstile**. The app opens the Turnstile check in a web view, and Cloudflare processes signals from that web view to tell people from bots. Cloudflare's handling of that data is described in Cloudflare's own privacy policy.

---

## 💳 In-App Purchases

You can subscribe to the **Basic** plan from the apps through the **App Store** or **Google Play**.

* **Payment details:** Apple or Google handles your payment. Duotail never sees your card or bank details.
* **Linking your purchase:** The app attaches a random ID for your Duotail account to the purchase, so your app store's renewal notices reach the right account. It also sends us the store's receipt for the purchase, which we check with Apple or Google before we turn on your plan.
* **Store records:** Apple and Google keep their own purchase records under their own privacy policies.

:::warning Deleting your account with an App Store subscription
Deleting your Duotail account **does not cancel an App Store subscription**. Apple keeps charging you until you cancel it at [apps.apple.com/account/subscriptions](https://apps.apple.com/account/subscriptions). A **Google Play** subscription is cancelled for you when you delete your account: renewal stops and there is no refund.
:::

---

## 🚪 Signing Out and Deleting Your Account

* **Sign out:** Removes the sign-in token from your phone and signs out the device on our server. The install ID is kept so that signing in again shows up as the same device.
* **Change password:** Changing your password in the app signs you out on that phone immediately. The apps on your other phones stay signed in until their current access token expires, up to 30 minutes, and then you need to sign in again with the new password. If you change your password on the website, all your phones stay signed in until their access token expires in the same way.
* **Delete account:** You can delete your account from the app, from your **Account Page** on the web, or from the public **Delete Account** page. Your device records are deleted with your account, and the app removes its sign-in token and install ID from your phone. See **Exit Policy & Sovereignty** in our [Privacy & Security Summary](/privacy) for what else is removed.
* **Uninstall:** Removes the app's data from your phone. On iOS, Keychain items may stay on the phone after uninstalling, but the app deletes them the next time it is installed.

---

### Related Resources
* [Privacy & Security Summary](/privacy)
* [Personal Data Inventory](/privacy/personal-data-inventory)
* [Data Security & Encryption](/privacy/data-encryption-protocol)
