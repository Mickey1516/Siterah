# Siterah

A minimal online storefront for **Siterah**, a clothing label inspired by the meaning of its name: *stars*. The site uses a black-and-ivory visual palette and presents the brand's current hoodie and T-shirt collection. it's made by kavi

## Overview

Siterah is currently operating in Pakistan. Customers can browse the available pieces, choose product options, add items to a shopping bag, and prepare an order through WhatsApp.

### Current products

- **Insha Ji Hoodie** - black hoodie with Urdu lettering across the chest and roses climbing the sleeve.
- **Siterah Limited Edition T-Shirt** - available in black and white, featuring a brushstroke star on the back and the line “If it’s meant to be it’ll be”.

### Store features

- Product image galleries using the images included in the page.
- Size selection: S, M, L and XL.
- Black and white colour selection for the T-shirt.
- Shopping bag with the ability to remove items.
- WhatsApp order preparation with the customer's name, phone number, city, delivery address, and selected products/options.
- Configurable product names, descriptions, prices, currency, WhatsApp number and store note.
- A built-in shop editor available through the `#edit` URL hash.
- Responsive layout for desktop and mobile screens.

> Product prices are currently unconfigured. When a price is not set, the site displays “Price confirmed on WhatsApp”. Add confirmed prices through the shop editor when they are available.

## Technology

This is a self-contained static website built with:

- HTML
- CSS
- Vanilla JavaScript

There is no framework, package manager, database or build step. Product photographs are embedded in the HTML file, so there are no separate image assets to upload. The site loads **Cormorant Garamond** and **Jost** from Google Fonts; the default fallback fonts are used if Google Fonts cannot be reached.

## Run locally

1. Download or clone this repository.
2. Open `index.html` in a modern web browser.

No installation or build command is required.

## Configure the shop

1. Open the deployed website and add `#edit` to the end of its URL. For example: `https://your-domain.com/#edit`.
2. Update the available fields, such as the WhatsApp number, currency, product names, descriptions and prices.
3. Select **Download updated website**.
4. Replace the existing `index.html` on your host with the downloaded file.

The shop editor runs in the browser and creates a new HTML file. It is not a secure, server-side administrator system, and it does not save changes to a database automatically. Anyone who knows the `#edit` URL can access the editor, so do not treat it as a protected admin panel.

## WhatsApp ordering

Customers select a product size and, for the T-shirt, a colour. They then add the item to the bag and complete the checkout details. The website creates a WhatsApp message and opens WhatsApp with the order information filled in. **The customer must send the message in WhatsApp to submit the order.**

The WhatsApp destination and currency are stored in the page's configuration. Keep the destination number in the international format expected by WhatsApp's `wa.me` links, using digits only and including the country code.

## Deployment

The website can be hosted on any static web host.

- Keep the main file named `index.html`.
- Upload it to the root of the site's publishing directory.
- No server-side runtime or build command is needed.

For a GitHub-connected deployment platform, import this repository and configure it as a static site with the repository root as the output directory. Leave the build command empty when the platform permits it.

## Important notes

- Siterah currently serves customers in Pakistan and uses PKR.
- Shipping, returns, exchanges and privacy policies have not yet been published. Add confirmed policy information before presenting it as store policy.
- Do not add unconfirmed prices, fabric specifications, garment measurements, delivery promises, reviews or customer testimonials.
- The checkout prepares an order in WhatsApp; it does not process online payments or confirm an order automatically.

## Social

- Instagram: [@siterah.pk](https://instagram.com/siterah.pk)

---

© Siterah. All rights reserved.
