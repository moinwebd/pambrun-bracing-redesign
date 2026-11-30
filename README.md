# Pambrun Bracing — Redesign Concept (MoinWeb demo)

**Unsolicited redesign concept by MoinWeb — not the official website of Pambrun Bracing.**
Official site: https://www.pambrunbracing.com/

## What this is

A modern 3-page redesign concept for Pambrun Bracing / Classic Smiles by
Dr. Jason M. Pambrun, DDS, MS — a board-certified orthodontist in Atascadero,
California. Built by MoinWeb as a show-don't-tell outreach demo. Nothing here
has been sent to the business, and nothing on these pages is affiliated with
or endorsed by the practice.

## Pages

- `index.html` — Hero with visit-at-a-glance card, scrolling services strip,
  editorial treatment rows (braces / clear / gold / Invisalign / retainers),
  "small on purpose" why-us section, 3-step first visit, interest-free
  financing band, FAQ, call CTA.
- `about.html` — Dr. Pambrun's story as a timeline (Arroyo Grande '90 →
  4 years US Army → UT El Paso microbiology → UCLA DDS, top 5% → Sepulveda VA
  hospital residency → USC 3-year orthodontic residency + MS in Craniofacial
  Biology), credentials & memberships, life in Atascadero, the single office.
- `contact.html` — NAP, office hours, areas served, "good to know" FAQ, and a
  **demo contact form that sends nothing** (clear on-page demo notice; submit
  shows a message directing the visitor to call instead — the practice
  publishes no email address and no online booking, so no mailto address
  was invented).

## Visual direction

Warm editorial, deliberately different from the other demos: deep pine green
(#173B2F) on warm cream paper (#F7F1E5), apricot (#E8A33D) + terracotta
(#C96F3B) accents, sage highlights. Fraunces (display serif) + IBM Plex Sans
(body) + IBM Plex Mono (eyebrow labels like "02 // TREATMENTS"). Numbered
sections, asymmetric grids, a recurring "smile arc" SVG motif, marquee strip,
staggered IntersectionObserver reveals, hover micro-interactions, reduced-motion
support. Custom SVG line icons only — zero emoji, no gradients, no
glassmorphism. Photos are the practice's own, downloaded into
`assets/images/` (see "Photos" below) — nothing hotlinked, no stock photos.

## Facts used — and their sources (checked live 30 Nov 2026)

- Name, address, phone, fax: 5903 East Mall, Atascadero, CA 93422;
  (805) 466-1064; fax (805) 466-2908 — practice footer on
  `pambrunbracing.com/aboutus.html` (copyright © 2013).
- Services: braces, clear braces, gold braces, Invisalign, retainers —
  practice footer + About page; "Orthodontics for Children and Adults"
  practice description (search listing).
- Dr. Pambrun: board-certified orthodontic specialist / Diplomate of the
  American Board of Orthodontics (About page + WebMD profile); 3-year
  orthodontic residency at USC + MS Craniofacial Biology; DDS at UCLA,
  Omicron Kappa Upsilon (top 5%); hospital dentistry residency at Sepulveda
  VA, Northridge; bachelor's in Microbiology, UT El Paso, with honors;
  4 years active duty, US Army; Arroyo Grande High School Class of '90;
  lives in Atascadero with wife and triplets; USC Trojans fan; cars, music,
  movies, golf — all from `pambrunbracing.com/drpambrun.html`.
- Memberships: American Association of Orthodontists, American Dental
  Association, Pacific Coast Society of Orthodontists, California Dental
  Association, Central Coast Dental Society — drpambrun.html.
- Office: single/only location; adjacent to Atascadero Junior High and High
  School, next to the Sunken Gardens; many patients walk over — About page
  + theoffice.html. Areas served: Atascadero, Cambria, Cayucos, Creston,
  Morro Bay, North County SLO, Paso Robles, San Luis Obispo, Santa Margarita,
  San Miguel, Shandon, Templeton — practice footer.
- Hours: Mon/Tue/Thu 9 AM–5 PM, Wed 8 AM–12 PM; by appointment only;
  emergencies accommodated, after-hours emergency number reaches Dr. Pambrun
  directly — `officepolicies.html`.
- Financing: interest-free in-office financing; some plans no down payment;
  5% discount paid in full; 5% family/multiple discount; 5% active-duty
  military family discount; insurance claims filed; Auto-Pay; appointment
  reminders by call/text/email — About page + officepolicies.html.
- First visit: appliance fitting 1–2 hours; adjustments 20–40 min every
  4–8 weeks; Growth & Guidance Program monitors young patients free of
  charge until treatment is due; new brackets never recycled — About page +
  officepolicies.html.
- Site's own statements used as the "what's wrong" hook: footer
  "Copyright © 2013", "Website created by Dr. Jason M. Pambrun" (self-made).

## Deliberately left out / unverified

- **No testimonials, no star rating.** A search snippet showed "5.0 based on
  29 reviews" but its source could not be verified as a named, citable
  platform, and no individual review text was verified; WebMD shows 0
  reviews. So no rating or review is claimed anywhere on the demo.
- **No email address.** None is published on the practice website or found in
  verifiable directories. The contact page says so plainly instead of
  inventing one.
- **No staff names.** The staff page names Leslie (joined 2013) and Mindy, but
  that information is from 2013 and may be years out of date — not used.
- **Hours conflict noted:** the practice's own Office Policies page says
  Mon/Tue/Thu 9–5, Wed 8–12. A places/Google listing shows Mon–Wed 9–4,
  Thu 9–1. The demo uses the practice's own page (primary source); the
  discrepancy is recorded here for Moin to flag to Dr. Pambrun.
- **No prices.** The practice publishes no treatment prices; only the
  verified financing/discount terms above are shown.
- **No founding year / years-in-business claim.** Not stated on the site.
- Owler's revenue/employee estimates for the practice were seen in search
  results and ignored as plainly implausible for a single-doctor office.
- One short sentence on about.html is quoted verbatim from the practice's
  About page, with attribution ("Getting to know a little about us is the
  first step…"). All other copy was rewritten fresh; no long text blocks
  were lifted.

## Photos (added 30 Nov 2026 — the practice's own, downloaded locally)

All 10 photos below come from the practice's own website
(`pambrunbracing.com/files/…`), downloaded into `assets/images/` and placed
next to related content. Nothing is hotlinked; no stock photos; no photos
from any other business. Total ~420 KB. What was checked but NOT used:
nav-button thumbnails (IMG_4–10, IMG_28–35 — menu labels, not photos),
1-px spacer files, brand logos (AAO / Invisalign / Facebook), the winged "P"
logo graphic, the USC crowd group shot, staff portraits (Leslie, "the girls"
— no staff section exists in the demo, and names are from 2013), and the
"cute girl with headgear" / "freckle-faced girl" / "chic with braces"
portraits (kept the single strongest smile photo instead).

- `smile-girl-braces.jpg` — B&W portrait of a smiling girl showing her metal
  braces — `files/girl with braces b&w.jpg` (aboutus.html) — index hero.
- `braces-closeup.jpg` — B&W close-up of metal braces on a smile —
  `files/b & w close up of braces small.jpg` (aboutortho.html) — index,
  after the treatment rows.
- `office-treatment-room.jpg` — treatment room, dental chairs by large
  windows — `files/P1010087c-opt.jpg` (theoffice.html) — index, "Why this
  office" section.
- `office-exterior.jpg` — the office building among large trees —
  `files/P1010091c-opt.jpg` (theoffice.html) — about, "The office itself".
- `dr-pambrun-family.jpg` — Dr. Pambrun with his wife and triplets (B&W) —
  `files/Document (44)d.jpg` (drpambrun.html) — about, "Outside the office".
- `dr-pambrun-usc-game.jpg` — Dr. Pambrun and a child in USC caps at a
  Trojans game, dated 17 Oct 2009 — `files/CIMG2255.JPG` (drpambrun.html) —
  about, "Outside the office".
- `pambrun-race-car.jpg` — Porsche race car with PAMBRUN on the windshield
  (242×172) — `files/IMG_359.jpg` (home page) — about, "Outside the office".
- `office-sign.jpg` — stone sign: "JASON PAMBRUN DDS — PRACTICE LIMITED TO
  ORTHODONTICS" — `files/P1010093e-opt.jpg` (theoffice.html) — contact hero.
- `office-reception.jpg` — reception area and front desk —
  `files/P1010082b-opt.jpg` (theoffice.html) — contact, hours section.
- `office-waiting-room.jpg` — waiting room, armchairs and blue sofa —
  `files/P1010077b-opt.jpg` (theoffice.html) — contact, hours section.

## Self-review (pro-website-design-standards checklist)

- [x] No generic AI-template section; editorial numbered sections, varied rhythm
- [x] Zero emoji; all icons custom SVG line icons
- [x] Copy specific and real; no invented numbers, reviews or prices
- [x] Staggered reveals (IntersectionObserver), hover states, reduced-motion respected
- [x] Fraunces + IBM Plex Sans + IBM Plex Mono pairing, clear type scale
- [x] Mobile-first (single column ≤860px, nav collapses, 44px+ targets)
- [x] One h1 per page, semantic HTML5, focus states, aria on accordions/nav
- [x] Unique title/meta/OG + JSON-LD (Orthodontist / Person) per page
- [x] Disclaimer banner + footer on every page, linking to moinweb.info
- [x] No copied text blocks; photos are the practice's own, downloaded locally, never hotlinked
- [x] All 3 pages parse clean (html.parser) and serve 200 locally; every `<img>` src resolves to a file in `assets/images/`, all with descriptive alt text

## Deploy

Local files only — no GitHub repo created, nothing pushed, Netlify untouched.
To publish: create a repo, upload these files, connect to Netlify
(`netlify.toml` sets `publish = "."`).
