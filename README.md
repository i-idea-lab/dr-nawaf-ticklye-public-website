# Dr Nawaf's Dental Clinic — Public Website

Static multi-page website for **Dr Nawaf's Dental Clinic** (Mahim West, Mumbai), deployed via **GitHub Pages** from the `main` branch.

- **Repository:** `https://github.com/i-idea-lab/dr-nawaf-ticklye-public-website.git`
- **Live Site:** `https://i-idea-lab.github.io/dr-nawaf-ticklye-public-website/`

---

## Tech Stack & Local Setup

- **Plain HTML5, CSS3, and Vanilla JavaScript** — no framework, no bundler, no `npm install`, and no `.env` file required.
- **External CDNs:**
  - Google Fonts (`Plus Jakarta Sans`)
  - Font Awesome `6.4.0`
  - GSAP `3.12.2` (and `ScrollTrigger` on `index.html`)

### Setup on a New Machine
1. Clone the repository:
   ```bash
   git clone https://github.com/i-idea-lab/dr-nawaf-ticklye-public-website.git
   ```
2. Open the cloned folder as your active workspace/project in Antigravity (or any editor).
3. Preview locally by opening `index.html` in a browser (or using a local static server).
4. Commit and push changes to `main` — GitHub Pages automatically rebuilds in ~1–2 minutes.

---

## Project Structure

| File | Purpose |
| :--- | :--- |
| `index.html` | Homepage: Hero banner with GSAP drifting interactive tooth, About summary, 360° Smile Defense Standard (ScrollTrigger), static Google Reviews, and quick contact banner |
| `about.html` | Meet Dr. Nawaf (BDS), clinical philosophy, **9 Key Areas of Expertise**, and Core Clinical Commitments |
| `services.html` | Detailed cards for all **9 dental services** (kept in sync with `about.html` expertise items) |
| `gallery.html` | Interactive Before & After comparison sliders + 6 clinic photo gallery categories with carousel lightbox |
| `faqs.html` | 7 FAQ accordion items |
| `contact.html` | Clinic working hours, emergency helpline, address/landmarks, Google Maps embed, prefilled WhatsApp button, and WhatsApp inquiry form |
| `appointment.html` | Appointment booking form with past-date validation and direct WhatsApp request submission |
| `style.css` | Shared stylesheet for all 7 pages |
| `script.js` | Shared JavaScript: mobile nav toggle, GSAP animations, before/after slider, FAQ accordion, gallery lightbox, date validation, and WhatsApp form handlers |

---

## Clinic Details

- **Clinic Name:** Dr Nawaf's Dental Clinic
- **Address:** Dr. Nawaf’s Dental Clinic, 1st floor, Royal Heights, Above Proheal Medical Centre, Opposite Mumtaz Mahal, Wanjawadi, Mahim West, Mumbai, 400016
- **Nearby Landmarks:** 2 mins walk from Shitla Devi Metro Station (Aqua Line); Opposite Mumtaz Mahal, Wanjawadi; 5 mins walk from Mahim Railway Station (West)
- **Phone / WhatsApp:** `+91 8108736216`
- **Email:** `drnawafvazir28@gmail.com`
- **Working Hours:** Wednesday – Monday: `4:00 PM – 10:00 PM` | Tuesdays: `Closed`
- **Google Maps:** `https://www.google.com/maps/place/Dr+Nawaf's+Dental+Clinic/@19.037742,72.8371164,17z/data=!4m6!3m5!1s0x3be7c9e8d3d8e7bb:0x14280e0d485503d!8m2!3d19.0377369!4d72.8396913!16s%2Fg%2F11s9b_9r87`

---

## Key Implementation Notes & Conventions

- **Navigation Sync:** All 7 HTML pages share the same navbar and footer structure (`Home`, `Meet Dr. Nawaf`, `Services`, `Photo Gallery`, `FAQs`, `Contact Us`, `Book an Appointment`). Keep them in sync if nav items change.
- **Forms & WhatsApp Integration:** Both `contact.html` and `appointment.html` forms store submissions in `localStorage` and immediately open `https://wa.me/918108736216?text=...` in a new tab using `\u{...}` Unicode escape sequences for emojis so encoding is never corrupted.
- **Formspree (Parked):** Server-side email/form submission via Formspree was discussed and intentionally parked for a later phase.
- **Google Reviews:** Uses static HTML on `index.html` with real pasted patient reviews rather than a third-party widget.
- **Hero Interactive Tooth:** Background tooth (`#bgDriftingTooth`) starts at center-right and orbits the hero perimeter; `.hero-content` uses `pointer-events: none` (with `pointer-events: auto` on buttons/links/cards) so clicks pass through empty/text areas to trigger the horizontal 360° `rotationY` spin and aura burst.

---

## Pre-Go-Live Checklist

- **Production Domain:** `https://drnawafdentalclinic.com`

### 1. Branding & Media Assets
- [x] Official clinic logo finalized (using the Font Awesome tooth emblem across all 7 HTML pages).
- [x] Downloaded all remaining stock photos locally into `images/stock/` (zero external Unsplash references remain).
- [ ] Add the clinic's official Instagram profile URL to the footer Instagram icon (`href="#"`) across all 7 HTML pages.
- [ ] Replace the 4 remaining stock photos in `images/stock/` (`doctor-placeholder.jpg`, `clinic-setup.jpg`, `patient-smile.jpg`, `patient-seating.jpg`) with the owner's real photos once received. *(Note: `Nawaf Profile Pic.jpeg` is in the local folder, untracked in Git.)*

### 2. Technical SEO (`https://drnawafdentalclinic.com`)
- [x] Add unique `<meta name="description">` tags on all 7 HTML pages.
- [x] Add `<link rel="canonical" href="...">` tags on all 7 HTML pages pointing to the final domain.
- [x] Add Open Graph (`og:*`) and Twitter Card (`twitter:*`) meta tags for clean social/WhatsApp link previews.
- [x] Create and add `sitemap.xml` and `robots.txt` at the project root.

### 3. AEO & GEO (`https://drnawafdentalclinic.com`)
- [x] Add `Dentist` / `MedicalClinic` / `LocalBusiness` JSON-LD Schema.org structured data (address, coordinates/Maps URL, opening hours, phone, services) on `index.html`.
- [x] Add `FAQPage` JSON-LD Schema.org structured data on `faqs.html`.
- [x] Add `Person` / practitioner JSON-LD Schema.org structured data for Dr. Nawaf on `about.html`.
- [x] Add `llms.txt` at the root for AI search crawlers.

### 4. Domain, HTTPS & Launch Verification
- [x] Configure Hostinger DNS (`4` GitHub Pages `A` records + `www` `CNAME`) and link `drnawafdentalclinic.com` in GitHub Pages (`CNAME` file added).
- [ ] Enable **Enforce HTTPS** in GitHub repo **Settings → Pages** once SSL certificate provisioning completes.
- [ ] Verify `https://drnawafdentalclinic.com` loads over HTTPS (and `www.drnawafdentalclinic.com` redirects cleanly).
- [ ] Submit `https://drnawafdentalclinic.com/sitemap.xml` to Google Search Console and update the clinic's Google Business Profile website link to `https://drnawafdentalclinic.com/`.
- [ ] Optional: Add Formspree backend submission alongside WhatsApp, or a floating sticky WhatsApp/Call button across all pages.
