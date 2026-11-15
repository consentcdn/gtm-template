# ConsentCDN – Cookie banner & Consent Mode v2 (Google Tag Manager template)

Google Tag Manager tag template for the **ConsentCDN** cookie consent banner (Cookies Marca Blanca).

It runs on **Consent Initialization – All Pages** and, before any other tag fires:

1. Sets the Google Consent Mode v2 **default state to denied** (`ad_storage`, `analytics_storage`, `ad_user_data`, `ad_personalization`, `functionality_storage`, `personalization_storage`; `security_storage` granted), with `wait_for_update`.
2. Applies the visitor's previous choice, read from the banner's first-party cookies.
3. Loads the banner (`https://consentcdn.es/b/<site-code>.js`), which shows the consent dialog and sends `gtag('consent', 'update', …)` when the visitor decides.

Options: site code, deny by default only in the EEA, `ads_data_redaction`, `url_passthrough` and the wait time.

Data layer events: `cookie_consent_update` when the visitor chooses or changes the choice, `ccdn_consent_ready` on every page load once a choice exists.

Documentation (Spanish): https://cookiesmarcablanca.es/ayuda/plantilla-google-tag-manager/

## Licence

Apache License 2.0. See [LICENSE](LICENSE).
