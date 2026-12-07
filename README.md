# ProtoXen Comment Control

A lightweight, zero-bloat comment governance, invisible anti-spam shield, and privacy optimization plugin for WordPress. Crafted and maintained by [ProtoXen](https://protoxen.com/).

- **Official Product Page**: [https://protoxen.com/products/comment-control/](https://protoxen.com/products/comment-control/)
- **Documentation**: [https://protoxen.com/docs/comment-control/](https://protoxen.com/docs/comment-control/)
- **Author Website**: [https://protoxen.com/](https://protoxen.com/)

## Overview

Most comment and anti-spam plugins for WordPress inject heavy JavaScript frameworks, load remote CSS, create complex custom database tables, and degrade your Google Core Web Vitals.

**ProtoXen Comment Control** takes the opposite approach:
- **0 KB Frontend Assets**: No JavaScript, no CSS loaded on visitor pages.
- **Single Database Option**: Clean storage in WordPress standard options.
- **Native WordPress Hooks**: Seamlessly integrates into core discussion filters.

## Features

- **Global Killswitch**: Turn off comments and discussion templates site-wide with a single toggle.
- **Automatic Page & Attachment Protection**: Force-disable comments on standard Pages and Media Attachments.
- **Custom Post Type Selector**: Selectively disable comments across custom post types.
- **Auto-Close by Publication Age**: Automatically close comments on older posts (e.g. after 60 days).
- **Character Budget Enforcer**: Set minimum and maximum comment lengths.
- **Semantic Honeypot**: Traps automated bots invisibly without annoying CAPTCHAs.
- **Cryptographic Speed Trap**: Rejects instant bot submissions while allowing genuine human comments.
- **Author URL Stripper**: Completely removes the "Website" URL input field, eliminating backlink spam.
- **Link Gatekeeper**: Limit the maximum number of URLs allowed per comment or force multi-link submissions into moderation.
- **IP Address Anonymizer**: Replaces commenter IP addresses with `127.0.0.1` before saving to the database (other comment fields such as name, email, and comment content are still stored by WordPress).
- **SEO Crawl Budget Saver**: Canonical 301 redirects for `?replytocom` query loops.

## Installation

1. Upload the `protoxen-comment-control` folder to your `/wp-content/plugins/` directory.
2. Activate the plugin through the WordPress admin dashboard (`Plugins > Installed Plugins`).
3. Access configuration via **Settings > Comment Control**.

## License

This project is open-source software licensed under the [GPLv2 or later](LICENSE.txt).
