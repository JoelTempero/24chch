# 24CHCH - Christchurch 24 Hour Film Festival

## Overview
- **Client**: 24CHCH
- **Type**: Static multi-page website
- **Status**: Pre-event build for 24CHCH27 (5-6 March 2027)
- **URL**: https://24chch.nz

## Playbooks In Use
Read these from the Brain folder at session start. Do not copy into this project.
Brain location: `D:/Sidequest Digital/Dev Projects/Brain/`

- `JoelTempero.md` — working profile (always)
- `TokenDiscipline.md` — token cost hygiene (always)
- `DesignSystem.md` — design contract workflow
- `SEO.md` — SEO workflow
- `Deployment.md` — deployment workflow

## Tech Stack
- **Frontend**: Vanilla HTML, CSS, JavaScript
- **Backend**: None (static site)
- **Database**: None
- **Hosting**: GitHub Pages (CNAME: 24chch.nz)

## Build & Dev Commands
- Dev server: Open HTML files directly or use Live Server
- Build: N/A (no build step)
- Deploy: Push to `main` branch (GitHub Pages)

## Code Conventions
- Single `styles.css` for all styling
- Single `script.js` for all JS
- Google Fonts: Bebas Neue, Space Grotesk, Inter
- Mobile-first responsive design
- Pages: index.html, about.html, 2026.html, 2023.html, screening.html, rules.html, advice.html, handin.html

## Current Progress
- Full multi-page site built with nav, hero, countdown timer
- 2023 films gallery page
- Screening, rules, advice, and hand-in pages
- Sponsor logos added to homepage hero
- Judges section and prize sponsors added to About page
- Sign-up form (Google Forms) and ticket link (Little Andromeda) integrated
- OG social preview image added to all pages (assets/images/og-image.png)
- 2026 films page created with results, homepage updated for post-event
- Nav/footer updated across all pages for post-event state
- All special award videos now have embeds (PLANETSOCKSFILMS added for Tea Leaves)
- Homepage + screening page rolled over to 2027; all signup form links revoked

## Next Steps
- [ ] Roll remaining pages over to 2027 (about, rules, advice, handin still reference 2026 dates/details)
- [ ] Re-enable signups when the 2027 Google Form is ready (replace .cta-disabled spans with live CTA buttons)
- [ ] Confirm screening venue, then update screening.html WHERE + ticket pricing/link
- ~~Add remaining 2026 films~~ closed off 2026-09-06 - 5 teams never submitted

## Session Log
### 2026-09-06
- Closed off 2026 film chasing (5 teams never submitted, not pursuing)
- Homepage: title -> 24CHCH27, added "Save The Date 5-6 MARCH 2027", removed Otautahi badge, 48Hours CTA, both Watch 2026 Films buttons
- Screening: WHEN -> 7pm Sat 6 March 2027, WHERE -> To Be Confirmed, removed BUY TICKETS button + tickets FAQ (dead 24chch26 Little Andromeda link)
- Revoked every Google Form signup link sitewide - 6 CTA buttons now read "SIGNUPS FOR 2027 COMING SOON" (disabled spans), 7 footer Register links -> plain text
- Added .cta-disabled + .footer-muted to styles.css; reworded about.html signup FAQ
- Committed .gitignore (was untracked)

### 2026-06-01
- Added "Sex Cops: The Elite Branch of the Super Police" by NO FAT CHICKS (FqvEaODslhs) to 2026 films grid
- 5 teams still pending video submissions

### 2026-05-05
- Replaced placeholder for "BEST USE OF (TEA) LEAVES" — team is PLANETSOCKSFILMS (not InvercargillFoxFilms)
- Added YouTube embed (wXE2PqD5EYY), deployed to live

### 2026-03-31
- Created 2026.html films page with winner, runner up, 6 special awards, 11 other films
- One placeholder card for InvercargillFoxFilms (BEST USE OF (TEA) LEAVES) — awaiting video
- Updated homepage hero: removed countdown/sign-up, replaced with "SEE YOU NEXT YEAR!" + 48Hours CTA
- Updated nav on all 8 pages: added 2026 Films link, removed Sign Up/Tickets CTAs
- Updated footer on all pages: "Connect" → "Films" column with 2026 + 2023 links
- Added 2 late-submission films (Felix's Normal Team, Lil Bean Supreme)

### 2026-03-18
- Created OG preview image (1200x630) matching hero branding
- Added og:image and twitter:card meta tags to all 7 pages

## Key Decisions
- Static site approach (no framework) for simplicity and fast GitHub Pages hosting

## Known Issues
- None currently tracked
