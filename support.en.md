# Ambro Help & Support

## 1. Quick Start
When you first open Ambro, read the privacy notice and grant "Full Access" to your photo library.

Wait for the first scan to complete (it may take a few minutes if you have many photos). You can leave the App during scanning; when you return after it completes, the results will be ready.

The home screen lists cleanable space by category: Duplicate Photos, Similar Photos, Screenshots/Web Images, Videos, and Live Photos.

Enter any category, select the photos you want to clean, tap the bottom button to confirm, and then confirm deletion in the system prompt.

After cleanup, you can permanently free up space in the system "Photos → Recently Deleted" folder.

## 2. FAQ
**Q1: Why is "Full Access" to the photo library required?**

Ambro needs to read your photo library to identify duplicate/similar photos, screenshots, videos, and Live Photos. It only calls the system delete API after you actively confirm. If you grant only "Limited Access", scan results will be incomplete. You can change this in "Settings → Privacy & Security → Photos → Ambro".

**Q2: Will my photos be uploaded to the cloud?**

No. Scanning, hashing, Vision feature extraction, and cleanup suggestions are all performed on-device. Ambro does not upload your photos or photo library data, and does not download originals from iCloud (network access is disabled by default).

**Q3: Why does scanning take some time?**

The first scan needs to read photo sizes, calculate content hashes, identify screenshots/web images, and extract visual features for similar photos in the background. The more photos you have, the longer it takes. Subsequent scans use local cache and are significantly faster.

**Q4: Why are some similar photos not recognized?**

Similar photo detection uses visual features (Vision FeaturePrint) and pHash pre-filtering, which can be affected by shooting angle, cropping, filters, and compression. Photos that are very similar but differ significantly may not be grouped together; this is to avoid accidental deletion.

**Q5: Can deleted photos be recovered?**

Yes. Ambro deletes through the system photo library API, so photos go to the system "Photos → Recently Deleted" folder and can be recovered within the system retention period. To truly free up space, empty "Recently Deleted" in the system Photos app.

**Q6: What are the limits of the free version?**

The free version allows up to 30 items per cleanup session (unlimited sessions). Ambro PRO removes the per-session limit and supports monthly subscription, yearly subscription, and lifetime purchase.

**Q7: How do I restore purchases?**

Go to "Settings → Ambro PRO → Restore Purchases" and tap Restore. Make sure you are using the same Apple ID used for the purchase and have a network connection.

**Q8: How do I cancel a subscription?**

Subscriptions are managed by Apple. Open "Settings → Apple ID → Subscriptions → Ambro" to cancel or manage. After cancellation, you can still use the subscription until the end of the current period, and it will not renew.

**Q9: Where do ignored photos go?**

You can view and restore them in "Settings → Library & Data → Ignore List". Ignored photos do not participate in scanning or cleanup suggestions, but they are not deleted.

**Q10: Why do some photos show 0 size or fail to preview?**

They may be iCloud photos not yet downloaded locally. Ambro does not download originals by default, so these photos may not participate in cleanup or may appear empty. Download them in the system "Photos" app and rescan.

**Q11: Where are cleanup statistics and snapshots stored?**

Only on your device (SwiftData / UserDefaults). Uninstalling the App clears this local data but does not affect your system photo library.

**Q12: Does it support iPad / Dark Mode / Chinese and English?**

Ambro is designed for dark interfaces and supports iPhone. Other devices and language support are subject to the App Store listing.

## 3. Contact & Feedback
If you encounter issues, find misjudgments, or have feature suggestions, please email:
haichong0813@gmail.com

Please include: device model, iOS version, issue description, and reproduction steps.
