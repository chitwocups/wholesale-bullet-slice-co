# Wholesale Bullet Slice Co. — Preview Site

Static HTML preview of the Wholesale Bullet Slice Co. wholesale ordering site, built on the Bold Industrial CRO design direction. Designed to be reviewed by stakeholders, then ported into a Shopify theme for production.

## What's in this folder

```
Wholesale Bullet Slice Co./
├── index.html                     # Homepage
├── shop.html                      # All products grid
├── collection-pistol.html         # Pistol calibers
├── collection-rifle.html          # Rifle calibers
├── collection-shotgun.html        # Shotgun slices
├── collection-sampler.html        # Sampler packs + bulk pallets
├── product.html                   # Product detail page (template)
├── about.html                     # Family story / brand
├── method.html                    # Proprietary cut method
├── wholesale.html                 # Wholesale apply form
├── faq.html                       # Full FAQ
├── contact.html                   # Contact form
├── cart.html                      # Cart page (with sample items)
├── account.html                   # Sign in / register
├── shipping.html                  # Shipping & returns policy
├── privacy.html                   # Privacy policy (placeholder)
├── terms.html                     # Terms of service (placeholder)
│
├── styles.css                     # Shared site stylesheet
├── assets/
│   ├── logo.png                   # Brand logo (drop the file here)
│   └── README.txt
│
├── preview/                       # Design exploration — for reference
│   ├── gallery.html               # Original 4-direction comparison
│   ├── mobile-preview.html        # iPhone-frame previews
│   ├── mockup-1-heritage.html
│   ├── mockup-2-catalog.html
│   ├── mockup-3-bold.html         # Original Bold Industrial
│   ├── mockup-3a-cro.html         # CRO variation (this site is built on this)
│   ├── mockup-3b-premium.html     # Premium variation
│   └── mockup-4-market-leader.html
│
├── README.md                      # This file
└── DEPLOY-GITHUB-PAGES.md         # Step-by-step deploy guide
```

## How to view it locally

Just double-click `index.html` and it'll open in your default browser. Click around — every internal link works. All forms show success states (no real backend hooked up yet).

## How to share it with stakeholders

1. Quickest: drag the entire folder onto [https://app.netlify.com/drop](https://app.netlify.com/drop) — gets a public URL in 30 seconds, no account needed.
2. Long-term: deploy to GitHub Pages — see [`DEPLOY-GITHUB-PAGES.md`](DEPLOY-GITHUB-PAGES.md) for step-by-step instructions.

## What works in the preview vs. what's mocked

**Works:**
- All page navigation
- Sticky CTA bar follows the scroll
- Live ticker animation on the homepage
- Image gallery on product page (click thumbnails)
- Tab switching on product page (Description / Specs / Reviews / Shipping)
- FAQ accordion expand/collapse
- Quantity controls on product and cart pages
- Form submissions show success messages
- Mobile responsive (try it at iPhone width via Chrome DevTools)

**Mocked (needs real backend for production):**
- Cart doesn't actually persist between pages — preloaded with 3 sample items on `cart.html`
- Account sign-in is a placeholder form (no real authentication)
- Form submissions show success but don't actually email anyone
- Search bar in shop is visual only
- Bulk discount calculations on `cart.html` are hardcoded for the sample cart

## Migrating to Shopify

The HTML is structured to translate cleanly into Shopify Dawn theme sections. Each `<section>` is tagged with `data-shopify="..."` attributes that map 1:1 to standard section types:

- `data-shopify="image-banner"` → image-banner.liquid
- `data-shopify="featured-collection"` → featured-collection.liquid
- `data-shopify="collection-list"` → collection-list.liquid
- `data-shopify="multicolumn"` → multicolumn.liquid
- `data-shopify="rich-text"` → rich-text.liquid
- `data-shopify="testimonials"` → custom section
- `data-shopify="newsletter"` → newsletter.liquid

Migration path:
1. Set up a fresh Shopify store with the Dawn theme
2. Upload `assets/logo.png` to theme assets
3. Recreate each section in the Shopify theme editor or as Liquid templates
4. Import product catalog (start with the calibers shown in `shop.html`)
5. Configure bulk discount tiers (10% at 100, 18% at 500, 25% at 2,000)
6. Hook up payments (Shopify Payments / PayPal / Apple Pay)

## Customization checklist before launch

- [ ] Replace placeholder phone (555) 123-4567 with the real number
- [ ] Replace placeholder email `hello@wholesalebulletslice.co` with the real email
- [ ] Replace placeholder shop address with the real address
- [ ] Add real product photos (currently using competitor photos as placeholders)
- [ ] Have a lawyer review `privacy.html` and `terms.html`
- [ ] Set up real bulk discount logic in Shopify
- [ ] Configure Shopify Payments
- [ ] Connect a domain (e.g., wholesalebulletslice.co)
- [ ] Set up email forwarding for the contact form
- [ ] Replace placeholder reviews with real Google/Etsy/Yelp imports

## Design system

- **Typography:** Anton (display, all caps), Archivo (body), JetBrains Mono (specs, eyebrow text)
- **Colors:** Black `#0d0e0f`, Brass `#c69947`, Rust `#a83a1a`, Paper `#faf7ef`
- **Layout:** 1320px container, mobile-first responsive

## Questions

For the Bold Industrial CRO design rationale and what each conversion element does, see `preview/gallery.html` (the original 4-direction comparison and notes).
