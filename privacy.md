# BeatMaxx Privacy Policy

**Effective date:** December 10, 2026  ·  **Last updated:** December 10, 2026  ·  **Operator:** Arkala Enterprises LLC, Texas, USA  ·  **Contact:** aman@arkalaenterprises.com

BeatMaxx is operated by Arkala Enterprises LLC ("we", "us"). BeatMaxx analyzes beats you upload and tells you what to fix. This policy explains what we collect, why, who
else processes it, and the choices you have.

## 1. What we collect

| Data | When | Why |
|---|---|---|
| **Audio files you upload** | When you upload a beat | To analyze it and to let you play it back. |
| **Analysis reports** (scores, measurements, timestamps, fixes) | After each analysis | To show your results and compare versions. |
| **Track titles and version history** | When you upload | To organize your beats. |
| **Onboarding answers** (experience, DAW, genres, goals, self-rating) | During setup | To tailor wording and steps to your setup. |
| **Consent choices** and the time you gave them | On the consent screen | To record what you agreed to. |
| **Account details:** email address, or an Apple ID token (Sign in with Apple may give a private relay email) | When you save your score | To sign you in and keep your work. Before that you use an anonymous account. |
| **Install identifier:** a random ID stored in your device's keychain | First launch | To limit the free scan to one per install. |
| **Coach questions** you type | When you ask the coach | To answer them. |
| **Feedback ratings** (thumbs up/down on fixes) | When you rate | To improve fix quality. |
| **Push token** | Only if you tap "Notify me" and allow notifications | To tell you when a result is ready. |
| **Subscription status** (plan, renewal and expiry dates, store product, transaction events) | When you subscribe, restore or renew | To unlock Pro. We never see your card or payment details: Apple handles payment. |
| **Usage counters and technical logs** (request IDs, errors, timings) | While you use the app | To enforce plan limits, keep the service secure and fix bugs. |

We do **not** use advertising SDKs, sell your data, or track you across other apps or websites.

## 2. Your audio

- Audio is **private by default**. Only you can play it back, through short-lived links.
- Uploaded audio is **deleted automatically after 7 days** unless you choose to keep a track. The report stays.
- Audio is **never sent to an AI provider** and is **not used to train AI models**.
- You confirm you have the rights to anything you upload (see the Terms).

## 3. AI-written reports (optional)

Scores, measurements and timestamps always come from our own deterministic analysis engine; AI never sets or
changes them. If you turn on **AI-written report** (off by default), we send Anthropic, PBC:

- the measurements and findings from your report;
- your genre, DAW, stage and experience level;
- any coach questions you type.

We never send audio, file names or track titles. You can change this in Settings when AI features are
available; with it off, reports use our standard wording. Anthropic processes this data under its commercial API terms and does not use it to train its
models.

## 4. Service providers

| Provider | What it does for us | Data it handles |
|---|---|---|
| Supabase | Database, sign-in, file storage | Everything in section 1 except payment data |
| Modal | Runs our API and analysis workers | Uploaded audio while it is analyzed, reports, logs |
| Anthropic | AI wording and coach answers, only if you opt in | See section 3 |
| Apple | Payments, Sign in with Apple, push delivery | Payment details (Apple only), Apple ID token, push token |
| RevenueCat | Manages subscriptions | Your BeatMaxx user ID, purchase and renewal events |
| Expo (EAS push service) | Delivers notifications | Push token and an analysis ID (no score, title or audio) |

Our servers and providers are in the United States. If you use BeatMaxx from another country, your data is
transferred to and processed in the United States.

## 5. How long we keep data

- Audio: 7 days, or until you delete it or your account if you chose to keep it.
- Reports, answers, ratings and account data: until you delete them or your account.
- Anonymous accounts that are never saved: deleted after 30 days without use, with their audio and reports.
  We keep only a one-way hash of the install identifier, to enforce one free scan per install.
- Technical logs: up to 30 days.
- Subscription records: up to 7 years, as needed for accounting, tax and legal obligations.

## 6. Your choices and rights

- **Delete your account** in Settings → Delete account. This removes your audio, reports, answers and account
  right away, and asks RevenueCat to delete your purchase record. It does **not** cancel an App Store
  subscription: cancel that in your Apple ID settings. We keep a one-way hash of your install identifier so
  deleting and reinstalling doesn't give another free scan.
- **AI-written reports** are off unless you turn them on. You can change this in Settings when AI features are
  available.
- **Notifications:** turn them off in iOS Settings.
- Depending on where you live (e.g. GDPR, UK GDPR, CCPA/CPRA) you may have rights to access, correct, delete or
  port your data, or to object. Email aman@arkalaenterprises.com and we will respond within 30 days.
- We do not sell your personal information or share it for cross-context behavioral advertising.

## 7. Children

BeatMaxx is not directed to children under 13 (under 16 in the EEA and UK), and we do not knowingly collect their
data. If you believe a child has given us data, email aman@arkalaenterprises.com and we will delete it.

## 8. Security

Data is encrypted in transit (HTTPS). Database row-level security means each account can only read its own data.
Audio links expire in minutes. No system is perfectly secure; tell us at aman@arkalaenterprises.com if you find a problem.

## 9. Changes

We will update this page and the effective date, and tell you in the app when a change is material.

Support and FAQ: [support page](support.html).
