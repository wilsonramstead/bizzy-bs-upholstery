# Bizzy B's Upholstery — demo site

**Live:** https://wilsoninnovations.net/bizzy-bs-upholstery/
**Wave:** 87 (backlog closer — Pinellas Park home turf)
**Built:** 2026-08-29
**Tier:** 2 — Aesthetic Glow (dark): living aurora + film grain + glass cards + gradient text fills + shine-sweep CTAs
**Palette:** deep marine navy (`#030B14` → `#1A4368`) + sail white (`#F2F7FB`) + diamond-stitch gold (`#E4B54B`), marine teal used only as aurora depth
**Fonts:** Rock Salt (display / hand) + Inter (body) — Rock Salt live-verified on fonts.googleapis.com/css2 and grep-confirmed unused across `websites/` and `templates/`

---

## Business facts (all from GBP / their own site — nothing invented)

| Field | Value | Source |
|---|---|---|
| Name | Bizzy B's Upholstery | GBP displayName |
| Phone | (773) 895-9450 | GBP `nationalPhoneNumber` — **matched** |
| Address | 6226 Park Blvd, Pinellas Park, FL 33781 | GBP `formattedAddress` |
| Geo | 27.8389374, -82.720501 | GBP `location` |
| Rating | 4.7 × 85 | GBP — full display allowed, softly presented (one glass chip + one reviews-section aggregate, never quote-styled) |
| Hours | Mon–Fri 9:00 AM – 5:00 PM; Sat & Sun closed | GBP `regularOpeningHours` |
| Services | Marine, auto, RV, airplane, commercial/booths, residential | Their own site nav + their own GBP banner photo ("Auto \| Boat \| RV \| Airplane \| Commercial \| Residential") |
| Family-owned | Evidenced | Review: "this gem of a family-owned business… his wife was incredibly personable" |
| Owner name | **UNKNOWN — get it on the call** | GBP `owner_name` null; husband-and-wife shop evidenced, neither name published |

### PHONE PARANOIA — resolved
`(773)` is a **Chicago area code**, not Tampa Bay. Verified three ways and it is correct:
1. GBP `nationalPhoneNumber` = `(773) 895-9450`.
2. Their own live site prints `773-895-9450` six times (header "Office: 773.895.9450" + Quick Quote block).
3. Every GBP photo was inspected at full resolution — **no painted phone number appears anywhere**, so there is no sign-vs-listing mismatch to chase.

**Transplant angle (real, use it warmly):** a Chicago cell on a Pinellas Park shop is a relocation story. Worth asking on the call — "how long ago did you come down from Chicago?" is a genuine opener, and the answer is the About section on a paid build. **Do not fake-localize the number.**

---

## Their existing site — reviewed before building (the upgrade case)

**`https://bizzybsupholstery.com` — live, current (© 2026), and confirmed theirs** (phone 773-895-9450 + 6226 Park Blvd N + marine content on-page).

### What it does WELL (say this on the call — don't trash it)
- It is **real, current, and maintained** — the copyright reads 2026 and the content is genuinely theirs.
- **Good service coverage**: dedicated pages for Residential, Commercial, Auto and RV, Marine, Booth Manufacturing, and a Gallery. The marine and booth pages prove the specialty.
- The **"text a project image" idea is already theirs** — smart, and we kept it as a first-class CTA rather than inventing one.
- It has a `viewport` meta, so it at least reflows on a phone.

### What it does BADLY (measured, not guessed)
| Problem | Measurement |
|---|---|
| **Joomla! Debug Console renders on the live page** | Confirmed visible at both 390px and 1440px — the site is running in developer mode for every visitor |
| **Zero `<h1>` elements on the page** | `document.querySelectorAll('h1').length === 0` — Google has no headline to rank |
| **Phone is not tappable** | **Zero `tel:` links and zero `sms:` links in the entire document.** On a phone the number is plain text you have to memorize and re-type |
| **479 KB of HTML** | Just the HTML — before images, CSS or fonts |
| **28 `<script>` tags, 1,443 resource references** | Builder-era bloat |
| **2.1 s to first byte, 2.5 s total** | Slow before anything renders |
| Off-trade visual identity | Yellow-and-black construction hazard stripes as the page background — reads like a demolition contractor, not a craftsman who matches diamond stitching |
| No social proof | Two static testimonials; the 4.7 × 85 Google rating appears nowhere |
| Contact form as the primary conversion path | A form on a one-man shop is a message that may sit unread; a tap-to-call is not |
| Locality mismatch | The site brands as "Saint Petersburg Florida" while the Google listing is Pinellas Park — splitting their own local signal |

### THE PITCH (this is the whole call)

> **"Your website is invisible to Google."**
> Their GBP `websiteUri` is **EMPTY** — verified again at build time via the Places API. Their site is live and paid for, but the Google Business Profile does not link to it. **Every customer who finds them on Google Maps — which, at 85 reviews, is most of them — never sees the site at all.** That is a free fix (one field in their GBP), and it is the trust-builder that opens the door.
>
> **Then:** "…and while I was looking, I noticed two things. Your phone number isn't clickable on a phone — customers have to memorize it and type it in. And your site is showing a developer debug panel to everybody who visits. So I built you a version that fixes both."

Two-line summary for the CRM:
1. Their live site is unlinked from their own Google listing, has zero tap-to-call links, no `<h1>`, and leaks a Joomla debug console to every visitor at 479 KB and 2.1 s TTFB.
2. Our demo leads with the marine lane they actually own, puts tap-to-call and text-a-photo in the first screen, shows their 4.7 × 85 rating, and loads as one self-contained file.

---

## Build angles used (all evidenced)

1. **MARINE SPECIALTY = the lane.** Hero, first content section, and the ticker all lead with boats. Evidenced by the 20-year pontoon restoration review, the boat-seats review, and their own site's Marine page.
2. **Diamond-stitch pattern matching** is both the copy hook *and* the literal design motif — the gold diamond lattice in the service cards, section rules and CTA band is drawn from the stitch pattern in review #2 and in their own bench-seat photo.
3. **Hurricane/sun durability** — "Built for the sun" stat card. The hard claim ("still looks great after Florida sun and two hurricanes") lives **only inside the verbatim review**, never as site copy.
4. **Speed** — "Quick turnarounds" is phrased without a number in copy; the two-day turnaround claims sit **only** in the verbatim reviews.
5. **Draw radius** — Wesley Chapel customers drive in (review #5). Used as a service-area line, not a delivery promise.
6. **Family-owned** — one factual line and one chip. **No owner-personality section** (banned).

### Deliberately NOT claimed
- No pricing anywhere in copy (the `$440–$1650` figures appear **only** inside Clifford H.'s verbatim review).
- No guaranteed turnaround times.
- No pickup-and-delivery promise — one customer received it; that is not a published service. It stays inside her review.
- No founding year, no license number, no email address, no employee count.
- No owner name (unknown).

---

## Differentiation vs. wave siblings and the full upholstery lane

Trade-sibling scan run across the **full** `websites/` tree (24 upholstery/marine folders):

| Sibling | Their look | Why we don't collide |
|---|---|---|
| `underdog-upholstery` (Tampa, auto) | oxblood `#c02a37` on warm paper, Bodoni Moda | opposite temperature; ours is a cold navy dark-glow |
| `aidans-upholstery` (Sarasota, furniture) | olive `#8f9c5c` on oat, Della Respira | different hue family and light canvas |
| `custom-by-alvarez` (Lake Wales) | countertops/cabinets, ivory + gold, Gilda Display | different trade and a light ground |
| `robs-marine-restoration` (Lakeland, marine) | **closest lane** — but mahogany `#A6412E` + slate on `#0B1216` | ours is a true blue navy with cool stitch-gold; theirs is warm red/wood. Different accent family, different display font, different structural motif |
| `tampa-bay-upholstery` | near-black `#070a10` + antique brass `#b0863f` + sand/tan | **flagged and handled**: their gold is a warm antique brass over a neutral near-black; ours is a brighter, cooler `#E4B54B` over an unmistakably *blue* navy with a teal aurora. Verified side by side |
| `constable` plum / `nora` terracotta / `riez` coral | all warm | no adjacency |

`goldline` thin-line-gold adjacency noted: our gold appears as **diamond lattices and diamond chips**, never as a pinstripe.

---

## Images — 100% their own Google Business Profile photos

Pulled via Places API (`places/ChIJD691igIew4gRr0QMva490W8`), re-encoded with PIL, all ≤ 340 KB.
**Zero stock images were used, so the cross-site Unsplash collision surface is zero.** Dedup grep run pre-selection and again pre-commit across `websites/*/index.html`, `websites/*/README.md` and `templates/*/index.html`: **0 photo IDs in this build.**

| File | Subject | Attribution on GBP |
|---|---|---|
| `marine-bimini-top.jpg` | navy bimini top over a cockpit, their own shop placard clipped to the frame | Bizzy B's Upholstery |
| `diamond-stitch-bench.jpg` | black diamond-stitched bench seat | Bizzy B's Upholstery |
| `boat-helm-chair.jpg` | cream marine helm chair on the shop floor | Bizzy B's Upholstery |
| `shop-floor.jpg` | shop interior, auto seats stripped down | Bizzy B's Upholstery |
| `boat-cockpit-seating.jpg` | boat cockpit bolsters, dockside | customer photo on their GBP |
| `sectional-restored.jpg` | mid-century curved sectional, cream vinyl + tufted velvet | customer photo on their GBP |
| `sofa-reupholstered.jpg` | cream sofa with fresh piping | customer photo on their GBP |
| `og-cover.jpg` | 1200×630 link-preview crop of the bimini shot, anchored so their sign stays in frame | derived |

**Never downloaded or hotlinked anything from `bizzybsupholstery.com`** — that site's images are their property and are not ours to serve.

### Screens applied to every photo
- **Painted-phone / painted-URL:** every image inspected at full resolution. The only lettering found is the shop's own placard in `marine-bimini-top.jpg` (reads "Bizzy B's Uphol…" with the bee mark) — **no phone number and no URL painted anywhere**, so nothing to reconcile.
- **GPS / timestamp watermark:** none found on any photo.
- **Foreign brand: 2 photos REJECTED.**
  - One boat photo carried a **large, legible Tampa Bay Buccaneers (NFL) decal** on the fence panel. This was the pontoon shot, which is annoying to lose — but an NFL trademark on a commercial page is a real IP problem, so it is out. The pontoon story survives intact inside Richard B.'s verbatim review.
  - One shop photo showed a customer's powerboat with the **manufacturer's hull lettering legible**; rejected under the same rule.
- Their own GBP banner card (`Bizzy B's Upholstery / Saint Petersburg Florida / Auto | Boat | RV | Airplane | Commercial | Residential`) was **used as evidence for the service list only** — not shipped as an image (480×270, baked-in text, and it carries the St. Pete locality that conflicts with the GBP city).

---

## Reviews

Five verbatim Google reviews, first name + last initial, **no dates**, 2-column desktop grid / 1-column mobile.
`MMcDonald` is rendered exactly as Google shows it — it is a handle with no separable first name, and altering it would break the verbatim rule.
The `4.7 × 85` aggregate appears twice (hero chip, reviews-section line) and is **never quote-styled**.

---

## Compliance checklist

- [x] `noindex` meta + `<!-- DEMO: remove the noindex meta tag below when this site goes live -->`
- [x] Exactly **one** footer credit → `https://wilsoninnovations.net`
- [x] `og:` / `twitter:` absolute URLs at `https://wilsoninnovations.net/bizzy-bs-upholstery/`, `og:image` 1200×630
- [x] JSON-LD `HomeAndConstructionBusiness` — address, geo, phone, hours, `aggregateRating` 4.7/85, areaServed, six offers
- [x] **NO contact form** — `tel:` and `sms:` only
- [x] **NO fixed bottom call bar**
- [x] Header call CTA flush right at all widths; **icon-only at ≤600px** (verified at exactly 600px); brand wraps to 2 lines, never clipped
- [x] H1 = **2 lines at 390px** (and at 1366/1440) — verified by measurement, not by eye
- [x] **Zero horizontal overflow**: `scrollWidth === clientWidth` at 390 / 1366 / 1440
- [x] Hero stack (eyebrow → H1 → sub → CTA pair → rating chip) fully above the fold at **1440×900 and 1366×768**
- [x] All tap targets **≥ 44px** — verified programmatically, zero violations
- [x] Reveals JS-gated (`html.js` class) and **JS-off safe**; `prefers-reduced-motion` disables aurora, ticker, Ken Burns and reveals
- [x] Base `img` rule includes **`height:auto`** (w81+ rule)
- [x] No British spellings, no meta-commentary, no invented facts
- [x] Self-contained single file + local images

---

## Call items for Wilson

1. **Lead with the unlinked listing.** "Your website isn't linked on your Google listing — Google doesn't know it exists." Free fix, immediate credibility, and it is verifiably true today.
2. **Get the owner's name and his wife's name.** Both are unknown; the reviews are full of "he" and "his wife." This is the single biggest content gap.
3. **Ask about Chicago.** The 773 number is a relocation story worth telling on a paid build.
4. **Ask for the pontoon photos.** The best marine proof shot on their listing had to be dropped for an NFL decal. Their own gallery almost certainly has clean versions.
5. **Resolve the locality split.** Their site says "Saint Petersburg," their listing says "Pinellas Park." Pick one and make it consistent — it is a real local-SEO leak.
6. **Domain:** they already own `bizzybsupholstery.com`. That is a *good* thing on this call — no new domain to sell, we point the existing one at the new build and their email/links keep working.
7. **Tone:** upgrade, not replacement. They paid for that site and it is genuinely theirs. Frame it as "you already did the hard part — you've got a real business with 85 reviews and a domain; the site just isn't working for you on a phone."
