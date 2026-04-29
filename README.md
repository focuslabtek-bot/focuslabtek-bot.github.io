# Corporate Breathwork Website

A clean, professional static site for a corporate breathwork facilitator. Built with pure HTML5, CSS3, and vanilla JS. No frameworks, no build tools, no dependencies.

**Live URL (once deployed):** `https://focuslabtek-bot.github.io`

---

## File Structure

```
breathwork-site/
├── index.html           → Home
├── about.html           → About / Meet [Facilitator]
├── corporate.html       → Corporate Breathwork Services
├── why-breathwork.html  → Why Breathwork (business case + research)
├── testimonials.html    → Testimonials
├── faq.html             → FAQ
├── contact.html         → Contact / Book a Call
├── css/
│   └── style.css        → Shared stylesheet (all pages use this)
└── README.md            → This file
```

---

## Deploying to GitHub Pages

### First-time setup

1. Create a GitHub repository named `focuslabtek-bot.github.io`
   - (Must match the GitHub username exactly for a user/org page)

2. Clone the repo locally:
   ```bash
   git clone https://github.com/focuslabtek-bot/focuslabtek-bot.github.io.git
   cd focuslabtek-bot.github.io
   ```

3. Copy all files from `breathwork-site/` into the root of the repo:
   ```bash
   cp -r /path/to/breathwork-site/* .
   ```

4. Commit and push:
   ```bash
   git add .
   git commit -m "Initial site launch"
   git push origin main
   ```

5. Go to **Settings → Pages** in the GitHub repo and confirm:
   - Source: Deploy from a branch
   - Branch: `main` / `(root)`

6. The site will be live at `https://focuslabtek-bot.github.io` within a few minutes.

### Subsequent updates

Edit files locally, then:
```bash
git add .
git commit -m "Update: [describe your change]"
git push origin main
```

Changes go live within ~60 seconds.

---

## Before Going Live: Placeholder Checklist

Search the site files for `[YOUR` to find every placeholder. Here's the full list:

### Identity
- [ ] `[YOUR NAME]` → Replace with your name (appears in nav logo context, about bio, footers, page titles)
- [ ] `[YOUR EMAIL]` → Your professional email address
- [ ] `[YOUR PHOTO]` → Real headshot photo (replace the `placehold.co` image URLs in `index.html` and `about.html`)
- [ ] `[YOUR CITY, STATE]` → Your location on the contact page
- [ ] `[YOUR LINKEDIN URL]` → Your LinkedIn profile URL
- [ ] `[YOUR INSTAGRAM URL]` → Your Instagram URL (or remove the button)
- [ ] `[YOUR CALENDLY URL]` → Your Calendly booking link

### About page
- [ ] Fill in your real bio (the `[...]` paragraphs in `about.html`)
- [ ] Replace the 4 credential placeholders with your actual certifications
- [ ] Update the "From [BURNOUT / CHALLENGE] to Breath" section heading
- [ ] Fill in industry/background context (`[INDUSTRY]`, `[X] years`, etc.)

### Corporate page
- [ ] Update pricing ranges on the FAQ page (`$[X]`)
- [ ] Update the "Locations" quick fact if you have a specific region

### Contact page
- [ ] Replace `[YOUR_FORM_ID]` in the Formspree form action URL
  - Sign up at [formspree.io](https://formspree.io), create a form, get your ID
- [ ] Replace the Calendly placeholder div with your actual Calendly embed code

### Testimonials
- [ ] Replace all placeholder testimonials with real client quotes (get permission first!)
- [ ] Replace or remove the logo placeholder section

### SEO / Meta
- [ ] Update each page's `<title>` tag with your real name
- [ ] Update `<meta name="description">` on each page with real copy
- [ ] (Optional) Add a `favicon.ico` to the root directory
- [ ] (Optional) Add `og:image` meta tags for social sharing previews

### Legal
- [ ] Consider adding a Privacy Policy page if you're collecting form submissions
- [ ] Formspree's free plan displays their branding; upgrade if needed

---

## Optional Enhancements

- **Custom domain:** Buy a domain, add a `CNAME` file to the repo root, configure DNS. GitHub Pages docs cover this.
- **Google Analytics:** Add GA4 tracking snippet before `</head>` on each page.
- **Favicon:** Create a simple favicon at [favicon.io](https://favicon.io) and add `<link rel="icon" href="favicon.ico">` to each page's `<head>`.
- **OG image:** A 1200×630px branded image added as `og-image.jpg` and referenced in meta tags improves social sharing appearance.

---

*Built with ❤️ and good posture.*
