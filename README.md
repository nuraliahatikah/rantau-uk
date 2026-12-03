# Rantau UK — WEB '26 Hackathon Entry

> **Demo content — fictional organisation.** Rantau UK, its people, history, figures, venues and contact details are invented for the WEB '26 virtual hackathon. Nothing here represents a real organisation.

**Live site:** `https://YOUR-PROJECT.vercel.app` *(replace with your Vercel URL)*

A single-page landing website for **Rantau UK** (Malaysian Diaspora Network UK), built for the WEB '26 challenge: *design a website for Malaysians, leveraging AI.*

## What's on the page

| Section | What it shows |
|---|---|
| **Hero** | Tagline "Far from home, close at heart.", two calls to action, KL-to-London skyline with an animated flight path |
| **About** | What Rantau UK is, the meaning of "Rantau", key facts and the 7 regional chapters |
| **History** | Eight milestones from 1998 to 2026 on a Tube-line style timeline |
| **Vision & Mission** | Vision and mission statements, four commitments and three values |
| **Committee** | All eight committee members with role, hometown, UK base, bio and quote |
| **Flagship Event** | Festival Rantau 2027 as a boarding pass, with a live countdown, highlights, two-day programme, tickets and calls to action |
| **Get involved** | Four ways to join, a mock sign-up form and testimonials |
| **Contact / footer** | Emails, sample helpline and address, social handles (linked to `#`) and the demo disclaimer |

All content comes from the supplied `content.json`.

## Design

- **Concept:** Malaysian identity meeting UK life, in the spirit of *rantau* (living away from home).
- **Malaysian touches:** hibiscus (*bunga raya*), *wau* kite, songket-style diamond band, Petronas Towers and KL Tower silhouettes, Malay section values and phrases used naturally.
- **UK touches:** London skyline (Big Ben, London Eye, Tower Bridge), Tube-roundel logo, Tube-line timeline, boarding-pass event card (KUL → LHR), double-decker bus spirit in the footer copy.
- **Palette:** navy `#0B1033`, yellow `#F5C400`, red `#B4182D` on a warm cream background.
- **Type:** Bricolage Grotesque (headings) and Inter (body).
- **Logo:** an original roundel mark. No real BPN UK name, logo, crest or Jata Negara is used.

## Tech

- Plain **HTML, CSS and JavaScript** in one file: `index.html`.
- **Frontend only.** No backend, database or build step.
- No images. All graphics are inline SVG or CSS.
- Only external request: Google Fonts (with system-font fallbacks).

### Interactions

- Responsive layout with a mobile menu and sticky navigation
- Smooth scrolling and scroll-triggered reveals
- Count-up numbers for key facts and festival stats
- Live countdown to Festival Rantau 2027 (UK time)
- Buttons such as "Volunteer" and "Apply for a stall" scroll to the form and pre-select the option
- Mock join form with a success message (**no data is collected or stored**)

## Performance and accessibility

- Semantic HTML (`header`, `nav`, `main`, `section`, `footer`), page title, meta description and theme colour
- Skip link, visible keyboard focus and a labelled menu button
- Colour choices made for readable contrast
- Animations use only `transform` and `opacity`, and are switched off for visitors who prefer reduced motion
- Lightweight page with no image downloads

## Run locally

Open `index.html` in a browser. No install is needed.

## Deploy on Vercel

**Option A — CLI**

```bash
cd rantau-uk
npx vercel          # follow the prompts, accept the defaults
npx vercel --prod   # publish to production
```

**Option B — GitHub**

1. Push this folder to a GitHub repository.
2. Go to [vercel.com/new](https://vercel.com/new) and import the repository.
3. Set the framework preset to **Other**, leave the build and output settings empty, then click **Deploy**.

## How AI was used

AI use was mandatory for this challenge. This site was created with **Claude (Anthropic)**:

- Planning the structure from the challenge brief and judging criteria
- Designing the mockup and iterating on the look (modern, warm batik-inspired, then Malaysia and UK motifs)
- Generating the page from `content.json` and refining animations, accessibility and responsiveness

## Content and compliance notes

- All people, figures, dates, venues and contact details are fictional.
- All social media links point to `#`.
- No real map is embedded. Riverside Fields is fictional.
- All dates and times are UK time (Europe/London).

## Credits

Created for the WEB '26 Virtual Hackathon, organised by Badan Perhubungan Negara UK & Eire in collaboration with the Association of Malaysian Engineers.
