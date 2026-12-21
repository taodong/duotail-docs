---
sidebar_label: Manage History
sidebar_position: 6
---

# Manage History

## Summary
The **History Page** is the centralized hub where all emails processed through your channels and routes are collected. This area allows you to review records and recalibrate your route configurations based on actual traffic. Open it with **History** in the top menu bar.

![Email History](/img/tutorials/manage-history/history.png)

All email records from the past 30 days are directly accessible here.

:::important Privacy & Security Note
**Your data is cryptographically isolated.** Your stored emails are encrypted with a key that only your secret words can rebuild, and we never store those words or the key itself. When you view or download an email, the key is rebuilt from the words you enter and held only in our system's memory: it is kept for at most a few minutes, so that opening several emails stays fast, and is never written to storage. Without your words, your stored messages cannot be opened by anyone, including Duotail administrators. See our [Encryption Protocol](/privacy/data-encryption-protocol) for details.
:::

## Filters
Use the filters above the table to narrow the list:

- **Channel:** Show only emails of one channel.
- **Route:** Show only emails of one route of the selected channel.
- **Status:** Show only emails with one status, such as **Quarantined** or **Blocked**.

Click **Apply** to filter the table and **Clear** to show everything again. Only channels and routes with activity in the last 30 days are listed.

## The History Table
The central component of this page is the **History Table**, which lists every email sent or received by your account over the last 30 days. Each row contains the following details:

- **Subject:** The subject line of the email.
- **From:** The sender's email address.
- **To:** The address the email was sent to.
- **Delivered To:** The address the email was finally delivered to, such as your own inbox for an incoming email or your contact's real address for an outgoing one.
- **Date:** The date and time the email was processed by our system.
- **Status:** The current processing status (see below).
- **Actions:** The tools available for the record: `View`, `Send`, `Download` and `Delete`.

:::tip Pro Tip
If a field is too long to fit in the table, only the beginning will be displayed. Simply hover your mouse over the field to reveal the full value.
:::

### Email Processing Statuses
Each record shows one of the following statuses:

| Status | Meaning |
|---|---|
| **Sent** | The email was delivered: an incoming email reached your inbox, or an email you sent or replied to reached its recipient. |
| **Sent (not saved)** | An incoming email reached your inbox, and its route or channel's [delivered email record](/tutorials/manage-route#delivered-email-record) is **Log only**, so no copy was kept. |
| **Quarantined** | The sender didn't have permission on the route, and the route's [quarantine level](/tutorials/manage-route#quarantine-level) is **Save**, so the email was securely stored for your review instead of delivered (paid plans). |
| **Saved** | The email was not delivered to your inbox but has been securely stored for your review. Emails quarantined before version 0.8.0, and copies of automatic replies kept for your records, show this status. |
| **Blocked** | The email was intercepted and deleted based on your configuration rules, such as a route whose quarantine level is **Log**, or because the address it would be delivered to [bounced](/tutorials/manage-account#bounced-email) and isn't confirmed again yet. A new email you wrote to a `2_` address while your plan can't [send new emails](/tutorials/quick-start#3-send-email-paid-feature) is also listed as **Blocked**. No copy is kept. |
| **Send Pending** | An email you wrote to a new `2_` address is waiting for you to create the contact. See [Send First, Add the Contact Later](/tutorials/quick-start#option-b-send-first-add-the-contact-later). |
| **Releasing** | You asked us to send a **Quarantined** or **Saved** email to your inbox and it is on its way. |
| **Release failed** | A **Quarantined** or **Saved** email could not be sent to your inbox. |
| **Bounced** | A mail server refused an email: either the recipient of an email you sent (you also receive a notice by email), or your own mailbox when we forwarded an email to it. |
| **Suppressed** | The email was not sent because the recipient address bounced before. No copy is kept. |
| **Failed** | The email could not be delivered. |
| **Other** | The system could not process the record, for example because of corrupted email content. |

### Available Actions
The buttons in the **Actions** column depend on the status of the record:

| Status | View | Send | Download | Delete |
|---|---|---|---|---|
| Quarantined, Saved | ✓ | ✓ | ✓ | ✓ |
| Sent, Send Pending | ✓ | – | ✓ | ✓ |
| Releasing | – | – | ✓ | – |
| Bounced, Release failed, Failed | – | – | ✓ | ✓ |
| Blocked, Suppressed, Sent (not saved) | – | – | – | – |

**Blocked**, **Suppressed** and **Sent (not saved)** records have no stored email file, so they have no actions. They are listed only so you can see what happened. An **Other** record offers `Download` and `Delete` when the original file could be stored for manual review, and no actions when it could not.

### View Email
Click `View` to read the email in your browser. If the email is encrypted, you are first asked for your three encryption words. Before the email is shown, images and anything that could track you or run code are removed.

### Send a Quarantined or Saved Email
If you decide you want a **Quarantined** or **Saved** email after all, click `Send` to deliver it to your inbox. Its status changes to **Releasing** while it is on its way.

The inbox must be a confirmed address. If it [bounced](/tutorials/manage-account#bounced-email), confirm it again first.

### Download Email
Click `Download` to retrieve the message in .eml format, which is compatible with almost all local mail clients (such as Outlook, Apple Mail, or Thunderbird).

The download process depends on whether the record is encrypted:

1. **Encrypted Messages**  
If the email was secured using your encryption settings, a window will appear prompting you for your three secret words.   
The Challenge: The window title will display the Key Name (e.g., Encryption Words For: bff) so you know exactly which set of words to provide.   
The Result: Once you enter the correct words and click Download, our system reconstructs the decryption key in memory, unlocks the file, and begins the download immediately.
![download-challenge](/img/tutorials/manage-history/download-decryption-form.png)

If the email was locked with a key created before version 0.8.0, it can't be opened, and you see *Failed to load email, your key has been retired.* See [Keys from before version 0.8.0](/tutorials/manage-account#update-encryption-words).

2. **Legacy or Unprotected Records**  
If an email record was not protected by an encryption key (for example, older legacy records or specific system notifications), the file will begin downloading to your computer immediately after the Download button is clicked, without a password prompt.

### Delete Email
Click `Delete` to delete the stored email file permanently; no recovery is possible after this action.

## Storage Policy
We store processed emails as a safeguard in case of system delivery issues.

What happens to an email that does not meet a route's rules depends on the route's [quarantine level](/tutorials/manage-route#quarantine-level):

- **Free Plan:** By default such emails are **Blocked** to reduce operational costs. You can set a route to **Reject** to leave no record at all.
- **Paid Plans:** By default such emails are **Quarantined**, allowing you to review them later. You can set a route to **Log** or **Reject** instead.

An email rejected by a route's quarantine level is deleted without a record, so it does not appear in the history.

What Duotail keeps after it delivers an email to your inbox depends on the route or channel's [delivered email record](/tutorials/manage-route#delivered-email-record). An email delivered with **No trace** does not appear in the history, and if your inbox rejects it, it's lost without notice.
