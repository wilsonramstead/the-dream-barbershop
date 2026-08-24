# The Dream Barbershop — demo site

Single-page demo built for **The Dream Barbershop**, a barbershop at 8259 US-301, Parrish, FL 34219
(Manatee County, on the highway between Ellenton and the Fort Hamer corridor).
Live at <https://wilsoninnovations.net/the-dream-barbershop/>.

## Provenance

- **Wave:** 76, lead index 7 (`wave76_manifest.json`, JSON key `"6"` — the file's keys are offset by one
  from the `index` field, so match on the `index` field, not the key).
- **Built:** 2026-08-23
- **Tier:** 2 — showpiece / night shift, dark glow flavor.
- **Source of facts:** Google Business Profile, captured in the wave manifest and re-verified live
  against the Places API (`places.googleapis.com/v1/places:searchText`). The pull matched on
  **phone, address, rating and review count**: `The Dream Barbershop Great Haircut Great service |
  (941) 479-4217 | 8259 US-301, Parrish, FL 34219 | 4.8 / 674 | websiteUri: none`.
- **Website status:** none — this business had no website at build time.
- **Owner:** unknown. `owner_name` is null in the manifest and no review names an owner. There is no
  owner-personality section anywhere on the site, and no owner is named or implied.
- **Barbers named by customers:** Hector, Nicolas, Willy and Evelyn. All four appear **only inside
  verbatim quotes or as a plain count** — never as a staff-roster claim of the site's own.
- No facts were invented: no founding year, no email, no license numbers, no pricing, no staff count,
  no service claims beyond what the business paints on its own storefront glass.

## Doctrine notes for this build

**THE NAME FIELD — the pitch opener.** Their Google Business Profile is literally named
*"The Dream Barbershop Great Haircut Great service"* — a slogan welded into the business name
(the Joys w70 precedent). Handling per manifest: the **clean name only** in the `<title>`, the H1,
the header brand, the OG tags and the JSON-LD `name`. Their real slogan is not discarded — it is
their own lettering, painted on the storefront logo and printed on their shirts — so it appears
**once**, as the closing eyebrow ("Great haircut, great service"), where a tagline belongs. The
pitch line for the call: *your Google name is doing your website's job, badly.*

**RATING DOCTRINE — 4.8 band, normal display.** The 4.8 × 674 is the largest review book in the
wave, so it leads: hero trust chip, reviews aggregate, and JSON-LD `aggregateRating`. Three visible
occurrences of `4.8`, three of `674`.

**Sub-5 read.** The Places pull returns five reviews, all 5-star, so all five cards show five stars.
A 674-review book will hide sub-5s the API cannot surface — Wilson should eyeball the live listing
before pitching, but the sampled read was clean.

**THE SIGN-IN SHEET is the brand voice.** The signature detail from the reviews — *"not many places
put pen to paper anymore"* — drives the H1 ("Sign the sheet. Take the chair."), the first content
section, and the "Getting a chair" fact block. Old-school ritual, new-look room.

**THE MEDICAL-EMERGENCY STORY — handled with dignity.** One longtime customer wrote about a Sunday
morning when two barbers stopped mid-cut to look after him. It is one of the strongest things in
the book and it is treated as such, not as drama:

- No medical detail is added, invented or speculated about beyond the reviewer's own wording.
- The band quotes **one sentence** — *"They both stopped everything to take care of me and check on
  me multiple times."* — and nothing more sensational.
- The section is titled around the shop's conduct ("When something matters more than the haircut."),
  not around the customer's episode.
- The reviewer's full review still appears verbatim in the reviews grid, because those are his own
  public words and editing them would be worse than quoting them.
- The barber he could not name is described exactly as he described her colleague — "the barber
  working beside her" — rather than repeating "the gentleman barber with the mullet" as our own copy.

**Reviews:** five verbatim Google reviews, first name + last initial, **no dates**, spellings and
capitalization left untouched (*"coming her since he was 4"*, *"Ive been going"*, *"with in 10 mins"*).
One reviewer's Google display name is the handle **"OG Bombers"** with no surname, so the card is
attributed `OG B.` Another appears only as **"L G"** — already initials — and is attributed exactly
as `L G` rather than inventing a name.

**Review layout:** wide **2-column** grid on desktop, 1-column on mobile — never 3-column skinny
towers. The two longest reviews lead so the columns balance, and the aggregate stat block fills the
trailing grid slot instead of leaving a hole.

**Aggregate card is a stat block, not a quotation.** The four-cell aggregate (rating / review count /
days open / barbers named by customers) is plain stat cells — no quotation marks, no italics, no
attribution styling.

**Hours + softening.** Google hours are used verbatim (Mon–Sat 8:00 AM–6:00 PM, Sun 9:00 AM–3:00 PM)
and softened with a walk-in caveat rather than presented as a guarantee. **Note for the call:** the
decal on their own front door still shows the older *Mon–Sat 8:00 am–7:00 pm, Sunday 8:00 am–3:00 pm*.
Google is treated as authoritative; the discrepancy is a question for the owner.

**Ten-minute turnaround is attributed, not promised.** Two reviewers independently report being
called within about ten minutes. The site says *customers describe* that — it never states it as a
service commitment.

**No contact form. No fixed/sticky bottom mobile call bar.** CTAs are `tel:` and `sms:` only. The
header call CTA (icon-only at ≤600px, flush right at all widths) is the persistent contact
affordance.

## Photography — 100% the client's own

**No stock photography is used on this site. Zero Unsplash IDs.** Every image comes from The Dream
Barbershop's own Google Business Profile gallery, fetched via the Places API (`photos[].name` →
`/media` at 2600px) and re-encoded with PIL to ≤350KB.

**Deviation from the manifest, logged deliberately.** The manifest reads *"PHOTOS: 10, 0 own by
name-match — stock-led"*, on the basis that none of the ten are owner-uploaded. All ten were pulled
and inspected anyway, and four turned out to be excellent, unambiguous photographs of this shop —
including a hexagon-LED ceiling over a completely full floor, which is both a better hero than any
barber stock and the literal source of the site's honeycomb motif. Real shop beat stock, so the
build went own-photo-led. The upside for the collision protocol is that **overlap with every sibling
build is structurally zero** — there are no Unsplash IDs to collide with, and both the pre-download
and the pre-commit dedup greps returned nothing this build had to avoid. (The portfolio-wide ID
count moved from 2754 to 2757 between the two passes, confirming parallel builders were live; with
zero stock IDs here, no race was possible.)

| File | GBP photo | Attribution on GBP | Use |
|---|---|---|---|
| `hero.jpg` | photo 1 | Tony | Hero background — hex-LED ceiling, every chair full |
| `og-preview.jpg` | photo 1 | Tony | 1200×630 DM link-preview crop of the hero |
| `floor.jpg` | photo 5 | OG Bombers | Sign-in-sheet section — the honeycomb ceiling over the floor |
| `glass.jpg` | photo 3 | Dennis Molly | Storefront glass, their own painted service list |
| `sign.jpg` | photo 2 | Dennis Molly | Visit section — channel-letter sign on US-301 |

**Photos deliberately rejected:**

- Three frames show **identifiable children** (a boy in the chair, two kids on the bench outside, a
  waiting line with minors in the foreground). Not used on a marketing page.
- One frame is a cut photographed **somewhere other than the shop** (white brick, red couch, garbage
  bags) — it does not depict this business.
- One frame is the front door covered in **COVID-era mask and social-distancing notices**. Not used;
  it did, however, serve as the painted-phone verification (see below).
- `floor.jpg`, `glass.jpg` and `sign.jpg` are **cropped** to remove, respectively: a legible
  sandwich-board price list (prices are not published on this site — confirm current pricing on the
  call), the photographer's reflection plus a COVID notice, and a "NOW OPEN" grand-opening banner
  that badly undersells a 674-review shop.

**Painted-phone check: PASSED.** The phone lettered on their own front door reads **(941) 479 4217**,
matching the manifest and the Places pull exactly. Their Instagram handle is lettered on the same
door as *The Dream Barbershop* — not linked here, since the profile URL was not verified.

## Design

**Palette — the twilight lane, glow treatment.** Violet-cast near-black (`#0a0716` → `#171031`) under
a drifting three-blob aurora in twilight violet (`#2b1c5c` / `#43299a` / `#5c3fc9` / `#8768ee`), with
lilac `#bda7ff` hairlines and a **soft white glow** as the signal — deliberately *not* a metallic
accent. Display type is gradient-filled white → lilac → white.

Collision check run across all 750+ sites before building. The named risks and how this build clears
them:

- **lux-barber-studio** (barber, dark, purple) — aubergine `#2a1739` + amethyst `#8256b4` with a
  **platinum** metallic type family. The Dream runs a bluer, more saturated twilight violet, its
  accent is a white light bloom rather than platinum, and its display face is a serif (Unna) against
  lux's Marcellus/Figtree. No platinum anywhere in this build, per the manifest flag.
- **divinity-barbershop** (barber, dark, indigo) — `#4F58DC` blue-indigo on navy-black with pale-blue
  "star" accents. The Dream sits well off that hue, on the violet side rather than the blue side.
- **street-king-auto**, **magic-auto-tint**, **sign-source-wraps** — dark + royal/electric violet with
  a *colored* glow. Different trade, and the white-bloom accent strategy differs.
- **suite-dreams-boarding** — lavender on a light canvas: the opposite canvas entirely.

**Signature motif:** a honeycomb hex-cell field, lifted from the shop's own hexagon LED ceiling —
used as a masked section texture, as the service-card badges, and as the brand mark. No sibling build
uses it.

**Fonts:** Unna (display serif) + Mulish (body), as assigned. Grep-verified: **Unna is unused across
the entire portfolio**; Mulish is an approved, widely reused body face.

**Tier-2 mechanics ported:** living aurora background (simplified and static under 700px, disabled
under `prefers-reduced-motion`), film-grain overlay, gradient text fills, glass/elevated cards with
glow shadows and hover lift, gradient CTA with a shine sweep, a services marquee ticker, and the
standard one-shot scroll-reveal system (`translateY(26px) scale(.975)` + `blur(7px)`,
`.8s cubic-bezier(.2,.7,.2,1)`, IntersectionObserver `rootMargin` bottom +12%, momentum-scroll safety
sweep, staggered `.1/.2/.3s` delays).

## Verification

Headless puppeteer-core + Edge, `deviceScaleFactor: 1`.

- **390 × 844** — H1 breaks to exactly 2 lines; eyebrow → H1 → sub → CTA pair → trust chip → ticker
  all inside the first viewport. Call CTA is icon-only and flush right.
- **1440 × 900** and **1366 × 768** — full hero stack visible with no scroll.
- **Horizontal overflow: zero** at 390, 1366 and 1440 (`document.documentElement.scrollWidth ===
  window.innerWidth` at every width).
- **JS-off safe** — reveal styles are scoped under `html.js`, which only the inline script adds.
  With JavaScript disabled, 0 of 37 `.rv` elements are hidden.
- Tap targets ≥44px; `prefers-reduced-motion` disables the aurora drift, the hero Ken Burns settle,
  the ticker and the reveals.

## Call items for Wilson

1. **The name field** — the opener. Their Google name carries a slogan; the website fixes that.
2. **Confirm the owner's name** — no review names one, so the site names nobody.
3. **Confirm hours** — Google says Mon–Sat 8–6 / Sun 9–3; their own door decal still says 8–7 / 8–3.
4. **Ask for shop photos** — a 674-review shop with a hexagon-LED ceiling has pride and probably has
   better frames than a customer's phone. Also worth asking whether they want children shown at all.
5. **Confirm the price list** — a sandwich board in one of their photos advertises a "NEW PRICE"
   menu. Deliberately not published here; easy, high-value addition once confirmed.
6. **Confirm the barber roster** — customers name Hector, Nicolas, Willy and Evelyn. A staff strip is
   supportable once the names and spellings are confirmed.
7. **Get the Instagram URL** — the handle is on their door but the profile link was not verified.
