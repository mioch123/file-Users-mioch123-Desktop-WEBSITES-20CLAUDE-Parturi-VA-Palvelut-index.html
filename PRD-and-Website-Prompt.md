# PRD & Website Prompt
## Client: T:mi V-A Palvelut — Parturi Ilman Ajanvarausta
### Owner: Ville Aaltonen | Turku, Finland

---

---

# PART 1 — PRODUCT REQUIREMENTS DOCUMENT (PRD)

---

## 1. Business Overview

| Field | Detail |
|---|---|
| Legal name | T:mi V-A Palvelut, Ville Aaltonen |
| Trading name | Parturi Ilman Ajanvarausta |
| Business ID | 1440254-5 |
| Owner | Ville Aaltonen |
| Founded | January 30, 1998 |
| Location | Rauhankatu 17, 20100 Turku, Finland |
| Phone | +358 40 550 0495 |
| Email | TBD (not publicly listed) |
| Current website | None |
| Social media | None |

**About the business:**
A long-standing (28+ years) solo-operated barber shop in central Turku. The trading name "Parturi Ilman Ajanvarausta" translates to "Barber Without Appointment" — historically a walk-in shop. The business has zero digital footprint beyond basic directory listings, making a professional website the primary digital growth lever.

---

## 2. Project Objective

Build a clean, professional, bilingual (Finnish + English) website for Parturi Ilman Ajanvarausta that:
- Establishes a credible online presence
- Communicates services and pricing clearly
- Shows opening hours and location
- Introduces optional online booking / appointment scheduling
- Reflects a trustworthy, experienced local barber brand

---

## 3. Target Audience

| Segment | Description |
|---|---|
| Primary | Local Turku residents, men aged 18–55, looking for a reliable walk-in barber |
| Secondary | Tourists and visitors in the Turku city centre |
| Tertiary | Students (Turku has large university population, Rauhankatu is close to centre) |

---

## 4. Goals & Success Metrics

| Goal | Metric |
|---|---|
| Increase discoverability | Appear on Google Maps/Search for "parturi Turku" queries |
| Reduce phone enquiries | FAQs, hours & pricing visible on site |
| Enable online bookings | At least 10 online bookings/month within 3 months |
| Build trust | Professional design, testimonials/reviews section |

---

## 5. Scope

### In Scope
- Single-page or minimal multi-page website (5 sections max)
- Bilingual: Finnish (primary) + English toggle
- Booking / scheduling widget or form
- Mobile-first responsive design
- Google Maps embed
- SEO meta tags (Finnish local SEO)
- Contact section with phone, address, hours
- Services + pricing table
- Simple About section (Ville's story, 28 years experience)
- Social media links section (placeholder for future accounts)

### Out of Scope
- E-commerce / product sales
- Customer accounts or CRM
- Blog or news section
- Native mobile app

---

## 6. Pages / Sections Structure

```
Home (Hero)
  └── Tagline + CTA (Book / Walk in)

Services & Pricing
  └── Service list with prices (to be confirmed with Ville)

Booking
  └── Online booking widget (Calendly, Timma, or Fresha integration)
  └── Walk-in note: "Walk-ins always welcome"

About
  └── Ville's story, 28 years in Turku, philosophy

Location & Hours
  └── Opening hours table
  └── Google Maps embed (Rauhankatu 17, Turku)

Contact
  └── Phone, address, email
  └── Simple contact form
```

---

## 7. Design Requirements

| Attribute | Direction |
|---|---|
| Tone | Professional, masculine, clean, trustworthy |
| Style | Modern barbershop aesthetic — dark tones or neutral palette (white/cream + charcoal/black + a single warm accent like gold or deep red) |
| Typography | Strong serif or clean sans-serif for headings; legible body font |
| Imagery | Barbershop interior, tools, clean cuts — stock photography acceptable for launch |
| Layout | Grid-based, generous whitespace, no clutter |
| Mobile | Mobile-first, fully responsive |
| Accessibility | WCAG 2.1 AA compliant |

---

## 8. Technical Requirements

| Requirement | Detail |
|---|---|
| Tech stack | HTML/CSS/JS static site OR WordPress/Webflow for easy client editing |
| Hosting | Suggested: Finnish hosting (e.g., Louhi, Zoner) or Netlify/Vercel |
| Domain | Suggested: `parturiturku.fi` or `villeaaltonen-parturi.fi` |
| Booking | Fresha (free for solo barbers, Finnish market supported) OR Timma.fi (Finnish booking platform) |
| Language toggle | Finnish default, English flag toggle |
| SEO | Meta title/description, OpenGraph tags, structured data (LocalBusiness schema) |
| Analytics | Google Analytics 4 or Plausible |
| GDPR | Cookie consent banner (Finnish law compliance) |

---

## 9. Booking & Scheduling Logic

**Recommendation:** Integrate [Fresha](https://www.fresha.com) or [Timma.fi](https://timma.fi).

- Fresha is free for solo practitioners, widely used in Finland, and embeds directly in websites
- Timma.fi is a Finnish-native platform with local support
- Keep walk-in as the primary mode — online booking as an added convenience option
- Show real-time availability if the platform supports it
- Booking CTA should appear in Hero, Services, and a dedicated Booking section

---

## 10. Content Requirements (to collect from Ville)

- [ ] Service list and prices
- [ ] Opening days and hours
- [ ] Email address
- [ ] Photo of shop / Ville (optional but recommended)
- [ ] Short personal bio / about text
- [ ] Preferred booking platform
- [ ] Domain preference

---

## 11. Timeline (Suggested)

| Phase | Task | Duration |
|---|---|---|
| 1 | Content collection from Ville | 1 week |
| 2 | Design mockup (Figma or wireframes) | 3–5 days |
| 3 | Development | 1–2 weeks |
| 4 | Review + revisions | 3–5 days |
| 5 | Launch + Google Business setup | 1–2 days |

---

---

# PART 2 — WEBSITE GENERATION PROMPT

> Use this prompt with Claude, GPT-4, Cursor, v0.dev, or any AI website builder to generate the full website.

---

## PROMPT (Copy and use directly):

```
You are a professional web designer and developer. Build a complete, production-ready single-page website for a Finnish barber shop.

---

BUSINESS DETAILS:
- Business name: Parturi Ilman Ajanvarausta
- Owner: Ville Aaltonen
- Legal name: T:mi V-A Palvelut, Ville Aaltonen
- Address: Rauhankatu 17, 20100 Turku, Finland
- Phone: +358 40 550 0495
- Founded: 1998 (28 years of experience)
- Type: Solo-operated walk-in barber shop in central Turku

---

LANGUAGE:
- Primary language: Finnish
- Include an English language toggle button in the navigation
- All static text should have both FI and EN versions

---

DESIGN REQUIREMENTS:
- Style: Modern, clean, masculine barbershop aesthetic
- Color palette: Deep charcoal (#1a1a1a) background sections alternating with off-white (#f5f0eb), gold accent (#c9a84c) for CTAs and highlights
- Typography: Use Google Fonts — "Playfair Display" for headings, "Inter" for body text
- Layout: Full-width sections, generous whitespace, centered content, max-width 1100px container
- Mobile-first responsive design, hamburger menu on mobile
- Smooth scroll behavior
- Subtle fade-in animations on scroll (Intersection Observer)

---

SECTIONS TO BUILD (in order):

1. NAVIGATION
   - Logo/wordmark: "Parturi Ilman Ajanvarausta" in Playfair Display
   - Links: Palvelut | Varaa aika | Tietoa | Sijainti | Yhteystiedot
   - Language toggle: FI | EN flag buttons (top right)
   - Sticky on scroll, collapses to hamburger on mobile

2. HERO SECTION
   - Full-viewport height
   - Dark background with subtle texture or barbershop image overlay (use a CSS gradient overlay)
   - Heading (FI): "Ammattitaitoinen parturi Turun sydämessä"
   - Heading (EN): "Expert barbering in the heart of Turku"
   - Subheading (FI): "Yli 28 vuoden kokemus. Käynti ilman ajanvarausta aina tervetullut."
   - Subheading (EN): "Over 28 years of experience. Walk-ins always welcome."
   - Two CTA buttons: "Varaa aika" (Book online — gold button) and "Katso palvelut" (View services — outline button)

3. SERVICES & PRICING SECTION
   - Section title (FI): "Palvelut & Hinnat" / (EN): "Services & Pricing"
   - Display as a clean card grid (2 columns desktop, 1 column mobile)
   - Include these placeholder services (mark them as "Hinnat vahvistettava" — prices TBC):
     * Miesten hiustenleikkaus / Men's Haircut — €XX
     * Parranajo / Classic Shave — €XX
     * Hiustenleikkaus + Parta / Haircut + Beard — €XX
     * Lasten hiustenleikkaus / Children's Haircut — €XX
     * Partamuotoilu / Beard Trim & Shape — €XX
   - Add a note: "Hinnat vahvistettava — ota yhteyttä" / "Prices to be confirmed — contact us"
   - Each card has an icon (scissors, razor, etc. — use SVG icons or Font Awesome)

4. BOOKING SECTION
   - Section title (FI): "Varaa aika" / (EN): "Book an Appointment"
   - Explanatory text (FI): "Varaa aika helposti verkossa tai tule suoraan liikkeeseen — käynti ilman ajanvarausta on aina tervetullut."
   - Explanatory text (EN): "Book online for convenience, or simply walk in — we welcome walk-ins at any time."
   - Embed a Fresha booking widget (placeholder iframe with a note: "INSERT FRESHA OR TIMMA BOOKING WIDGET EMBED CODE HERE")
   - Alternative: a simple booking inquiry form with fields: Name, Phone, Service, Preferred date/time, Message — styled cleanly
   - Below the form, show a "Tai soita meille" / "Or call us" section with the phone number prominently displayed: 040 550 0495

5. ABOUT SECTION
   - Section title (FI): "Tietoa meistä" / (EN): "About Us"
   - Two-column layout (desktop): left = text, right = image placeholder
   - Text (FI): "Parturi Ilman Ajanvarausta on Ville Aaltosen omistama ja pyörittämä parturiliike Turun ydinkeskustassa. Ville on palvellut turkulaisia asiakkaitaan vuodesta 1998 lähtien — yli neljännesvuosisadan ammattitaidolla. Uskomme rehelliseen käsityöhön, henkilökohtaiseen palveluun ja siihen, että jokainen asiakas lähtee tyytyväisenä."
   - Text (EN): "Parturi Ilman Ajanvarausta is a barber shop owned and run by Ville Aaltonen in the heart of Turku city centre. Ville has been serving customers since 1998 — over a quarter century of professional craftsmanship. We believe in honest work, personal service, and making sure every customer leaves satisfied."
   - Image placeholder: styled div with barbershop icon or placeholder text "Kuva parturista"

6. OPENING HOURS & LOCATION SECTION
   - Section title (FI): "Aukioloajat & Sijainti" / (EN): "Hours & Location"
   - Two columns: left = hours table, right = Google Maps embed
   - Hours table (FI/EN) — mark as placeholders (TBC from owner):
     * Maanantai / Monday: 09:00–18:00
     * Tiistai / Tuesday: 09:00–18:00
     * Keskiviikko / Wednesday: 09:00–18:00
     * Torstai / Thursday: 09:00–18:00
     * Perjantai / Friday: 09:00–17:00
     * Lauantai / Saturday: 09:00–15:00
     * Sunnuntai / Sunday: Suljettu / Closed
   - Note below: "Käynti ilman ajanvarausta aina tervetullut aukioloaikoina."
   - Google Maps embed: coordinates for Rauhankatu 17, 20100 Turku (lat: 60.4518, lng: 22.2666)
   - Embed code: <iframe src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d1912.3!2d22.2666!3d60.4518!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x0%3A0x0!2zNjDCsDI3JzA2LjUiTiAyMsKwMTUnNTkuOCJF!5e0!3m2!1sfi!2sfi!4v1" style="border:0; width:100%; height:350px;" loading="lazy"></iframe>

7. CONTACT SECTION
   - Section title (FI): "Yhteystiedot" / (EN): "Contact"
   - Display cleanly:
     * Puhelin / Phone: 040 550 0495
     * Osoite / Address: Rauhankatu 17, 20100 Turku
     * Sähköposti / Email: [placeholder — to be added]
   - Social media icons row (Instagram, Facebook) — greyed out with tooltip "Tulossa pian / Coming soon"
   - Simple contact form: Name, Email, Message, Send button

8. FOOTER
   - Dark background
   - Left: Logo + tagline
   - Center: Quick navigation links
   - Right: Address + phone
   - Bottom bar: "© 2024 T:mi V-A Palvelut, Ville Aaltonen | Y-tunnus: 1440254-5"
   - GDPR cookie notice link

---

TECHNICAL REQUIREMENTS:
- Pure HTML5 + CSS3 + vanilla JavaScript (no frameworks required)
- All CSS in a single <style> block or external stylesheet
- Google Fonts loaded via @import
- Font Awesome 6 for icons (CDN link)
- Smooth scroll: html { scroll-behavior: smooth; }
- Intersection Observer for fade-in animations
- Language toggle: use data-fi and data-en attributes on all text elements, toggle with a JS function
- Google Analytics 4 placeholder: add a comment "<!-- INSERT GA4 TAG HERE -->"
- Meta tags: title, description, keywords (Finnish SEO), OpenGraph
- JSON-LD structured data for LocalBusiness schema:
  {
    "@context": "https://schema.org",
    "@type": "HairSalon",
    "name": "Parturi Ilman Ajanvarausta",
    "alternateName": "T:mi V-A Palvelut, Ville Aaltonen",
    "telephone": "+358405500495",
    "address": {
      "@type": "PostalAddress",
      "streetAddress": "Rauhankatu 17",
      "addressLocality": "Turku",
      "postalCode": "20100",
      "addressCountry": "FI"
    },
    "foundingDate": "1998",
    "description": "Ammattitaitoinen parturiliike Turun ydinkeskustassa. Käynti ilman ajanvarausta aina tervetullut."
  }

---

OUTPUT:
Produce a single complete index.html file with all CSS and JS inline (or clearly separated stylesheet and script files). The site must be fully functional when opened in a browser with no build step required.
```

---

## Notes for Implementation

1. **Booking platform:** Register Ville on [Fresha.com](https://www.fresha.com) (free) or [Timma.fi](https://timma.fi) before launch. Get the embed code and replace the placeholder in the Booking section.
2. **Google Business Profile:** Claim and verify the Google Business Profile for the shop at the same time as the website launch to maximize local SEO benefit.
3. **Prices:** Confirm all prices with Ville before removing the "TBC" placeholders.
4. **Hours:** Confirm opening hours — the table above uses common Finnish barbershop hours as placeholders.
5. **Photography:** Even one or two real photos of the shop interior or Ville at work will significantly increase trust and conversion.
6. **Domain:** Purchase a `.fi` domain for best local SEO. Suggested: `parturiilmanajanvarausta.fi` or `villeaaltonen.fi`

---

*Document created: March 2026*
*Research basis: Finnish business registries (Finder.fi, Fonecta, Asiakastieto), public directory data*
