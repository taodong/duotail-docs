---
sidebar_label: Home
sidebar_position: 2
---

# Home on Android: Your Email Records

Home shows the last 30 days of available records, newest first. Scroll down to load older records.
Each row gives the subject, time or date, sender, recipient, and a status icon. Tap the row for the
written **Status**, full **From** and **To**, **Delivered to** when available, and **Received** date.
Tap the row again to close it.

![Android Home showing email record statuses and the bottom navigation](/img/mobile-apps/android/home.png)

## Record statuses

| Status | Meaning |
|---|---|
| **Blocked** | Duotail stopped the email. |
| **Saved** | Duotail kept the email for you to view or send on. |
| **Sent** | Duotail delivered the email or sent your reply. |
| **Sent (not saved)** | Duotail recorded delivery at the **Log only** level. There is no file to view or delete. |
| **Failed** | Delivery failed. |
| **Bounced** | The receiving server returned the email. |
| **Suppressed** | Duotail skipped delivery because the address had bounced before. |
| **Release failed** | An attempt to send a saved email failed. |
| **Releasing** | Duotail is processing a request to send a saved email. |
| **Quarantined** | The email failed a permission check and Duotail kept it at the **Save** quarantine level. |
| **Send Pending** | An outgoing email needs attention before it can be sent. |
| **Deleted** | Duotail removed the email file and kept its record. |
| **Other** | The result falls outside the other status labels. |

## Viewing, sending, or deleting a record

**Videos:** [Release a Quarantined Email](https://www.youtube.com/watch?v=5D6KxV6mEA8) · [Safely View and Delete a Suspicious Email](https://www.youtube.com/watch?v=JSgo6Cd9JuY)

Tap a record to see the actions available for it.

- **View** opens saved, quarantined, archived sent, or pending email. The viewer shows the message
  and attachment count. It blocks remote content and opens supported links in another app.
- **Send** queues an eligible saved or quarantined email for delivery. For pending outgoing email,
  follow [Sending a pending email](#sending-a-pending-email).
- **Delete** removes an eligible email file after confirmation. The record stays as **Deleted**.

For **View** or **Send** on an encrypted email, enter its three encryption words when prompted. The
prompt gives the **Key Name** those words were saved under. If you have changed your encryption words
since the email arrived, enter the words that belong to that key.

## Filtering records

Tap the filter icon at the top of Home. Choose an **Inbox**, an **Email address** within that inbox,
or a **Status**, then tap **Apply**. The inbox and address lists include those with activity in the
last 30 days. The **Sent** filter includes **Sent (not saved)**. Tap **Clear** above the records or
**Clear Filters** in the filter form to start over. Filters last for the signed-in session.

![Android Filter form with Inbox, Email address, Status, and Apply](/img/mobile-apps/android/home-filter.png)

## Actions and inbox setup

Tap the bell to open **Actions**. It calls attention to inboxes with setup steps and, on plans that
support sending, emails under **Send Pending**. You can open **Actions** even when nothing needs
attention. See [Inbox setup](/mobile-apps/android/addresses#inbox-setup) for the setup steps.

![Android Actions screen with nothing under Send Pending that needs attention](/img/mobile-apps/android/home-actions.png)

If your plan leaves out sending or keeping quarantined emails, **Actions** may list those features
under **Turn on more features**. Tap **Upgrade** to see the [plans](/mobile-apps/android/account#subscription). Home may show the
same list once after you sign in. Tap **Not Now** to close it.

If Home says **No emails yet**, use **New Address** or **Allow Incoming Email** to prepare for the
mail you expect. When no inbox is ready, Home can take you to **Actions** to finish setup or to the
**Address** tab to get started.

## Sending a pending email

**Video:** [Send an Email Through Duotail](https://www.youtube.com/watch?v=9L_HfpJ8DqQ)

1. Tap **Send** on a **Send Pending** email in **Actions** or on its expanded Home record. If you
   have reached your monthly sending limit, the email stays pending.
2. If **Create Contacts** opens, check **Send from**, the address your new contacts will see. If it
   is empty, choose an address from the list, which is grouped by inbox. Fill in a **Name** of 5–30
   characters and the **Contact Email** for each missing contact. Add **Notes** if you want, then tap
   **Create**. The app keeps contacts it has already created if you need to retry the rest.
3. Enter the email's encryption words if prompted. The prompt names the key they belong to. Check Home for its delivery status after Duotail
   starts processing it.

If recipients are already linked to different sending inboxes or addresses, the app shows the
conflicting contacts and the email stays pending.
