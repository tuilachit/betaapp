# Reply to App Review (draft)

Apple's message of 2 Sep 2026 (Guideline 2.1, Information Needed, New App Submission) asks for six things. Apple wants them twice: as a reply in App Store Connect, and in the Notes field of App Review Information.

**Decision, 9 Dec 2026: Reasi 1.0 launches free.** Build 15 turns off everything about Reasi Pro (paywall, trial offer, Profile row, RevenueCat), and the server's `REASI_PRO_ENABLED` stays off. Pro comes in a later version, once the Paid Apps Agreement is active.

Done in App Store Connect on 10 Dec 2026, saved but not submitted:

- **Build:** build 1.0.0 (15) is attached to version 1.0 in place of build 14. The submission lists only the app, with no subscription.
- **Review notes:** the Notes field holds the same answers as the reply below, with the free wording (step 2 says 1.0 is free; RevenueCat is gone from External services).
- **Description:** the Reasi Pro paragraph is gone. Promotional text and keywords already matched `docs/app-store-listing.md`.
- **App Privacy:** checked on 11 Dec. The published label has no Purchases entry, so nothing changed.

Still to do:

1. Record the screen recording (shot list below).
2. Fill in the two placeholders in the reply: the iPhone model and the iOS version.
3. Open the submission, tap Reply to App Review, paste the reply and attach the recording.
4. Tap Resubmit to App Review.

A separate draft submission, started on 18 Sep, holds only the "Reasi Pro Monthly" subscription. It isn't part of the 1.0 submission and can't be submitted on its own. Leave it.

Never put the review account's password in this file. It stays in the Sign-In Information fields.

## 1. Screen recording (you record this)

Record on a physical iPhone running the latest iOS, starting from the Home Screen. Install build 15 from TestFlight first. One take, in this order:

1. Launch Reasi from the Home Screen.
2. Create a new account (Sign in with Apple or email) and go through onboarding, including the weekly budget step.
3. Onboarding ends with "Plan my first week", which starts the first plan. Wait for the week to appear.
4. Open List, tick a few items, add one item, then swipe "Swipe to finish".
5. Open Spend and show the finished shop.
6. Sign out, then sign back in.
7. Open the profile button (top right), scroll to the bottom, tap Delete account and confirm.

Attach the recording to the reply in App Store Connect.

## 2. Reply to paste

Apple's reply box is plain text, so this has no formatting. Replace the two bracketed placeholders before sending.

```text
Hello,

Thank you for reviewing Reasi. Our answers to each point are below. We have added the same information to the Notes field in App Review Information, and attached build 1.0.0 (15) to this version.

1. Screen recording
The attached recording was made on an [iPhone model] running iOS [version]. It starts by launching Reasi from the Home Screen and shows account registration, onboarding, the first week's meal plan being created, the shopping list, finishing a shop, the spending summary, signing out and back in, and account deletion. Reasi has no user-generated content that other people can see, so it has no content reporting or blocking features.

2. Purpose and audience
Reasi is a grocery budget planner for households in Sydney, Australia who shop at Coles. People set a weekly grocery budget. Reasi plans the week's dinners to fit it, builds one shopping list matched to real Coles products with prices, and after each shop shows what was spent against the budget. The problem it solves is overspending on groceries because meals, the list and the budget live in different places.

3. Setting up and using the app
- Sign in with the review account in Sign-In Information. It has finished onboarding. You can also create an account with Sign in with Apple, Google or email.
- Reasi 1.0 is free. It has no in-app purchases or subscriptions.
- Tap Create a plan, then Create plan. A week can take up to five minutes to generate; the Home screen shows "Building seven dinners" while it works.
- Open List. Tick items, swap a product, or add your own. Swipe "Swipe to finish" to complete the shop.
- Open Spend to see the shop against the weekly budget.
- To delete the account, tap the profile button (top right), scroll to the bottom and tap Delete account.
The camera and photo library are used only to scan barcodes, identify a product, and read a photo of a handwritten shopping list. No sample files are needed.

4. External services
- Supabase: accounts, database and server functions.
- Sign in with Apple and Google Sign-In: authentication, alongside email and password.
- OpenAI: generates the meal plan, reads shopping-list photos, and answers questions in the shopping-list assistant. Requests go through our server, not from the device.
- PostHog: product analytics (named events only, no advertising or tracking).
Reasi uses no payment processor.

5. Regional differences
Reasi 1.0 is available in Australia only. Prices and products cover four Coles stores in Sydney: Top Ryde, East Village, Rhodes and Surry Hills. The app works the same for every user; there are no other regional differences.

6. Regulated industries and third-party material
Reasi does not operate in a regulated industry. It is not affiliated with Coles. It shows product names and prices that Coles lists publicly, labelled as estimates with the date they were last checked.

Kind regards,
The Reasi team
```

## Check before sending

- **Point 6 is the one Apple may push back on.** "It is not affiliated with Coles" is honest, but Apple asks for documentation if an app includes protected third-party material, and may ask whether you have permission to show Coles product data. Decide how you would answer that before you send.
- **Prices:** the newest price batches in production are from 9 Oct 2026. A week planned for Coles Rhodes on 22 Nov 2026 showed the amber label "Prices from 21 May, may have changed", and the reviewer will see that label.
- **Review account:** confirm it still signs in and still has onboarding finished.
- **Server:** keep `REASI_PRO_ENABLED` off. If it were on, build 15 would show "Plans can't be created right now" instead of creating a plan.
- **Timing:** a test on 22 Nov took 5 minutes 8 seconds. Allow for that wait in the recording, or trim it out afterwards.
- **Privacy and Terms** are in Settings (profile button). Both pages returned 200 on 25 Nov 2026.
- `docs/review-assets/` holds paywall captures for when Reasi Pro is submitted later. They aren't needed for 1.0.
