# CookieDesk Consent Banner for Google Tag Manager

A Google Tag Manager tag template that shows the [CookieDesk](https://cookiedesk.am/) cookie banner and runs Google Consent Mode v2. Use it when the site manages its tags in Google Tag Manager and you do not want to edit the site code.

What the tag does:

1. Sets every Google consent signal to `denied` (`security_storage` stays `granted`) before any other tag fires.
2. Loads the CookieDesk banner for your site, unless the site already has the CookieDesk code in `<head>`.
3. Passes every visitor choice to Google Tag Manager: grant, reject and later withdrawal.
4. Pushes the `cookiedesk_consent_update` event to the dataLayer when the page opens and after every choice, so other tags can wait for consent.

You need a CookieDesk account and the site's public key (it starts with `cd_`). Find it in CookieDesk → your site → Installation → Google Tag Manager.

## Set up

1. In Google Tag Manager open **Tags → New → Tag Configuration** and pick **CookieDesk Consent Banner** from the Community Template Gallery.
2. Paste the site's public key.
3. Under **Triggering** choose **Consent Initialization – All Pages**. Save.
4. Set up the tags that must wait for consent (next section).
5. **Submit → Publish**, then run the installation check in CookieDesk.

## Tags that wait for the visitor

Google Tag Manager never fires a tag again on the same page once its consent check has blocked it. Tags that fire when a page opens (the Google tag, Google Ads, Meta Pixel, TikTok and other pixels) therefore start on the CookieDesk event instead:

1. **Triggers → New → Custom Event**, event name `cookiedesk_consent_update`, fires on all custom events.
2. In each such tag replace **All Pages** or **Initialization** with this trigger, and under **Advanced Settings → Tag firing options** choose **Once per page**.
3. In every analytics and advertising tag open **Advanced Settings → Consent Settings → Require additional consent for tag to fire** and add `analytics_storage` (analytics) or `ad_storage` (advertising).

Before the visitor chooses, only Google Tag Manager itself loads; the tags wait. Right after «Accept» they fire on the same page, so the first page view is counted.

The event carries the current state of all seven signals:

```js
{
  event: 'cookiedesk_consent_update',
  cookiedesk_consent: {
    ad_storage: 'denied',
    analytics_storage: 'granted',
    ad_user_data: 'denied',
    ad_personalization: 'denied',
    functionality_storage: 'granted',
    personalization_storage: 'denied',
    security_storage: 'granted'
  }
}
```

Read a value with a Data Layer Variable such as `cookiedesk_consent.analytics_storage`.

## When the site also has the CookieDesk code

If the CookieDesk code is in the site's `<head>`, the tag does not load the banner a second time. It only passes the visitor's choices to Google Tag Manager. Keep the tag on **Consent Initialization – All Pages**.

## Data and privacy

The tag loads `https://cookiedesk.am/build/cmp/cookiedesk-bootstrap.js` with the site's public key. The banner then loads the site's banner settings from `https://cookiedesk.am/` and sends the visitor's choice to CookieDesk, so the site owner can prove consent later. As with any web request, CookieDesk receives the visitor's IP address and browser information. The template itself sets no cookies and sends no other data.

CookieDesk [Terms of Service](https://cookiedesk.am/legal/terms), [Privacy Policy](https://cookiedesk.am/legal/privacy) and [Cookie Policy](https://cookiedesk.am/legal/cookies).

## Support

[cookiedesk.am/help](https://cookiedesk.am/help) or open an issue in this repository.

## License

Apache License 2.0, see [LICENSE](LICENSE).
