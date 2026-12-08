# Privacy Policy for SilentShield: Spam & Scam AI

**Effective Date:** December 8, 2026  
**Developer:** Dan Furtună  
**Contact Email:** airconditionerr.md@gmail.com  

## 1. Overview

SilentShield: Spam & Scam AI ("we," "our," or "the App") is built with an on-device, privacy-first architecture. Call blocking rules, SMS junk filtering, speakerphone voice scam analysis, and environmental sound detection run locally on your iPhone using Apple's native frameworks (`CallKit`, `IdentityLookup`, `Speech`, `SoundAnalysis`, and `NaturalLanguage`). We do not operate external content servers, we do not require user accounts, and we never upload, transmit, or store your contacts, call history, SMS messages, or audio recordings in the cloud.

## 2. Information We Do Not Collect

Except for the anonymous technical attribution and purchase validation signals described in Section 4, SilentShield does not collect, transmit, sell, or share:

- Your address book or personal contacts
- Incoming or outgoing call logs
- The text or sender of any SMS/MMS message evaluated by the offline Message Filter Extension
- Microphone audio, speaker audio, voicemails, or speech transcripts

## 3. System Extensions & Device Permissions

- **Call Blocking & Identification (`CallKit`):** Number blocklists and neighbor-spoofing prefix rules are stored locally in your device's shared App Group container so iOS can block or label unwanted callers offline before your phone rings.
- **SMS Junk Filtering (`IdentityLookup`):** Apple's offline Message Filter Extension evaluates unknown-sender messages locally on your device without network access.
- **Microphone & Speech Recognition (Optional):** Used only when you actively start **Voice Scam Guard** or **Unwanted Noise Shield** to analyze audio locally on your iPhone. Audio buffers are processed in real-time memory and are never transmitted externally.
- **Contacts (Optional):** If granted, used locally on-device so trusted numbers in your address book are not blocked by prefix rules.

## 4. Subscriptions, Attribution & Third-Party Services

To manage Pro subscriptions and measure app install campaigns, SilentShield integrates the following third-party services:

- **In-App Purchases (Apple StoreKit & RevenueCat):** SilentShield offers auto-renewing subscriptions (Weekly and Yearly with a 3-day free trial for eligible users) and a one-time Lifetime purchase. Payments are processed by Apple, and RevenueCat is used solely to validate anonymous App Store subscription receipts and unlock Pro entitlements. You can manage or cancel subscriptions at any time in **iOS Settings → [Your Name] → Subscriptions**.
- **Mobile Attribution & Campaign Analytics (Tenjin, AppLovin & Apple SKAdNetwork):** With your consent via Apple's App Tracking Transparency (ATT) prompt—or via privacy-preserving Apple SKAdNetwork when tracking is not authorized—anonymous device identifiers (such as IDFV or IDFA) and non-personal funnel events (such as app install, trial start, and subscription activation) are processed by Tenjin and AppLovin to measure advertising campaign effectiveness. You can revoke tracking permissions at any time in **iOS Settings → Privacy & Security → Tracking**.

## 5. Local Notifications

If you enable trial check-in reminders, notifications are scheduled locally on your iPhone using Apple's native `UserNotifications` framework. No notification content is sent to external servers.

## 6. Children's Privacy

SilentShield does not knowingly collect personal information from anyone, including children under the age of 13.

## 7. Your Privacy Rights (GDPR & CCPA)

Because SilentShield keeps your blocklists, SMS rules, and audio analysis locally on your device, you retain direct control over your data. Uninstalling the App immediately removes all local data stored by SilentShield. For any privacy requests regarding anonymous attribution or purchase identifiers, please contact us using the email below.

## 8. Contact Us

If you have any questions about this Privacy Policy or SilentShield: Spam & Scam AI, please contact:

**Dan Furtună**  
**Email:** airconditionerr.md@gmail.com
