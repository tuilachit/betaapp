# Reply to App Review (draft)

Apple's message of 2 Sep 2026 (Guideline 2.1, Information Needed, New App Submission) asks for six things. Apple wants them twice: as a reply in App Store Connect, and in the Notes field of App Review Information.

**Decision, 9 Dec 2026: Reasi 1.0 launches free.** Build 15 turns off everything about Reasi Pro (paywall, trial offer, Profile row, RevenueCat), and the server's `REASI_PRO_ENABLED` stays off. Pro comes in a later version, once the Paid Apps Agreement is active.

Done in App Store Connect on 22 Nov 2026, saved but not submitted:

- **Build:** version 1.0 had build 14 attached (was 7). Replace it with build 15.
- **Review notes:** replaced with the text below (the old notes said subscriptions were disabled).
- **Listing text:** description, promotional text and keywords now match `docs/app-store-listing.md`.

Still to do there:

- Attach build 15 once it has processed.
- In the version's In-App Purchases and Subscriptions section, make sure no subscription is selected, so none is submitted with 1.0.
- Replace the review notes and description with the free wording in `docs/app-store-listing.md` (the Reasi Pro paragraph is gone).
- In App Privacy, remove "Purchases: purchase history".
- Reply to Apple's message with the text below and the recording, then resubmit.

Never put the review account's password in this file. It stays in the Sign-In Information fields.

## 1. Screen recording (you record this)

Record on a physical iPhone running the latest iOS, starting from the Home Screen. One take, in this order:

1. Launch Reasi from the Home Screen.
2. Create a new account (Sign in with Apple or email) and go through onboarding, including the weekly budget step.
3. Onboarding ends with "Plan my first week", which starts the first plan. Wait for the week to appear.
4. Open List, tick a few items, add one item, then swipe "Swipe to finish".
5. Open Spend and show the finished shop.
6. Sign out, then sign back in.
7. Open the profile button (top right), scroll to the bottom, tap Delete account and confirm.

Reasi has no user-generated content shown to other people, so there is nothing to report or block. Say so in the reply (it is in the text below).

Attach the recording to the reply in App Store Connect.

## 2 to 6. Text to paste

Paste this as the reply, and again into the Notes field.

> **Purpose and audience**
> Reasi is a grocery budget planner for households in Sydney, Australia who shop at Coles. People set a weekly grocery budget. Reasi plans the week's dinners to fit it, builds one shopping list matched to real Coles products with prices, and after each shop shows what was spent against the budget. The problem it solves is overspending on groceries because meals, the list and the budget live in different places.
>
> **How to use the app**
> 1. Sign in with the review account in Sign-In Information. It has finished onboarding. You can also create an account with Sign in with Apple, Google or email.
> 2. Reasi 1.0 is free. It has no in-app purchases or subscriptions.
> 3. Tap Create a plan, then Create plan. A week can take up to five minutes to generate; the Home screen shows "Building seven dinners" while it works.
> 4. Open List. Tick items, swap a product, or add your own. Swipe "Swipe to finish" to complete the shop.
> 5. Open Spend to see the shop against the weekly budget.
> 6. Account deletion: tap the profile button (top right), scroll to the bottom and tap Delete account.
>
> The camera and photo library are used only to scan barcodes, identify a product, and read a photo of a handwritten shopping list. No sample files are needed.
>
> **External services**
> - Supabase: accounts, database and server functions.
> - Sign in with Apple and Google Sign-In: authentication, alongside email and password.
> - OpenAI: generates the meal plan, reads shopping-list photos, and answers questions in the shopping-list assistant. Requests go through our server, not from the device.
> - PostHog: product analytics (named events only, no advertising or tracking).
>
> **Regional differences**
> Reasi 1.0 is available in Australia only. Prices and products cover four Coles stores in Sydney: Top Ryde, East Village, Rhodes and Surry Hills. The app works the same for every user; there are no other regional differences.
>
> **Regulated industries and third-party material**
> Reasi does not operate in a regulated industry. It is not affiliated with Coles. It shows product names and prices that Coles lists publicly, labelled as estimates with the date they were last checked.
>
> **User-generated content**
> Nothing a user enters is shown to other users, so there are no reporting or blocking features.

## Check before sending

- The line "It is not affiliated with Coles" is honest, but Apple may ask whether you have permission to show Coles product data. Decide how you want to answer that before you send.
- "Prices and products cover four Coles stores": the newest price batches in production are from 9 Oct 2026, but a week planned for Coles Rhodes on 22 Nov 2026 showed the amber label "Prices from 21 May, may have changed". The reviewer will see that label.
- Confirm the review account still signs in and still has onboarding finished.
- Keep `REASI_PRO_ENABLED` off on the server. If it were on, build 15 would show "Plans can't be created right now" instead of a paywall.
- Step 3's timing: a test on 22 Nov took 5 minutes 8 seconds. The App Review notes saved in App Store Connect on 22 Nov still say "about a minute"; replace them with the notes above.
- Shot list step 4: allow about five minutes of waiting in the recording, or trim the wait out afterwards.
- Privacy and Terms are in Settings (profile button). Both pages returned 200 on 25 Nov 2026.
- `docs/review-assets/` holds paywall captures for when Reasi Pro is submitted later. They aren't needed for 1.0.
