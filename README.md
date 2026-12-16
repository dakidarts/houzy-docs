<p align="center">
  <img src="assets/logo.svg" alt="Houzy logo" width="72" height="72">
</p>

<h1 align="center">Houzy Documentation</h1>

<p align="center"><strong>The product tour, buyer manual and operator guide for the Houzy multi-vendor real-estate platform.</strong></p>

<p align="center"><img src="assets/badges/django.svg" alt="Django 5.2"> <img src="assets/badges/python.svg" alt="Python 3.12+"> <img src="assets/badges/tests.svg" alt="Tests 780"> <img src="assets/badges/locales.svg" alt="Locales 6 + RTL"> <img src="assets/badges/editions.svg" alt="Editions 3"></p>

<p align="center">
  <a href="https://demo-houzy.dakidarts.com">Live demo</a> |
  <a href="https://houzy.dakidarts.com">Documentation site</a> |
  <a href="https://dakidarts.com/shop/houzy">Buy Houzy</a>
</p>

![Houzy public homepage](assets/shots/home.png)

## Why this manual exists

Houzy is a production-ready Django 5.2 platform for property marketplaces, new developments, home services, a goods Market, vendors, neighborhoods and a journal. Every public page is composed from CMS sections, and the staff Studio handles drafts, revisions, publishing, media, SEO, email templates, banners, payments, orders, support and analytics without editing templates.

This repository is the standalone HTML documentation site published at **https://houzy.dakidarts.com**. It ships the written manual plus a gallery of screenshots captured from the running seeded build.

## What is inside

- **Content Studio** - section library, layers, live preview, inspector, drafts, locks, revisions, publish and per-language SEO.
- **Marketplace & CMS** - listings with moderation, vendors, neighborhoods, projects, services, products, journal, search, analytics and saved workflows.
- **Email Studio** - editable transactional and notification templates, rich WYSIWYG editor, media picker, live previews, banners, video and popups.
- **Media library** - folders, variants, usage, CDN sync, S3/CloudFront delivery, trash/restore and a rich telemetry drawer.
- **Commerce** - Stripe, PayPal, Flutterwave and Paystack checkout, signed webhooks, coupons, refunds, invoices, downloads and licenses.
- **Account area** - profile photo, grouped navigation, orders, licenses, downloads, tickets, saved homes and searches.
- **Six locales** - English, French, Spanish, German, Portuguese and Arabic with RTL support.

Current edition: **dakidarts** - Dakidarts archive - LicenseHub activation, signed certificate verification and a write gate.

## Screenshot gallery

Screenshots are captured from the seeded demo using `scripts/capture_docs_shots.py` and copied into `assets/shots/` by the generator.

<table>
<tr><td><img src="assets/shots/home.png" alt="Public home" width="420"><br><strong>Public home</strong><br>Hero search, featured homes, projects, neighborhoods and the journal.</td><td><img src="assets/shots/home-dark.png" alt="Dark theme" width="420"><br><strong>Dark theme</strong><br>Every surface has a dark peer; tokens drive both.</td></tr>
<tr><td><img src="assets/shots/properties.png" alt="Property archive" width="420"><br><strong>Property archive</strong><br>Server-side filters, result counts and paginated cards.</td><td><img src="assets/shots/property-detail.png" alt="Property detail" width="420"><br><strong>Property detail</strong><br>Gallery, price, vendor card, tour booking and mortgage estimate.</td></tr>
<tr><td><img src="assets/shots/projects.png" alt="New projects" width="420"><br><strong>New projects</strong><br>Development cards with price-from, units and sales status.</td><td><img src="assets/shots/product.png" alt="Market product" width="420"><br><strong>Market product</strong><br>Gallery, price, stock, vendor and checkout.</td></tr>
<tr><td><img src="assets/shots/search.png" alt="Site search" width="420"><br><strong>Site search</strong><br>Facets by collection, counts and filtered results.</td><td><img src="assets/shots/login.png" alt="Sign in" width="420"><br><strong>Sign in</strong><br>The styled account entrance with social providers when configured.</td></tr>
<tr><td><img src="assets/shots/studio.png" alt="Content Studio" width="420"><br><strong>Content Studio</strong><br>Section list, true device preview and the field inspector.</td><td><img src="assets/shots/console.png" alt="Studio overview" width="420"><br><strong>Studio overview</strong><br>Marketplace KPIs, traffic, queues and recent activity.</td></tr>
<tr><td><img src="assets/shots/pages.png" alt="Pages" width="420"><br><strong>Pages</strong><br>Every page with its status, drafts and quick actions.</td><td><img src="assets/shots/property-edit.png" alt="Property editor" width="420"><br><strong>Property editor</strong><br>Moderation, vendor, neighborhood, amenities and lead counters.</td></tr>
<tr><td><img src="assets/shots/enquiries.png" alt="Enquiries inbox" width="420"><br><strong>Enquiries inbox</strong><br>Property and vendor leads with status pipeline.</td><td><img src="assets/shots/media.png" alt="Media library" width="420"><br><strong>Media library</strong><br>Folders, duplicate detection and generated variants.</td></tr>
<tr><td><img src="assets/shots/media-drawer.png" alt="Media details drawer" width="420"><br><strong>Media details drawer</strong><br>Telemetry, variants, usage, CDN and all asset actions in a side drawer.</td><td><img src="assets/shots/payments.png" alt="Payment providers" width="420"><br><strong>Payment providers</strong><br>Per-provider keys, webhook URLs and connection tests.</td></tr>
<tr><td><img src="assets/shots/campaign.png" alt="Campaign editor" width="420"><br><strong>Campaign editor</strong><br>Audience, content, preview and delivery stats.</td><td><img src="assets/shots/analytics.png" alt="Analytics" width="420"><br><strong>Analytics</strong><br>First-party traffic, marketplace leads and searches.</td></tr>
<tr><td><img src="assets/shots/account.png" alt="Customer account" width="420"><br><strong>Customer account</strong><br>Saved homes, orders, tickets, notifications and privacy.</td><td><img src="assets/shots/account-profile.png" alt="Account profile" width="420"><br><strong>Account profile</strong><br>Profile photo, details and marketing preferences.</td></tr>
<tr><td><img src="assets/shots/account-tours.png" alt="Account viewings" width="420"><br><strong>Account viewings</strong><br>Tours, enquiries and service briefs in one account area.</td><td><img src="assets/shots/account-wishlist.png" alt="Product wishlist" width="420"><br><strong>Product wishlist</strong><br>Market pieces saved to the signed-in account and synced across devices.</td></tr>
<tr><td><img src="assets/shots/account-security.png" alt="Account security" width="420"><br><strong>Account security</strong><br>Passkeys, authenticator app and recovery codes in the MFA overview.</td><td><img src="assets/shots/email-templates.png" alt="Email templates" width="420"><br><strong>Email templates</strong><br>Every transactional and notification email, with live previews.</td></tr>
<tr><td><img src="assets/shots/email-editor.png" alt="Email editor" width="420"><br><strong>Email editor</strong><br>Rich WYSIWYG editing with variables, images and plain-text fallback.</td><td><img src="assets/shots/banners.png" alt="Banners and popups" width="420"><br><strong>Banners and popups</strong><br>Image, video and popup campaigns with scheduling and frequency caps.</td></tr>
<tr><td><img src="assets/shots/banner-editor.png" alt="Banner editor" width="420"><br><strong>Banner editor</strong><br>Rich copy, media picker, video and popup rules.</td><td></td></tr>
</table>

## Documentation map

| Start here | Build & operate | Reference |
| --- | --- | --- |
| [Overview](overview.html) | [Features](features.html) | [Architecture](architecture.html) |
| [Getting started](getting-started.html) | [Content Studio](content-studio.html) | [Licensing](licensing.html) |
| [Installation](installation.html) | [Dashboard](dashboard.html) | [Distribution](distribution.html) |
| [Configuration](configuration.html) | [Commerce](commerce.html) | [Testing](testing.html) |
| [Deployment](deployment.html) | [Newsletter & email](newsletter.html) | [Roadmap](roadmap.html) |

## Quick start

```bash
python3 -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
python manage.py migrate
python manage.py seed_houzy
python manage.py runserver 8046
```

Open `http://127.0.0.1:8046/` or the [live demo](https://demo-houzy.dakidarts.com).

## Repository notes

- Generated by `scripts/build_documentation.py` from the Houzy application repository.
- Do not hand-edit generated HTML. Update the markdown in `docs/`, refresh screenshots with `scripts/capture_docs_shots.py`, and regenerate.
- Version 1.0.0 | 16 December 2026 | Dakidarts
