# Privacy Policy for WebNudge

**Last updated:** December 5, 2026  
**Developer:** PureBit Studio  
**Contact:** purebit.studio@gmail.com

## 1. Overview
WebNudge is a local-first Chrome extension built by PureBit Studio. We do not collect, store, sell, or share your personal data, browsing history, or monitored webpage content on any PureBit Studio servers.

## 2. Data Stored Locally on Your Device
All data created or used by WebNudge is stored strictly on your local device using Chrome's `chrome.storage.local` API, including:
- The webpage URLs, names, and CSS selectors you choose to monitor
- Check frequency settings, page loading mode preferences, and alert preferences
- Text snapshots and the last 5 trigger summaries used to detect changes
- Any optional webhook URLs or bot tokens you manually enter (such as Discord, Slack, Telegram, or custom webhooks)

This data never leaves your browser unless you explicitly configure a third-party webhook (see Section 4).

## 3. How WebNudge Accesses Webpages
WebNudge only accesses the specific webpages you manually select to monitor (and the active tab when you click the visual element picker). It fetches or loads those pages locally in your browser solely to compare the selected element against its previous local snapshot.

## 4. Optional Third-Party Webhooks & External Links
- **User-Configured Webhooks:** If you choose to connect Discord, Slack, Telegram, or a custom webhook URL in Settings, WebNudge sends change alert payloads directly from your browser to the endpoint you provided. PureBit Studio does not proxy, log, or view these requests.
- **Support Link:** Clicking the optional "Buy me a coffee" link opens an external website governed by Buy Me a Coffee's own privacy policy.

## 5. Analytics, Ads, and Tracking
WebNudge contains **no** analytics, **no** telemetry, **no** advertising trackers, and **no** user accounts.

## 6. Deleting Your Data
You can delete individual monitors at any time inside the WebNudge popup. Uninstalling the WebNudge extension from Chrome permanently removes all locally stored extension data.

## 7. Changes to This Policy
If we update this Privacy Policy, we will post the revised version at this URL with an updated "Last updated" date.

## 8. Contact
If you have questions about this Privacy Policy, please contact PureBit Studio at **purebit.studio@gmail.com**.

