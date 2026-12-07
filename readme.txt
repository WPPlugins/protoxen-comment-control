=== ProtoXen Comment Control ===
Contributors: protoxen
Tags: comments, disable comments, antispam, spam, comment privacy
Requires at least: 6.0
Tested up to: 7.1
Requires PHP: 7.4
Stable tag: 1.0.0
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Zero-bloat comment governance, invisible anti-spam shield, privacy protection, and SEO optimization for WordPress.

== Description ==

**ProtoXen Comment Control** is a lightweight, zero-bloat comment management and protection plugin crafted by [ProtoXen](https://protoxen.com/) for WordPress performance purists, agencies, and publishers.

Unlike third-party discussion platforms and heavyweight anti-spam plugins that inject megabytes of JavaScript, remote trackers, and foreign database tables, ProtoXen Comment Control operates with **zero frontend assets (0 KB JavaScript, 0 KB CSS)** on visitor pages.

Visit [https://protoxen.com/products/comment-control/](https://protoxen.com/products/comment-control/) for documentation, guides, and updates.

### Key Features

* **Zero Frontend Weight**: 0 KB JS, 0 KB CSS on your frontend. Completely native and bloat-free.
* **Invisible Anti-Spam Shield (No CAPTCHA)**: Uses an accessible CSS-masked honeypot and cryptographic time-trap to block automated spam bots before SQL database insertion.
* **Granular Lifecycle & Rules**:
  * Global killswitch to disable comments everywhere with one click.
  * Turn off comments on Pages and Media / Attachments automatically.
  * Selectively disable comments across custom post types.
  * Auto-close comments on older posts by publication age.
* **Character Budget Enforcer**: Set minimum and maximum comment lengths to prevent low-effort spam (e.g., "Thanks!", "Nice post!") and massive buffer dumps.
* **Link Gatekeeper**: Strip author "Website / URL" fields and limit hyperlinks inside comments to eliminate backlink spammers.
* **IP Address Anonymization**: Automatically replace commenter IP addresses with `127.0.0.1` before saving to the database so visitor IP addresses are not stored (other comment fields such as name, email address, and comment content are still stored by WordPress).
* **SEO Crawl Budget Optimizer**: Clean `?replytocom` parameters to eliminate duplicate query strings and 301-redirect crawlers to canonical permalinks.
* **Disable Gravatars**: Option to disable external Gravatar lookups to eliminate third-party DNS requests.

== Installation ==

1. Upload the `protoxen-comment-control` folder to the `/wp-content/plugins/` directory, or install directly through the WordPress Plugins dashboard.
2. Activate the plugin through the **Plugins** screen in WordPress.
3. Navigate to **Settings > Comment Control** to configure the plugin:
   * **Lifecycle & Rules**: Disable comments globally, on Pages/Media, or on specific post types; set an auto-close age in days; and enforce minimum/maximum character lengths.
   * **Anti-Spam Shield**: Configure the invisible CSS honeypot, cryptographic time-trap (enabled by default), author Website/URL field removal, and maximum hyperlinks allowed per comment.
   * **Privacy & Speed**: Toggle commenter IP address anonymization (`127.0.0.1`, enabled by default), `?replytocom` query string cleanup (enabled by default), and disabling external Gravatar requests.
4. Click **Save Settings** to apply your changes. All features work out of the box with sensible defaults upon activation.

== Frequently Asked Questions ==

= Does ProtoXen Comment Control slow down my website? =
No! ProtoXen Comment Control does not load any CSS or JavaScript on your frontend. It utilizes lightweight native WordPress PHP hooks.

= Does it create custom database tables? =
No. ProtoXen Comment Control stores its configuration in standard WordPress options and does not mutate your database schema.

= How does the invisible anti-spam shield work? =
ProtoXen Comment Control injects a semantic honeypot field masked from humans. Automated bots crawl and fill it, triggering immediate rejection. It also uses a cryptographic time-trap to block instant submissions.

== Screenshots ==

1. Lifecycle & Post Type Governance Studio.
2. Invisible Zero-Asset Anti-Spam Shield.
3. Privacy & SEO Crawl Optimization Settings.

== Changelog ==

= 1.0.0 =
* Initial public release.
