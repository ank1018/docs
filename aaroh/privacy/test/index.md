---
title: Aaroh test programme: privacy addendum
---

# Aaroh test programme: privacy addendum

**Version 1 · Effective 3 December 2026 · For invited testers using a build labelled "Test version · test server"**

This addendum adds to the Aaroh privacy notice. Where they differ, this addendum applies to test builds. Everything
in the main notice about data kept on your phone, Open Food Facts, Google ML Kit, crash reports and usage statistics
still applies.

## T1. What the test is

Aaroh is testing accounts and online features with a small group of invited adults. We'll tell you the end date at
least 2 weeks ahead. Only email addresses we invited can sign up. The test uses a separate **test server**. It isn't the full version of
Aaroh, and test data is never moved to the full version.

## T2. What the test server keeps, and why

| What | Why | When |
|---|---|---|
| Email address, name (a nickname is fine), and when you signed up and agreed to this notice | To run your test account, send sign-up and password-reset codes, and show that you agreed | When you sign up |
| Your password | To sign you in. It passes through our server to Amazon Cognito, which stores it in a form that can't be read back. We don't store it | When you sign up or sign in |
| Label corrections you choose to send: barcode, product facts, and the package photo | So we can check them and improve the shared product list | Only when you tap to send one |
| Technical logs: your IP address, the time, and the address the app requested (for a barcode lookup, that includes the barcode). Never your profile, diary, photos or health details | To keep the server working and stop misuse | Every request |
| A coded (hashed) list of invited email addresses | So only invited people can sign up | From your invite |

## T3. AI during the test

- This test build has no AI features: nothing is sent to an AI provider. Before we switch any on, we update
  this addendum, and the app tells you.

## T4. Who stores it, and where

| Provider | What it does for us | Where |
|---|---|---|
| Google Cloud (Google) | Runs the test server; keeps nightly backups and secrets | Mumbai, India. Technical logs may be stored outside India |
| Supabase (Supabase Pte. Ltd.) | The test database | Mumbai, India (on Amazon Web Services) |
| Amazon Web Services (Amazon Cognito) | Accounts, passwords, sign-up and reset emails | Mumbai, India |

Each works on our instructions under its data-processing terms. We don't sell your data or use it for ads.

## T5. How long it's kept

| Data | How long |
|---|---|
| Your account and everything in T2 | Until you delete your account, or until the test server is wiped, whichever comes first |
| Nightly backups | 14 days, then overwritten. All deleted at the wipe |
| Technical logs | 30 days |
| Product facts we approved from your corrections | They stay in Aaroh's product list without your name, because they're facts about a product, not about you |

**The wipe.** We'll tell you the end date at least 2 weeks ahead. Within 30 days after the test ends, we delete the
test database, its backups, the server, all test accounts and the invite list. We'll tell you when it's done. Our
providers then erase their own internal copies on their own schedules; Google, for example, says it finishes within
about 180 days. Your diary stays on your phone.

## T6. Your choices

- **Delete your account** at any time: Profile → Account → Delete account. This deletes your account and everything
  in T2 straight away, except backup copies, which are overwritten within 14 days. Your diary stays on your phone.
- **Or email** the Grievance Officer (main notice §9) from your account's email address. We delete it within 7 days.
- **Leave the test:** delete your account, then leave the test in Google Play or uninstall the test build.
- Your other rights are in §6 of the main notice.

## T7. Adults only

The test is for adults 18 and over. We invite only adults, and you confirm you're 18 or older before you sign up.
If we learn a tester is under 18, we delete their account.

## T8. Questions and complaints

Write to the Grievance Officer in §9 of the main notice. We acknowledge within 7 days and resolve within 30 days.

## T9. Deleting a test account

If you're in Aaroh's test programme and have a test account:
1. **In the app:** Profile → Account → **Delete account**, and confirm.
2. **Or by email:** write to [writetoankurs@gmail.com](mailto:writetoankurs@gmail.com) from the address you signed up with, with the subject "Delete my test
   account". We delete it within 7 days and reply to confirm.

This deletes your email, name, password and everything the test server holds about you. Backup copies are
overwritten within 14 days. Your diary on your phone isn't affected. To erase that too: Profile → Data and privacy →
**Delete all my data**.

The main Aaroh privacy notice is at <https://ank1018.github.io/docs/aaroh/privacy/>.
