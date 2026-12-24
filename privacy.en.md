# Ambro Privacy Policy
Effective Date: December 20, 2026

Last Updated: December 20, 2026

## 1. Overview
Ambro ("the App") is a local photo organization and cleanup tool. We follow a local-first, privacy-first principle: the core scanning, recognition, deduplication, and cleanup suggestions are performed entirely on your device. Your photos, videos, and photo library metadata are not uploaded to us or any third-party server.

## 2. Information We Collect
We do not collect, transmit, or sell your personal information. Specifically:
- **Not collected**: name, phone number, email address (unless you voluntarily email us for feedback), account, location, contacts, or advertising identifier (IDFA).
- **Not integrated**: third-party analytics SDKs, advertising SDKs, crash reporting SDKs, or cloud sync services.
- **Not required**: login or registration.

## 3. Photo Library Access and Local Processing
To identify and clean up duplicate photos, similar photos, screenshots/web images, videos, and Live Photos, the App needs your permission to access the photo library with "Full Access" (read and write):
- **Read**: scan photo library assets, calculate file sizes, read EXIF/Vision features, and generate thumbnails.
- **Write/Delete**: after you actively confirm, delete through the system photo library API. Deletions remain protected by the system "Recently Deleted" folder, and each deletion triggers a system confirmation prompt.

iCloud photos: During scanning and feature extraction, the App disables network access by default. It does not download original images from iCloud and does not upload local photos to the cloud.

All analysis results (such as file sizes, content hashes, Vision features, ignored whitelist, and snapshots) are stored only in local storage on your device (SwiftData / UserDefaults).

## 4. Local Data and Cache
The App stores the following data locally on your device solely to improve scanning and instant-open performance:
- Photo analysis cache (file sizes, hashes, feature vectors, screenshot/web image flags)
- Ignore list (local identifiers of photos you marked as "do not clean")
- Scan result snapshots, cleanup statistics, and settings

This data never leaves your device. You can manage or restore items in the in-app "Ignore List". Uninstalling the App clears all local data.

## 5. In-App Purchases and Payment
Ambro PRO is offered through Apple App Store in-app purchases. Payment information is handled by Apple; the App cannot access your bank card or billing information. Subscription status is verified locally through StoreKit, and purchase status is cached only on your device to unlock features. Restoring purchases is handled by Apple's official API.

## 6. Third-Party Services
- Apple system services: Photos, Vision framework, StoreKit in-app purchases, and system rating (only when you actively trigger it). These are provided by iOS and follow Apple's privacy policy.
- Email feedback: When you actively tap "Feedback", the system opens the Mail app to send an email, transmitting only the content you voluntarily provide.

Other than the system capabilities above, the App does not integrate any third-party SDK.

## 7. Permission Management
You can modify or revoke photo library permission at any time in "Settings → Privacy & Security → Photos → Ambro". After revocation, the App cannot scan or clean your photo library.

## 8. Policy Updates
If this policy changes materially, we will notify you in the App or in release notes. Continued use indicates your acceptance of the updated policy.

## 9. Contact Us
If you have questions about this Privacy Policy, please contact:
haichong0813@gmail.com
