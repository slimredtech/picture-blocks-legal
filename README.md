# ArtBoard Puzzle: legal pages

This folder holds the Privacy Policy and Terms of Use for ArtBoard Puzzle. They are set up to publish with **GitHub Pages**.

| File | Published at |
|---|---|
| `privacy-policy.md` | `https://<github-user>.github.io/<repo>/privacy/` |
| `terms-of-use.md` | `https://<github-user>.github.io/<repo>/terms/` |
| `index.md` | `https://<github-user>.github.io/<repo>/` |
| `delete-account.md` | `https://<github-user>.github.io/<repo>/delete-account/` |

---

## 1. Fill in the placeholders

Search both files for `[` and replace every placeholder:

| Placeholder | What to put |
|---|---|
| `[YOUR FULL NAME]` | Your legal name, exactly as on your Google Play developer account |
| `[CONTACT EMAIL]` | A support email you check, for example a dedicated Gmail address. It is public. |
| `[PUBLICATION DATE]` | The date you publish |
| `[YOUR COUNTRY]` / `[YOUR COUNTRY / CITY]` | Where you live (Terms §13) |
| `[2 / 14]` | Your Firebase Analytics retention. See Firebase → Project settings → Data settings (or GA4 → Admin → Data retention). |
| `[OPTIONAL: ...]` | Your country or address as shown on Play, or delete the line |

Check: `grep -n "\[" *.md` should show only real links.

> These documents were drafted from the app's code. They are not legal advice. If you expect significant revenue, or have players in many countries, have a lawyer review them.

## 2. Publish on GitHub Pages

**Use a separate public repository.** Your game repository (`pb-game`) contains source code and should stay private. Also, GitHub Pages on a private repo needs a paid plan.

### 2.1 Create the repository
1. Go to **github.com → New repository**.
2. Name it, for example, `picture-blocks-legal`.
3. Set it to **Public**. Don't add a README; this folder has one.
4. Click **Create repository**.

### 2.2 Push this folder
From the game project root:

```bash
cp -R legal ~/picture-blocks-legal
cd ~/picture-blocks-legal
git init -b main
git add .
git commit -m "Add privacy policy and terms of use"
git remote add origin https://github.com/<github-user>/picture-blocks-legal.git
git push -u origin main
```

(Or, on github.com, use **Add file → Upload files** and drag in the five files: `_config.yml`, `index.md`, `privacy-policy.md`, `terms-of-use.md` and `delete-account.md`.)

### 2.3 Turn on Pages
1. In the repository, go to **Settings → Pages**.
2. Under **Build and deployment**, set:
   - **Source**: *Deploy from a branch*
   - **Branch**: `main`, folder `/ (root)`
3. Click **Save**.
4. Wait 1–2 minutes and refresh the page. GitHub shows *"Your site is live at https://<github-user>.github.io/picture-blocks-legal/"*.
5. Open `/privacy/` and `/terms/` in a browser **and on a phone** to check them. The pages must load without a login. Google rejects URLs that need one, and also rejects PDFs and editable documents.

### 2.4 Updating later
Edit the `.md` file, change the **Effective date**, then commit and push. The site rebuilds in about a minute. Keep the same URLs so the app and Play listing never break.

## 3. Use the URLs

| Where | What to set |
|---|---|
| App | EAS env vars `EXPO_PUBLIC_PRIVACY_URL` and `EXPO_PUBLIC_TERMS_URL` (production). They currently fall back to `example.com` in `src/config/env.ts`. Then rebuild or run `eas update`. |
| Play Console → **App content → Privacy policy** | The `/privacy/` URL |
| Play Console → **App content → Data safety → Account deletion URL** | The `/delete-account/` URL |
| Play Console → **Store listing** | Your contact email (the same as in the policy) |
| AdMob → **Privacy & messaging** (GDPR and US messages) | The `/privacy/` URL |
| Google Cloud → **OAuth consent screen** | Privacy and terms URLs, plus the GitHub Pages domain as an authorised domain |
| RevenueCat paywall | Terms and privacy links (required for subscriptions) |

## 4. Play Console: Data safety answers

These answers match the policy. If you add an SDK or new data, update both.

- **Does your app collect or share user data?** Yes.
- **Is all data encrypted in transit?** Yes.
- **Can users request deletion?** Yes: in-app, plus the `/delete-account/` URL.

| Data type | Collected | Shared* | Optional? | Purposes |
|---|---|---|---|---|
| Personal info → **Email address** | Yes | No | Optional (Google sign-in) | Account management, App functionality |
| Personal info → **Name** | Yes | No | Optional (Google sign-in) | Account management |
| Personal info → **User IDs** | Yes | No | Required | App functionality, Analytics, Account management |
| Financial info → **Purchase history** | Yes | No | Optional | App functionality, Analytics |
| App activity → **App interactions** | Yes | No | Required | Analytics |
| App info & performance → **Crash logs** | Yes | No | Required | Analytics (crash fixing) |
| App info & performance → **Diagnostics** | Yes | No | Required | Analytics |
| Device or other IDs | Yes | **Yes** (AdMob) | Required | Advertising or marketing, Analytics |

\* Google's definitions: data sent to service providers that process it on your behalf (Firebase, Supabase, RevenueCat) is **not** "sharing". The Advertising ID used by the AdMob SDK is usually declared as **shared** for advertising. Check Google's current [AdMob Data safety guidance](https://support.google.com/admob/answer/11556080) when you fill this in.

Other App content answers:
- **Ads:** Yes, contains ads.
- **Target audience:** 13+ (matches the policy and `tagForChildDirectedTreatment: false`). Selecting under-13 age groups puts the app under the Families policy and needs code changes.
- **Advertising ID declaration:** Yes, used for advertising and analytics.

## 5. Gaps found in the code

1. **Anonymous players can't delete in-app.** The *Delete account* button only appears after Google sign-in (`selectIsGuest` includes anonymous users). The policy covers this with email deletion and the 60-day auto-purge. Showing the button for anonymous accounts would be cleaner.
2. **`revenuecat_events` is not cleaned up on deletion.** It is keyed by `app_user_id` (text, no foreign key), so `delete-account` leaves those rows behind. The policy discloses that purchase records are kept for accounting. If you'd rather not keep them, delete them in the edge function.
3. **Analytics consent.** Firebase Analytics runs regardless of the UMP choice (`setAnalyticsEnabled` is never called). For a cleaner GDPR position, enable Firebase consent mode or tie analytics collection to the consent result.
