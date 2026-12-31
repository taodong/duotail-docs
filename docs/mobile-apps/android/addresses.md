---
sidebar_label: Addresses
sidebar_position: 3
---

# Inboxes and Email Addresses on Android

**Email Addresses** groups your addresses by inbox. The inbox card shows where the inbox delivers
and what Duotail keeps after delivery. An address row shows its description, status, purpose,
delivered email record, and quarantine level. If you have an identity inbox, it comes before your
other inboxes.

![Android Email Addresses screen with search, Create Email Address, inbox cards, and an address row](/img/mobile-apps/android/address.png)

Use **Search addresses or inboxes** to search by inbox label, email address, or address description.
A matching inbox shows all its addresses. A matching address shows under its inbox.

Tap **⋮** on an address row or touch and hold the row to open its menu. Choose **Copy address**,
**Edit**, **Permissions**, or **Delete**. A tap on the row opens editing. In a left-to-right layout,
swipe right to copy or swipe left to open the delete confirmation.

![Android address row menu showing Copy address, Edit, Permissions, and Delete](/img/mobile-apps/android/address-menu.png)

## Creating an email address

**Videos:** [Create an Email Address for Newsletters](https://www.youtube.com/watch?v=M1LC3_jEYxk) · [Let Each New Sender Write Once](https://www.youtube.com/watch?v=_qkJQppN66k)

Tap **Create Email Address** or **+** → **New Email Address**. You need a ready inbox and a
verified recipient.

1. Choose **Your inbox**. If only one inbox is available, it is selected for you.
2. Under **Choose a name**, enter 1–20 lowercase letters, digits, or dots. The name must start and
   end with a letter or digit and be available in the selected inbox. Check the full address the app
   shows you.
3. If you have more than one verified email, choose where Duotail should deliver incoming mail.
4. Choose **Permission Enforced** or **Cold Reach Allowed**. Enter a brief description of up to
   30 characters. For Permission Enforced, you can add an expected sender name of up to
   20 characters.
5. Set [Delivered email record](#delivered-email-record) and [Quarantine level](#quarantine-level).
   When a slider is shown, move it to a stop and read the level name and description.
6. Tap **Review**, check the address and what it lets through, then tap **Create**. Use **Copy**
   in the confirmation if you want to share the new address.

![Android New Email Address form with purpose choices and retention settings](/img/mobile-apps/android/address-create.png)

## Editing or deleting an email address

Tap an address or choose **Edit** from its menu. Change its **Description**, verified **Recipient**,
**Status**, **Delivered email record**, or **Quarantine level**, then tap **Save**. For a
Permission Enforced address, you can edit the expected sender before the address has allowed
senders. The address and purpose are fixed when you create it.

- **On** lets incoming email follow the rules for that address.
- **Allowed senders only** limits a Cold Reach Allowed address to senders you explicitly allowed.
- **Off** turns off incoming email for that address.

To remove an address, choose **Delete** and confirm. New mail to it and replies routed through it
will stop reaching their destinations. Existing history is kept.

## Delivered email record

**Video:** [Choose What Duotail Keeps After Delivery](https://www.youtube.com/watch?v=9cOrLgBYdYA)

This setting controls what Duotail keeps after it delivers an incoming email. Set it separately on
each address. The setting in **Inbox Settings** applies to mail sent directly to the inbox address.

| Level | What Duotail keeps |
|---|---|
| **Default (Archive)** | Uses the default, **Archive**. |
| **Archive** | Keeps the email and records it as **Sent**, so you can view it. |
| **Log only** | Records delivery as **Sent (not saved)**. The email file is discarded. |
| **No trace** | Keeps neither the email file nor a delivery record. If the receiving inbox rejects the email, Duotail has no copy to recover. |

Replies you send are recorded at every level. An independent [quarantine setting](#quarantine-level)
controls what happens when an incoming email fails an address's permission check.

## Quarantine level

**Video:** [Choose What Happens to Blocked Emails](https://www.youtube.com/watch?v=2pIwzsEF--A)

| Level | What happens when a sender fails the address's permission check |
|---|---|
| **Plan default** | Follows the quarantine level included in your plan. |
| **Save** | Keeps the email as **Quarantined** in Home, where you can view it or send it on. Available on eligible plans. |
| **Log** | Discards the email and adds a **Blocked** record to Home. |
| **Reject** | Discards the email without adding a record. |

The app explains when your plan limits a choice. If your plan changes and the stored level is no
longer available, the address uses the plan level. The app updates the stored choice the next time
you save the address.

## Permissions — allowed and blocked senders

**Videos:** [Mute and Unmute a Sender](https://www.youtube.com/watch?v=XOZTxAGDUag) · [Organize Your Allowed Senders](https://www.youtube.com/watch?v=ZxIkTTIBnio)

Open an address row's **⋮** menu and tap **Permissions**. Tap a group to expand it. Its checkbox
turns the whole group on or off. A dash indicates a mix of on and off. Each sender has its own
switch. A globe identifies a domain, and an envelope identifies an email address.

![Android Permissions screen with a group expanded to show sender switches, drag handles, and menus](/img/mobile-apps/android/permissions.png)

- Use a group's **⋮** menu to **Rename** or **Delete** it.
- Use a sender's **⋮** menu or touch and hold its value for **Edit** or **Delete**. In a
  left-to-right layout, swiping right edits and swiping left opens a delete confirmation.
- Tap **Allow a Sender** to add a domain or email of up to 50 characters. You can enter a group name
  of up to 20 characters.

**Move or merge senders.** Touch and hold a group's name or sender count, then drag it onto another
group to move all its senders. To move just one sender, expand its group, touch and hold its drag
handle, and drag it onto the destination group. If the sender can become a group of its own, a
**Drop here to make a new permission** target appears at the top during the drag.

You can also use **⋮** → **Merge Into…** on a group or **⋮** → **Move To…** on a sender. Tapping the
sender's drag handle opens **Move To…** too. Choose **New Permission** when available to make a group
named after the sender. Confirm the change. Moving a sender preserves its on or off setting.

On Cold Reach Allowed addresses, **Blocked senders** lists senders that already used their one email.
Use **Search blocked senders** if the list is long. Tap the minus button beside a sender to unblock
them and let them write once more.

Tap **Save** to apply permissions changes. If you go back or tap any button in the bottom bar with
unsaved changes, the app asks whether to discard them. Tap **Cancel** to stay and keep editing.

## Inbox settings

Tap **Manage** on the inbox card.

| Setting | What it controls |
|---|---|
| **Inbox label** | The inbox name shown in the app, 1–30 characters. |
| **From name** | The name people see when you send or reply from this inbox. Enter 1–60 characters before you can save inbox settings. |
| **Default recipient** | Where Duotail delivers mail unless a specific address uses a different recipient. |
| **Delivered email record** | What Duotail keeps after delivering mail sent to the inbox's own address. |

## Adding an inbox

**Video:** [Add an Inbox](https://www.youtube.com/watch?v=936WCtPyVM0)

Tap **+** → **Add Inbox** when your account has room for another inbox and you have a verified
recipient. Under **Delivers to**, choose your verified email. Enter an **Inbox name** of 5–30
lowercase letters, digits, or dots, with dots between letters or digits. If your account offers
**Identity inbox**, enable it to create that type of inbox. An identity inbox name must contain a
dot. Tap **Add Inbox**, then complete the setup step that appears at the top of the Address tab.

## Inbox setup

Look for **Inbox setup needed** on the Address tab or **Inboxes that need setup** in Actions.

| What you see | What to do |
|---|---|
| Duotail asks you to verify an email. | Open the confirmation link Duotail sent to that email. Tap **Resend email** if you need another copy. |
| The inbox needs one more step. | Tap **Set Up Inbox**. |
| The inbox is waiting to be turned on. | Wait for Duotail to finish and pull down to refresh the list. |
