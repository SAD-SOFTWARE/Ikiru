# Ikiru Privacy Policy

**Effective date:** 2026-06-24  
**Applies to:** Ikiru browser extension, version 0.4.x

Ikiru is built around a simple promise: **your pay information stays on your device.** This page explains exactly what Ikiru does and doesn't do with your data.

---

## TL;DR

- Ikiru does **not** collect, transmit, sell, or share any personal information.
- Everything you enter — pay rate, country, settings — is stored locally on your own computer using `chrome.storage.local`.
- Ikiru makes **no network requests** in version 0.4.x. The extension is fully offline-capable.
- Uninstalling Ikiru removes all of its data from your device.

---

## What Ikiru stores on your device

Ikiru saves the following information in your browser's local extension storage (`chrome.storage.local`), accessible only to Ikiru on your machine:

- The pay information you enter (hourly rate or annual salary, pay frequency)
- Optional take-home / tax settings you configure
- Your country, language, and theme preference
- Your birth month/day (if you choose to enter it, for the life-expectancy feature)
- The hide-pay toggle state
- A flag indicating you've completed onboarding

This data is **never transmitted to us or to any third party.** It exists only on the device where you installed Ikiru.

---

## What Ikiru reads from web pages

To do its job — annotate prices with the equivalent in hours worked — Ikiru's content script reads the visible text of pages you visit, looking for monetary price patterns (like `$19.99` or `€49,00`). This reading happens entirely inside your browser, in real time, as the page loads. Nothing about the pages you visit, the prices you see, or anything else is sent off your device.

Ikiru requests host permission for `<all_urls>` because prices appear on a virtually unlimited set of shopping, news, and product sites, and we cannot enumerate them in advance. The permission is used solely to scan for price text and render the time-cost badge.

---

## What Ikiru does NOT do

- Ikiru does **not** collect personally identifiable information.
- Ikiru does **not** collect or transmit your pay data.
- Ikiru does **not** track which sites you visit.
- Ikiru does **not** track which products you view, click, or buy.
- Ikiru does **not** use analytics, telemetry, error reporting, or any third-party SDK.
- Ikiru does **not** include advertising, ad SDKs, or trackers.
- Ikiru does **not** load remote code, scripts, or modules.
- Ikiru does **not** sell or transfer user data to third parties.
- Ikiru does **not** use data to determine creditworthiness or for lending.
- Ikiru does **not** read passwords, form contents, or non-price page content.

---

## Permissions explained

| Permission | Why Ikiru needs it |
|---|---|
| `storage` | To save your pay settings locally so the time-cost badge can render between page loads. |
| `<all_urls>` host permission | To allow the content script to scan visible price text on whatever site you're browsing and render the time-cost badge inline. |

No other permissions are requested.

---

## Removing Ikiru and your data

Uninstalling Ikiru from Chrome (`chrome://extensions` → Remove) deletes all locally-stored Ikiru data from your device. There is nothing stored on our servers to delete because we have no servers and we hold none of your data.

Ikiru also includes a **Remove Ikiru** button on the Settings page that triggers the standard browser uninstall flow with confirmation.

---

## Children

Ikiru is not directed at children under 13 and does not knowingly collect data from anyone.

---

## Future features and how this policy will change

Future versions of Ikiru may add **opt-in** features that require sending limited information to third-party services (for example, a coupon-lookup feature that would send only the retailer's domain — like `amazon.com` — to a coupon API provider to retrieve publicly available discount codes).

When those features ship:
- They will be **disabled by default**.
- A clearly-labeled in-app consent screen will explain what is sent, to whom, and what is not sent (your pay data and personal information will continue to remain on your device).
- This privacy policy will be updated **before** the feature is enabled in a public release, with a new effective date and a changelog entry below.

Your current installation will only ever do what the version of Ikiru you have installed says it does. Auto-updates respect the same disclosure rules above.

---

## Changes to this policy

| Version | Date | Summary |
|---|---|---|
| 1.0 | 2026-06-24 | Initial policy. Covers Ikiru 0.4.x (on-device only, no data collection, no network requests). |

When this policy changes, we will update the table above and the effective date at the top. Material changes (such as the introduction of opt-in network features) will also be announced in the Chrome Web Store listing and in the extension's release notes.

---

## Contact

Questions about this policy or about Ikiru's privacy practices:

- **Email:** kyle.davis@sadsoftware.com

(Note: a dedicated `customerservice@sadsoftware.com` mailbox is planned. Until it is provisioned, please use the address above.)

