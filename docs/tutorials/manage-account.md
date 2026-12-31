---
sidebar_label: Manage Account
sidebar_position: 7
---

# Manage Account

## Summary
The **Manage Account** page is your central hub for updating your personal profile, managing your subscription, and verifying the email addresses associated with your account.

![Manage Account Page](/img/tutorials/manage-account/manage-account-page.png)

## Account Profile
In the top section, you can manage your basic identity and security settings:
- **Account Name:** Displays the name currently associated with your account.

### Change Name
Click `Change Name` button to update your display name. Since the sender name configured at the `Channel` or `Route` level takes precedence over your `Account Display Name`, updating your name here will not change the sender name for your existing channels or routes.
![Update Name](/img/tutorials/manage-account/update-name.png)

### Change Password
Use `Change Password` button to update your account login password. You must provide both your current and new passwords to complete this change. The new password must be different from the current one and follow the same rules as at [registration](/tutorials/register#register-process).

After the change:

- You are signed out of the website right away and taken to the login page. Sign in again with your new password.
- The Duotail apps on your phones can no longer renew their sign-in. An app that is in use may keep working for up to 30 minutes, then you need to sign in again with the new password.
- We send an email to your confirmed primary address to say that your password was changed. If you didn't make the change, use [Forgot password?](#forgot-your-password) straight away and contact `support@duotail.com`.

![Update Password](/img/tutorials/manage-account/update-password.png)

### Forgot Your Password?
If you can't sign in because you've forgotten your password, you can set a new one with a link we send by email.

1. On the login page, click **Forgot password?** under the login button.
2. Enter your **username** and an **email address on your account**, then click **Send Reset Link**. The email can be any confirmed address on your account, not only the primary one.
3. The page shows: *If we find an account with that username and email, we'll send a password reset link to that email. The link expires in 15 minutes.* For your privacy, the page says the same thing whether or not the account exists.
4. Open the link in the email. On the **Reset Password** page, enter your **New Password** and **Confirm Password**, then click **Reset Password**.
5. You are taken back to the login page with the notice *Your password has been reset. Sign in with your new password.* Sign in with it.

![Forgot Password](/img/tutorials/manage-account/forgot-password.png)

Good to know:

- **The link works once** and expires after 15 minutes. It also stops working if your password changes or the email address is no longer confirmed in the meantime. A dead link shows *This password reset link is invalid or has expired. Request a new one.* with a link to request a new one.
- **The link only sets a password.** It doesn't sign you in.
- **Every phone has to sign in again.** After a reset, the Duotail apps on your phones can no longer renew their sign-in. An app that is in use may keep working for up to 30 minutes, then you need to sign in again with the new password.
- **We tell you about the change.** We email your confirmed primary address to say your password was changed.
- **An address must be confirmed.** We can't send a link to an address that isn't confirmed, including one that has [bounced](#bounced-email).
- **Limits:** to protect your account, only a few reset emails can be sent per hour. If you see *Too many requests. Please try again later.*, wait and try again.
- Both pages have a **Back to sign in** link to the login page.

### Update Encryption Words
You can rotate your encryption credentials at any time. This security feature ensures that your future emails are protected by fresh keys.

#### How to Update
Click the **Update Encryption Words** button.

![Update Encryption Words button](/img/tutorials/manage-account/update-encryption-words.png)

A window opens with two sections: **Key Name** and **File Encryption Words**. Fill in your new details and click **Save**. If you are unsure what a field is for, hover over or click the **?** icon next to its label for a short explanation.

![Update Encryption Words form](/img/tutorials/manage-account/update-encryption-words-form.png)

#### Understanding the Form Fields
If you are new to zero-knowledge encryption, here is exactly what these fields do:

1. **Key Name**
    Think of this as a public label for your secret words.

    * *What it does:* It helps you remember which set of words you are currently using. If you change your words over time, this label tells you which set to use when downloading a specific email.
    * *Rules:* Maximum 8 characters, letters and numbers only (e.g., `key2026` or `youguess`). It is not case-sensitive.
2. **File Encryption Words**
    These are your private master keys.

    * *What it does:* Our system uses these three words as the "ingredient" to mathematically build a lock for your emails.
    * *Our Privacy Promise:* We never store these words. They exist only in your memory or your password manager.
    * *Rules:* Each word must be 12 characters or fewer. You can use letters, numbers, punctuation and symbols in any language (such as `!@#$`, `é` or `密`). Emoji, spaces and full-width characters are not allowed. The words are case-sensitive: `Apple` is different from `apple`.

:::tip Entering non-ASCII characters
The encryption word fields are password fields, and some browsers don't let you type non-ASCII characters (such as `é` or `密`) into a password field. If you can't type a word, write it in another app, such as a text editor or your password manager, then copy and paste it into the field.
:::

:::important The "Future-Only" Rule
When you update your encryption words:

- **New emails:** All emails that arrive after the update are locked with your new words.
- **Old emails:** Emails already stored in your [history](/tutorials/manage-history) were locked with your previous words. To download them, you still need the words associated with the old `Key Name`.
:::

***

#### 🛠️ Technical Transparency
Curious about the math? For a full technical breakdown of how we use `Argon2id` and post-quantum `X-Wing` (ML-KEM-768 + X25519) to turn your three words into a zero-knowledge lock, visit our **[Data Encryption Protocol](/privacy/data-encryption-protocol)** page.

### Deleting Your Account

We believe that true data sovereignty includes the right to leave. If you decide to move on from Duotail, you can take your data with you and delete your account yourself.

#### 1. Download Email Configuration
Before deleting your account, we recommend exporting your routing logic.

* **Action:** Click the **"Download My Data"** button in your account settings.
* **Result:** You will receive a JSON file containing all your channel configurations, route permissions, and all existing contacts. This ensures you can recreate your routing logic on another platform if needed.

![Download Email Configuration](/img/tutorials/manage-account/download-data.png)

#### 2. Delete Account
Click **"Delete Account"**. This opens the **Delete Account** page.

![Delete Account](/img/tutorials/manage-account/delete-account.png)

On the **Delete Account** page:

1. Read the warnings at the top of the page. If you subscribed in the iPhone app, cancel that subscription at [apps.apple.com/account/subscriptions](https://apps.apple.com/account/subscriptions/) first: deleting your account doesn't cancel it.
2. Enter your **Username** and **Password**.
3. Tick **I understand this can't be undone**. The **Delete Account** button stays disabled until you do.
4. Click **Delete Account**.

![Delete Account Page](/img/tutorials/manage-account/delete-account-page.png)

When the deletion is complete, the page shows **Your account has been deleted.**, you are signed out, and we send a confirmation email to your primary email address if that address is confirmed. If an App Store subscription is still active, the page also reminds you to cancel it with Apple.

:::tip Deleting without signing in
You don't have to be signed in to delete your account. The **Delete Account** page is also available directly at `/delete-account` on the account site. It asks for your username and password, so you can use it even if you only remember your credentials.
:::

:::warning
* **Permanent:** Deletion is immediate and can't be undone. There is no grace period.
* **What is removed:** Your channels, routes, contacts and message history are removed, and every Duotail address of your account stops working at once.
* **Identifiers are released:** Your username and your email prefixes (such as `a_happy.rhino`) can afterwards be registered by someone else.
* **Paid plans:** If you have a paid subscription bought on the web or in the Android app, it is cancelled immediately as part of the deletion. Payments already made, including a renewal charged today, are not refunded. A subscription bought in the iPhone app can only be cancelled by you, with Apple: Apple keeps charging you until you cancel it.
* **Stored email files:** Encrypted email files you kept in your history are not readable without your encryption words, and are removed automatically 30 days after they were created.
:::

If something goes wrong during deletion, the page shows an error and nothing is lost. It is always safe to try again; if the problem continues, contact `support@duotail.com`.

## Subscription Management
![Subscription Section](/img/tutorials/manage-account/subscription-section.png)
This section provides details regarding your current service tier:

- **Plan:** Displays your current plan level (e.g., FREE or BASIC).
- **Renewal Date:** Displays the date your subscription is scheduled to renew. A renewal date is not applicable to the FREE plan.
- **Access Ends:** Shown instead of **Renewal Date** when your plan will not renew, for example after you cancel or when your plan came from a promotion code. Your paid features stay available until this date.

The button next to your plan depends on your current plan:

| Button | When it is shown | What it does |
|---|---|---|
| **Upgrade** | FREE plan, or a paid plan that has just ended | Opens our secure checkout (Stripe) to subscribe to the Basic plan |
| **Unsubscribe** | Paid plan bought on the website that renews automatically | Opens the billing portal, where you can cancel your subscription |
| **Manage Subscription** | Paid plan bought on the website that is already cancelled | Opens the billing portal, where you can review or resume your subscription |

**Upgrade** isn't shown while you already have the Basic plan, wherever it came from.

### Unsubscribe
Click **Unsubscribe** to open the billing portal and cancel your subscription. Your plan stays active until the end of the period you have already paid for, and the Account page then shows the **Access Ends** date. When that date is reached, we send you an email to say your subscription has ended.

A plan that came from a promotion code doesn't renew, so there is nothing to cancel and no button is shown. It ends on its **Access Ends** date.

### Subscriptions Bought in the Mobile Apps
A subscription bought in the Duotail app for iPhone or Android gives you the same plan as one bought on the website, but it is billed and managed by Apple or Google, not in our billing portal. On the Account page such a plan shows where it was bought, and a link to manage it in the store instead of the **Unsubscribe** button:

| Bought in | Note on the Account page | Link |
|---|---|---|
| [iPhone app](/mobile-apps/ios/account#subscription) | *Subscribed in the iPhone app with an Apple ID.* | **Manage your subscription in the App Store** |
| [Android app](/mobile-apps/android/account#subscription) | *Subscribed in the Android app with Google Play.* | **Manage your subscription in Google Play** |

To cancel, use that link (or your phone's subscription settings). Your plan stays active until the end of the period you have already paid for.

### Upgrade with a Promotion Code
If you have a promotion code, you can upgrade to the Basic plan without paying:

1. On your Dashboard, click **Promo Code** in the top menu bar. The link is shown on the FREE plan, and after a paid plan has ended.
2. Enter your code and click **Check code**. The window shows what the code grants, for example **Basic plan for 3 month(s)**.
3. Click **Confirm**.

Your account is upgraded straight away and we send you a confirmation email. A promotion plan does not renew; the Account page shows its **Access Ends** date. Each code can be used only once per account.

:::info Basic plan channel limits
A Basic plan includes up to **1 identity channel** and **3 alias channels**, including the alias channel you received when you registered. When you reach a limit, the **Add Inbox** window tells you which kind of channel you can still add.
:::

## Manage Emails
![Emails Section](/img/tutorials/manage-account/email-list.png)
You can link multiple email addresses to your Duotail account to use with various channels. All your emails will be listed under the **Emails** section. 

- **Primary Email:** Labeled with a green `primary` tag. This is your main contact address for account notifications.
- **Unverified Email:** Labled with a yellow `unverified` tag. This is an email address that has not yet been confirmed. Clicking the 'Verify Email' button will trigger a new confirmation email to be sent to that address.
- **Bounced Email:** Labeled with a red `Bounced` tag. The mail server of this address reported that the mailbox doesn't exist or is disabled, so the address was set back to unconfirmed. See [Bounced Email](#bounced-email).

### Add Email
Use the `Add Email` button to link a new email address to your account. Upon submission, the new email will appear in the Emails list with a yellow `unverified` tag.

The address must be a mailbox you own at another email provider. Duotail addresses (anything on `duotail.com`) can't be added, because mail forwarded to them would loop back into Duotail. If you try, the form shows: *Addresses on duotail.com can't be used as your email. Please use an email address from another provider.*

### Verify Email
For any unverified address, click `Verify Email` button to trigger a confirmation email. You must verify an email before it can be used for channel routing.

### Bounced Email
When an email we forward to one of your addresses comes back because the mailbox doesn't exist or is disabled, that address is set back to unconfirmed and shows a red `Bounced` tag: *Bounced: confirm again to resume delivery.* The Dashboard also shows a banner: *Mail to &lt;email&gt; bounced. New email to it is blocked until you confirm the address again.*

While an address is bounced:

- New email for any channel or route that delivers to it is not delivered. It appears in your [History](/tutorials/manage-history) as **Blocked**, with no copy kept.
- A **Quarantined** or **Saved** email for those channels and routes can't be sent: *Confirm &lt;email&gt; before releasing this message.*
- The person who wrote to you isn't told, and your real address is never shared with them.

Other bounces from your own mailbox, such as a full mailbox, an email that's too large, or a spam rejection, don't change the address. They're listed in History as **Bounced** only.

To resume delivery, do one of the following:

- **Confirm the address again.** Fix the mailbox with your email provider, then click `Verify Email` next to the address and follow the link in the confirmation email. New email is delivered again straight away, and the banner goes away.
- **Change the destination.** Set the channel or route to deliver to another confirmed address.

Emails blocked in the meantime can't be recovered.

### Change Primary Email
You can update your primary email address by clicking the `Make Primary` button located next to any non-primary email address.

Changing your primary email only changes where account notices are sent. Your channels and routes keep forwarding to the email they deliver to now, on every plan. To forward a channel or route to another address, change its [channel email](/tutorials/manage-route#update-default-channel-settings) or route recipient.