---
layout: default
title: Privacy Policy – ArtBoard Puzzle
permalink: /privacy/
---

# Privacy Policy

**App:** ArtBoard Puzzle (Android package `com.beyapps.pictureblockspuzzle`)
**Developer:** Slimane Nacer Bey, an individual developer ("I", "me", "my")
**Contact:** nacer.bey7@gmail.com
**Effective date:** 18/12/2026

This Privacy Policy explains what information ArtBoard Puzzle (the "App") collects, why it is collected, who it is shared with, and the choices you have. It applies to the App on Google Play and any other store where I publish it.

The short version:

- You can play without creating an account. Your progress is stored on your device.
- After a few levels, the App creates an anonymous cloud backup of your progress. If you choose, you can link it to your Google account.
- The App shows ads through Google AdMob, sells an optional Premium upgrade through Google Play, and uses Firebase to measure usage and crashes.
- I do not sell your personal information, and I do not use your location, contacts, camera, microphone or photos.

---

## 1. Information the App collects

### 1.1 Information stored only on your device

The following stays on your phone and is not sent to me unless it is part of the cloud backup described in 1.2:

- Game progress (levels played, stars, best times, attempts)
- Lives, hints, daily gift streak and ad-frequency counters
- Settings (sound, music, vibration, language, notification choice)
- Downloaded level pictures and a cached copy of your Premium status

### 1.2 Cloud backup account (Supabase)

Once you reach about level 3, the App creates an **anonymous account** so your progress can be backed up and restored. This account has no name or email. It contains:

- A random user ID
- Your App language
- Your progress per level (stars, best time, number of attempts, completion date)
- Totals derived from that progress (total stars, levels completed, highest level), your stars earned this week, and the dates those star counts last changed
- A **randomly generated nickname** (for example "Cozy Fox 482")
- Whether you have Premium and when it expires
- Account creation, last update and last sign-in dates

**Leaderboard.** Your random nickname, stars (this week and all time) and rank are visible to other players on the in-app leaderboard. Your email, Google name, picture and user ID are never shown there. Deleting your account removes you from the leaderboard.

**If you sign in with Google**, Google shares your **email address, name and profile picture** with the App (the `email` and `profile` permissions). They are stored with your account so you can restore your progress on another device. I never receive your Google password.

The backup service is [Supabase](https://supabase.com). Like any web server, it also processes your **IP address** and basic request data when the App connects (for syncing, downloading level pictures and loading game settings).

### 1.3 Analytics and crash reports (Google Firebase)

The App uses **Firebase Analytics** and **Firebase Crashlytics** to understand how the game is played and to fix bugs. They collect:

- **Gameplay events**, such as starting, finishing or failing a level, using a hint, claiming a daily gift, opening the Premium screen, changing language, and whether you allowed notifications
- **Screen views** (home, level, settings)
- **Coarse properties**: Premium yes/no, App language, and a level range (for example "21–60")
- **Device and app information**: device model, operating system version, App version, approximate country (derived from your IP address), and an app-instance identifier
- **Crash reports**: stack traces, device state at the time of the crash, and short technical log messages
- **Your account's random user ID**, if you have a cloud backup account, so a crash or support request can be matched to your game data

Firebase may also receive ad-impression and purchase events from AdMob and RevenueCat (see below).

### 1.4 Advertising (Google AdMob)

The free version of the App shows banner, interstitial, rewarded-video and native ads served by **Google AdMob**. To serve and measure ads, AdMob and its partners may collect:

- Your device's **Advertising ID**
- IP address, device and app information
- Ad interactions (impressions, clicks, rewards earned)

Depending on where you live and on the consent choices you make (see section 5), ads may be **personalised** (based on your interests) or **non-personalised** (based only on context, such as the App itself). Ads are limited to a **PG** content rating.

How Google uses this data: [How Google uses information from sites or apps that use its services](https://policies.google.com/technologies/partner-sites).

### 1.5 Purchases (Google Play and RevenueCat)

If you buy Premium (monthly, yearly or lifetime), **payment is handled entirely by Google Play**. I never see your card or payment details.

I use **[RevenueCat](https://www.revenuecat.com)** to verify purchases and keep your Premium status in sync across devices. RevenueCat receives your account's random user ID, the product purchased, the purchase token and transaction details, the dates, your country/store and your device information. A record of purchase events is also stored in my Supabase database.

### 1.6 App updates (Expo)

The App can download small updates through **Expo (EAS Update)**. When it checks for updates, Expo processes your IP address and technical information such as the platform and App version. No gameplay or account data is sent.

### 1.7 Notifications

If you allow them, the App schedules **local** notifications on your device (for example "your lives are full" and a daily reminder). These are created on your phone; no push token or notification data is sent to me or to any server.

### 1.8 What the App does NOT collect

The App does not access your precise or approximate **location** (GPS), contacts, photos, camera, microphone, calendar, SMS or files. It does not ask for your real name, phone number or address, and it has no chat or user-generated content.

---

## 2. Why I use your information (and legal bases)

| Purpose                                          | Data                             | Legal basis (EU/UK GDPR)                                                                   |
| ------------------------------------------------ | -------------------------------- | ------------------------------------------------------------------------------------------ |
| Run the game and save progress                   | Device-stored data, cloud backup | Performance of a contract (providing the App you asked for)                                |
| Show the leaderboard                             | Random nickname, stars, rank     | Legitimate interests (a fun, competitive game)                                           |
| Restore progress across devices (Google sign-in) | Email, name, picture, progress   | Performance of a contract                                                                  |
| Deliver and verify Premium purchases             | Purchase data, user ID           | Performance of a contract; legal obligations (tax, accounting)                             |
| Fix crashes and keep the App secure              | Crash reports, technical data    | Legitimate interests (a working, secure App)                                               |
| Understand gameplay and improve levels           | Analytics events                 | Legitimate interests, or consent where the law requires it                                 |
| Show ads that keep the App free                  | Advertising ID, ad data          | Consent for personalised ads where required; legitimate interests for non-personalised ads |
| Respond to support and privacy requests          | Your messages and email          | Legitimate interests; legal obligations                                                    |

---

## 3. Who I share information with

I share information only with the service providers that make the App work. Each one processes data under its own privacy policy and terms:

| Provider                                 | Role                               | Privacy policy                                                                     |
| ---------------------------------------- | ---------------------------------- | ---------------------------------------------------------------------------------- |
| Google Firebase (Analytics, Crashlytics) | Analytics and crash reports        | [firebase.google.com/support/privacy](https://firebase.google.com/support/privacy) |
| Google AdMob                             | Advertising                        | [policies.google.com/privacy](https://policies.google.com/privacy)                 |
| Google Sign-In                           | Optional login                     | [policies.google.com/privacy](https://policies.google.com/privacy)                 |
| Google Play                              | App distribution and payments      | [policies.google.com/privacy](https://policies.google.com/privacy)                 |
| Supabase                                 | Database, account and file hosting | [supabase.com/privacy](https://supabase.com/privacy)                               |
| RevenueCat                               | Purchase verification              | [revenuecat.com/privacy](https://www.revenuecat.com/privacy)                       |
| Expo (650 Industries)                    | App update delivery                | [expo.dev/privacy](https://expo.dev/privacy)                                       |

I may also disclose information if required by law, to protect the rights or safety of users or others, or as part of a transfer of the App to a new owner (who would remain bound by this policy).

**I do not sell your personal information** and I do not share it for money. Under some US state laws, showing personalised ads can count as "sharing" or "targeted advertising"; you can opt out as described in section 5.

---

## 4. How long I keep information

| Data                                                 | Retention                                                                                                 |
| ---------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| Progress on your device                              | Until you uninstall the App or clear its data                                                             |
| Anonymous backup account                             | Deleted automatically after **60 days without use**, or when you delete it                                |
| Google-linked backup account                         | Until you delete your account (section 6)                                                                 |
| Firebase Analytics                                   | Kept for up to 14 months, then deleted by Google (as set in my Firebase settings)                   |
| Crashlytics reports                                  | About 90 days                                                                                             |
| Purchase records (RevenueCat, Supabase, Google Play) | As long as needed to provide Premium, and afterwards as required for tax, accounting and fraud prevention |
| Support emails                                       | As long as needed to resolve your request, then up to 2 years                                             |

AdMob data is kept according to Google's own retention policies.

---

## 5. Your choices

- **Ad consent (EEA, UK, Switzerland and some US states):** the App shows a consent message from Google on first launch. You can change your choice at any time in **Settings → Ad privacy choices** (shown where it applies).
- **Advertising ID:** on Android you can reset or delete your Advertising ID, or opt out of personalised ads, in your phone's **Settings → Privacy → Ads** (or Google → Ads).
- **Remove ads:** Premium removes all ads.
- **Notifications:** you can turn them off at any time in your phone's settings.
- **Google sign-in:** optional. You can sign out in Settings and keep playing as a guest. You can also remove the App's access from your Google Account at [myaccount.google.com/permissions](https://myaccount.google.com/permissions).
- **Play without a cloud backup:** play offline. No backup account is created without an internet connection.

---

## 6. Deleting your account and data {#delete-account}

**Inside the App:** if you signed in with Google, open **Settings → Delete account** and confirm. This permanently deletes your cloud account, your backed-up progress and your stored entitlements, and wipes the progress stored on your phone. This cannot be undone.

**Without the App, or for an anonymous backup:** email **nacer.bey7@gmail.com** with the subject "Delete my ArtBoard Puzzle data". Include the Google email address you signed in with, or, for an anonymous account, the user ID from the App if you can find it. I will delete the account and its data within **30 days** and confirm by email.

What is deleted: your account, email, name, profile picture, progress and Premium status stored on my servers.

What may be kept: records of purchases that I must keep for tax and accounting reasons, and analytics or crash data already collected, which is linked only to a random ID and expires on the schedule in section 4. **Deleting your account does not cancel a subscription.** Cancel it in Google Play first (see the Terms of Use).

Uninstalling the App deletes everything stored on your device.

Step-by-step instructions are also on the [Delete your account](../delete-account/) page.

---

## 7. Your rights

Depending on where you live (for example under the EU/UK GDPR, Brazil's LGPD, or the laws of California and other US states), you may have the right to:

- access the personal information I hold about you and get a copy of it;
- correct inaccurate information;
- delete your information;
- object to or restrict certain processing, including direct marketing and personalised ads;
- withdraw consent at any time, without affecting earlier processing;
- data portability;
- not be discriminated against for exercising these rights.

To exercise any of these rights, email **nacer.bey7@gmail.com**. I may need to confirm that the account belongs to you before acting. I will reply within the time the law requires (usually 30 days). If you are in the EEA or UK, you can also complain to your local data protection authority.

---

## 8. Children

The App is a general-audience puzzle game and is **not directed at children under 13** (or the minimum age of digital consent in your country, which may be up to 16). I do not knowingly collect personal information from children under that age. If you believe a child has provided personal information, for example by signing in with Google, contact me and I will delete it.

---

## 9. Security

Data sent between the App and my servers is encrypted in transit (HTTPS/TLS). Your sign-in session is stored in encrypted storage on your device, and database access rules ensure each account can read only its own data. No method of transmission or storage is 100% secure, but I take reasonable measures to protect your information.

---

## 10. International transfers

My service providers may process data in countries other than yours, including the United States and the European Union. Where required, these transfers are protected by safeguards such as the European Commission's Standard Contractual Clauses, which the providers listed in section 3 offer.

---

## 11. Changes to this policy

I may update this policy when the App or the law changes. The "Effective date" at the top shows the latest version. If a change is significant, I will tell you in the App or on its Google Play page before it takes effect.

---

## 12. Contact

Slimane Nacer Bey
Email: **nacer.bey7@gmail.com**
[OPTIONAL: Country or postal address, as shown on your Google Play developer profile]
