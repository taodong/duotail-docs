---
sidebar_label: Getting Started
sidebar_position: 1
---

# Getting Started on iPhone

## Signing in

When you open the app for the first time, the **Login** screen appears.

![Login screen](/img/mobile-apps/ios/login.png)

1. Enter your **Username** and **Password**.
   Tap the eye button to show or hide the password.
2. Tap **Login**.

While the app signs you in, it shows "Authenticating...". Sometimes a short security check runs in
the background first. If the check needs you, a small window opens; follow its steps.

The password field is emptied after every attempt. If a field is empty, the app shows
"Please fill all the fields." and doesn't sign in.

![Login with an error](/img/mobile-apps/ios/login-error.png)

**Staying signed in.** The app keeps you signed in, even after you close it, until you log out
(see [Log out](/mobile-apps/ios/account#log-out)). If your session ends on the server, for example after a password change
on another device, the app returns to Login and says "Your session has ended. Please sign in
again."

**Reinstalling.** If you delete and reinstall the app, you start signed out.

## Creating an account

**Video:** [Create Your Account](https://www.youtube.com/watch?v=kdsG3xCOwhw)

On the Login screen, tap **New user? Register**. The button is hidden while Duotail isn't taking
new sign-ups.

![Register form, top](/img/mobile-apps/ios/register.png) ![Register form, bottom](/img/mobile-apps/ios/register-bottom.png)

Fill in every field:

| Field | Rule |
|---|---|
| **Name** | 5–60 characters. |
| **User Name** | 5–30 characters: lowercase letters, digits and dots. It can't start or end with a dot, or have two dots in a row. It becomes your main address, `a_<user name>@duotail.com`. |
| **Password** | 12–64 characters, with at least one uppercase letter, one lowercase letter, one digit and one special character such as `!@#$%^&*+-_`. |
| **Confirm Password** | The same password again. |
| **Key Name** | Up to 8 letters or digits. A label that helps you remember which encryption words you used. |
| **File Encryption Words** | Three words of up to 12 letters, digits, punctuation marks or symbols each, in any language. No emoji, spaces or full-width characters. They are case-sensitive. Turn on **Show words** to check what you typed. To type words in another language, such as Chinese or Arabic, turn on **Show words** first: while the words are hidden, iOS offers only keyboards for the Latin alphabet. **Write them down**: you need them to view or send your saved emails. |
| **Email** | Your own email address. Duotail sends a confirmation email to it. |

Then tap **Register**. By registering you agree to the Terms and Conditions; tap the link to read
them.

If a field is wrong, its message appears under it when you leave the field or tap Register. After
every attempt, the password, key name and encryption words are cleared for your safety; the other
fields stay.

**After registering**, the app shows "Thank you for registering!" with your new main address in
bold. A confirmation email is on its way to the email you entered. Open the link in it, then tap
**Login** to go back to the Login screen with your user name filled in, and sign in with your new
password.

![Thank you for registering](/img/mobile-apps/ios/register-success.png)

After the first sign-in, your inbox may need one more step. See [Inbox setup](/mobile-apps/ios/addresses#inbox-setup).

If registration is paused, the app says "Registration is temporarily unavailable" and shows an
email address you can write to.

## Finding your way around

After signing in you see **Home**. The bar at the bottom of the screen takes you everywhere:

| Button | Opens |
|---|---|
| **Address** | Your inboxes and email addresses ([Addresses](/mobile-apps/ios/addresses)) |
| **Allow** | Listening and allowing senders ([Allow Senders](/mobile-apps/ios/allow-senders)) |
| **Home** (big round button in the middle) | Your email records ([Home](/mobile-apps/ios/home)) |
| **Contact** | Your contacts ([Contacts](/mobile-apps/ios/contacts)) |
| **Me** | Your account ([Your Account](/mobile-apps/ios/account)) |

Tips:

- **Allow** and **Contact** are dimmed until you have at least one inbox that is ready to receive
  mail. Address, Home and Me always work.
- Tapping the button of the screen you're already on takes you back to that screen's start.
- Each screen keeps what you typed while you visit other screens.
- **Pull down** on any list to refresh it.
- Tasks such as editing or adding something open in a sheet with **Cancel** and **Save** at the
  top. Cancel closes it without changes.
- An orange "Mobile sign-in is unavailable." banner at the top means the server is temporarily
  limiting mobile sign-in. You stay signed in, and the banner disappears when it's fixed.
