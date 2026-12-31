---
sidebar_label: Home
sidebar_position: 2
---

# Home on iPhone: Your Email Records

Home lists every email Duotail handled for you in the last 30 days, newest first. More records load
as you scroll.

![Home](/img/mobile-apps/ios/home.png)

Each record shows a **status icon**, the **subject**, the date, **From** (the sender) and **To**
(your Duotail address).

## Status icons

| Icon | Status | Meaning |
|---|---|---|
| Red hand | **Blocked** | Duotail stopped this email. |
| Blue box | **Saved** | The email is kept in Duotail and wasn't delivered yet. You can view it or send it on. |
| Green paper plane | **Sent** | The email was delivered (or your reply went out). |
| Green paper plane | **Sent (not saved)** | The email was delivered, and no copy was kept, because the address's or inbox's Delivered email record is Log only. It can't be viewed or deleted. |
| Orange triangle | **Failed** | Delivery failed. |
| Orange arrow | **Bounced** | The receiving server returned the email. |
| Gray circle with a line | **Suppressed** | Not sent, because the address had bounced before. |
| Red circle arrow | **Release failed** | Sending a saved email failed. |
| Blue clock | **Releasing** | A saved email is being sent right now. |
| Orange shield | **Quarantined** | The email failed an address's permission check and was kept, because the address's quarantine level is Save. You can view it, send it on, or delete it. |
| Orange person with "?" | **Send Pending** | An email you wrote is waiting for its contacts to be created (plans that can send). |
| Gray trash | **Deleted** | The email file was deleted; the record stays. |
| Gray question mark | **Other** | Any other result. |

## Record details and actions

**Videos:** [Release a Quarantined Email](https://www.youtube.com/watch?v=kkNFQL9FwH0) · [Safely View and Delete a Suspicious Email](https://www.youtube.com/watch?v=7UmXoXAw7oc)

Tap a record to open it. Tap it again, or another record, to close it.

![An opened record](/img/mobile-apps/ios/home-record-expanded.png)

The opened record shows the full **From**, **To**, **Delivered to** (your real address, when known),
**Status** and **Received** date, and the actions that fit its status:

- **View** (Saved, Quarantined, Sent, Send Pending): shows the email's subject, sender, recipient, date,
  number of attachments, and text. If the email is encrypted, the app first asks for three
  **Encryption words**. It shows the **Key Name** they belong to, so if you've changed your words
  since, you know which ones to enter. For your safety, pictures from the internet aren't loaded, and links open
  in Safari.

  ![Encryption words](/img/mobile-apps/ios/home-encryption-words.png) ![Viewing an email](/img/mobile-apps/ios/home-view-email.png)

- **Send** (Saved, Quarantined): sends the saved email on to you. It may ask for the encryption
  words of the key it names. The record changes to **Releasing**, and the app says "The message has been queued for release."
- **Delete** (most statuses): deletes the email file after you confirm "Delete this email? This
  can't be undone." The record stays in the list as **Deleted**.

## Filtering records

Tap the **Filter** button (three lines in a circle) at the top.

![Filter](/img/mobile-apps/ios/home-filter.png)

- **Inbox** — show only one inbox's records.
- **Email address** — after choosing an inbox, show only one of its addresses.
- **Status** — Blocked, Saved, Quarantined, Failed, Sent, Bounced, Suppressed, Release failed, Send Pending or
  Other. **Sent** includes **Sent (not saved)**.

Only inboxes and addresses with activity in the last 30 days are listed. Tap **Apply**. While a
filter is on, a line above the list shows it, with a **Clear** button. **Clear Filters** in the
filter sheet removes every filter. Filters last until you sign out.

## The action bell and the Actions screen

The **bell** at the top right lights up when something needs you:

- an inbox needs a setup step, or
- (plans that can send) an email you wrote is **Send Pending**.

When nothing is waiting, the bell is gray. Tap it any time to open **Actions**.

![Actions, nothing to do](/img/mobile-apps/ios/home-actions.png)

Actions lists:

- **Inbox setup needed** — the inboxes that aren't ready, with the same steps as on the Address tab
  (see [Inbox setup](/mobile-apps/ios/addresses#inbox-setup)).
- **Send Pending** (plans that can send) — emails you wrote that are waiting, each with **Send**, **View**
  and **Delete**.

When both lists are empty, it says "Nothing needs your attention."

On a plan that can't send email or keep emails that fail a permission check, the last item on
Actions, **Turn on more features**, lists what's off, with **Upgrade**, which opens the plans you
can subscribe to (see [Subscribing in the app](/mobile-apps/ios/account#subscribing-in-the-app)). It's only information: it
doesn't light up the bell. The same list is shown once when you sign in, with **Upgrade** and
**Not Now**.

![Actions with an inbox to set up](/img/mobile-apps/ios/home-actions-setup.png) ![The notice at sign-in](/img/mobile-apps/ios/home-upgrade-notice.png)

## Sending a pending email

**Video:** [Send an Email Through Duotail](https://www.youtube.com/watch?v=Iq-vVamd0-0)

An email you send to a new person through Duotail waits as **Send Pending** until that person is
a contact. Tap **Send** on it:

1. If you've reached your monthly limit of first-contact emails, the app tells you, and the email
   stays pending until the limit resets next month.
2. If some recipients aren't contacts yet, a **Create Contacts** form opens with one section per
   missing contact ("This email needs 2 new contacts."). In **Send from**, choose the address the
   email is sent from (sometimes it's already fixed), then enter each contact's **Name**
   (5–30 characters), **Contact email** and optional **Notes**. Tap **Create**. Contacts are
   created one by one ("Creating 1 of 2…"); if one fails, the others are kept and you can tap
   **Create** again for the rest.
3. If the email is encrypted, enter the encryption words of the key the app names.
4. The email is sent. The app says "This message is being processed. Check Home for its current
   status."

If the recipients belong to different inboxes or addresses, the email can't be sent, and the app
lists which contact belongs where.

If you sent the email to an address that isn't valid, such as `2_wrong_format@duotail.com`, no contact
can be created for it, and the email can't be sent. The app shows the address and the rule it breaks:
after `2_`, use 5–30 characters: letters a–z, numbers and dots, with no dot first or last and no two dots
in a row. Delete the email, then send a new one to a valid address.

## When Home has help for you

- **"No emails yet"** — you have an inbox, but nothing has arrived yet. Tap **New Address** to
  create an address for the sender you expect, or **Allow Incoming Email** to let them in on an
  address you have.

  ![No emails yet](/img/mobile-apps/ios/home-no-emails-yet.png)

- **"No inbox is available. Complete the items in Actions to set one up."** — tap
  **Open Actions** and finish the setup step listed there.
- **"No inbox is available. Create an email address on the Address tab to get one."** — tap
  **Go to Address Tab**.

Home reloads when you tap the Home button, when you pull down, and when you change a filter.
