# Kambium websites: web dev guide

**Master copy:** https://github.com/kambiumearth/kambium-earth/blob/main/docs/WEB_GUIDE.md (read the latest at https://raw.githubusercontent.com/kambiumearth/kambium-earth/main/docs/WEB_GUIDE.md). Copies in Claude projects are snapshots; the GitHub file wins. After any structural change, update the GitHub file first, then refresh project copies. Style guide master: docs/STYLE_GUIDE.md in the same repo.

**Where to work:** the Claude project "Kambium Websites", in a chat started from the Claude desktop app with this computer linked (so Claude can use Chrome). One project for all website work; one chat per update session.

Version 20261201b. Read this before any change to kambium.earth, sundays.kambium.earth or any page under them. It holds the rules, styling, hosting, DNS, file layout and workflow. If something here conflicts with an older handoff note, this guide wins. Update it (and its version date) whenever something structural changes.

---

## 1. Standing rules (always apply)

1. **Writing:** no em dashes anywhere. No "not X, it's Y" constructions. Plain, direct prose with personal and place-based grounding. Only verified, true quotes; never paraphrase a quote or put words in someone's mouth.
2. **Organisation name:** only "Kambium•Earth-Based Learning" or "Kambium•Earth" (with the • bullet).
3. **Dates in file and folder names:** no dashes, e.g. 20261102.
4. **Joshua's bio facts:** he has lived in Portugal 5 years (arrived 2021); Melina 8 years. Co-founded Kambium in 2024. Don't feature his Permaculture Design Certificate.
5. **Forms must be free.** Tally is the form tool.
6. **Every new event goes in two places:** the "Coming up" list on kambium.earth AND the Programs dropdown in the nav (on every page that has the nav). Every individual Community Sunday has its own row in Coming up. Events move to Past events by themselves when they start (section 9).
7. **Bump the stylesheet version** (`style.css?v=YYYYMMDDx`) in every HTML file of that repo whenever style.css changes, so visitors never see a stale stylesheet.
8. **End of every update session:** ask Joshua whether he is finished with updates and whether he wants a debug run (checklist in section 10).
9. **Never edit without checking the live result afterwards.** Confirm the commit landed, then confirm the live page changed.
10. Joshua approves visual changes: for anything bigger than a text or link change, show a sketch or options first.
11. **Keep this guide current:** after any structural change, update docs/WEB_GUIDE.md in the kambium-earth repo in the same session.
12. **Tidy up after every update (Joshua, 16 Nov 2026):** once an update is live, check the repo and every working folder for duplicate photos (same file under two names or sizes nobody references), images no page uses, old upload or launch folders, and leftover working files. **Never delete anything.** On the computer, move it into a folder named `_to_delete` inside the same connected folder, and tell Joshua what is there so he can delete it himself. In the GitHub repo, list candidates for Joshua to approve and remove nothing without his yes. Also run this check as part of the weekly debug.
13. **External links open in a new tab, on every Kambium site (Joshua, 17 Nov 2026; widened 28 Nov 2026):** on kambium.earth, sundays.kambium.earth and every page or site under kambium.earth, now and in future, any link to a page outside the kambium.earth domain gets `target="_blank" rel="noopener"`. Links within kambium.earth stay in the same tab; mailto and tel links stay as they are. Every page also carries a small script before `</body>` that enforces this for links added later or by script; copy it into every new page, and still write the attributes into new links. Open question: whether Ticket Tailor checkout (events.kambium.earth) opens in a new tab or the same tab. Today kambium.earth opens it in a new tab and sundays.kambium.earth in the same tab.

---

## 1b. Responsive, mobile-first and global components (read before every change)

Most visitors arrive on phones (links from Telegram, WhatsApp, Instagram, email). Design and test for the phone first, then widen.

**Global components.** These exist on every page of every Kambium site and must stay identical in markup, CSS and behaviour. A change to one is a change to all, made in the same session, in every repo:
- Header and nav, including the **Menu button and phone menu** (CSS block marked "Site menu: GLOBAL component", script before `</body>`)
- Footer (© line, Policies, Back to top, Cookie settings, NIF line)
- Back to top: links use `href="#top"` and `id="top"` sits on `<body>`, never on the sticky header (a link to a sticky element does not scroll; fixed 2 Dec 2026)
- Cookie banner + Google Analytics consent script
- Stylesheet link with version tag
- Floating phone CTA (`.mobile-book`, "Join an event" on kambium.earth, "Book" on Sundays)
- Tally embed loader, fonts, favicon, og/meta pattern
- New-tab script for links outside kambium.earth (rule 13), just before `</body>`

Before finishing any change, ask: "Does this touch a global component? Which other pages and repos have it?" Then apply it everywhere and test everywhere. Pages today: kambium.earth `/`, `/boys`, `/mentoring/`, `/immersion/`; sundays.kambium.earth `/`.

**Breakpoints (shared by all sites):**
- ≤900px: Menu button replaces the nav (covers phones AND tablets; links hidden at this width must never be unreachable)
- ≤760px: phone layout, single columns, floating CTA
- >900px: full nav, hover/focus dropdowns

**Mobile-first rules:**
1. Every nav link must be reachable at every width. Never hide a link without giving it a place in the phone menu.
2. Nothing may depend on hover alone. Dropdowns also open on keyboard focus, and on ≤900px they are listed inside the menu.
3. Tap targets at least 44px tall, with space between them.
4. No horizontal scrolling at 360px. Long words and buttons must wrap.
5. Body text at least 16px on phones; line length max 64ch.
6. Embeds (YouTube, Tally, maps) must work on phones: video uses the tap-to-play poster plus a "Watch on YouTube" link; Tally uses dynamic height.
7. Fixed elements (floating CTA, cookie banner, open menu) must not cover form fields or each other in a way that blocks use.
8. Images: `max-width:100%`, sensible `object-position` for phone crops, `loading="lazy"` below the fold.
9. Sticky header height is accounted for when jumping to anchors (`scroll-margin-top`).

**Test matrix for every change (Playwright in the cloud workspace, see section 8):** 360, 390 (iPhone), 768 (tablet portrait), 900, 1024 and 1440 wide. Check: no overflow, Menu opens and closes and lists every link, dropdown works on desktop, forms and video load, floating CTA visible on phones. Then check one real page in Chrome.

---

## 2. Sites, repos and URLs

| Site | Repo (GitHub, account kambiumearth) | Pages source | Status |
|---|---|---|---|
| https://kambium.earth (+ www) | kambiumearth/kambium-earth (public) | main, root | Live since 30 Oct 2026 |
| https://sundays.kambium.earth | kambiumearth/sundays-kambium-earth (public) | main, root | Live, HTTPS enforced |
| https://events.kambium.earth | Ticket Tailor box office "kambiumearth" | (not GitHub) | Live |

Pages on kambium.earth:
- `/` → `index.html` (the hub)
- `/boys` → `boys.html` (Kambium for Boys pre-registration, noindex)
- `/youth` → `youth.html` (redirect page to /boys, keep it so old links work)
- `/mentoring/` → `mentoring/index.html` + `mentoring/mentoring.css` (1:1 mentoring for educators; built from the approved Mentoring Page Sketch, 3 Nov 2026)
- `/immersion/` → `immersion/index.html` + `immersion/immersion.css` (Winter Wilderness Immersion at Terra Alta, 19 Feb to 26 Mar 2027; built 1 Dec 2026 from the build brief, same folder-page pattern as /mentoring)
- `carrd-archive.html` (copy of the old Carrd site, reference only, not linked)
- `docs/WEB_GUIDE.md`, `docs/STYLE_GUIDE.md` (these guides; public but not linked)

Retired: Carrd. The Carrd hub (site 4818175346712276) and the Carrd Sundays site (1249179278131184) should be unpublished by Joshua if not done yet.

---

## 3. Hosting, DNS and HTTPS

**Registrar and DNS:** Infomaniak (Manager → Domains → kambium.earth → DNS zone). Nameservers ns11/ns12.infomaniak.ch. Advanced view is a plain BIND text editor; versions can be restored from "Current version".

**Current zone (2 Nov 2026), what each record is for:**

| Name | Type | Value | Purpose |
|---|---|---|---|
| @ | A | 185.199.108.153 / .109.153 / .110.153 / .111.153 | kambium.earth → GitHub Pages |
| www | CNAME | kambiumearth.github.io. | www → GitHub Pages |
| sundays | CNAME | kambiumearth.github.io. | Sundays page |
| events | CNAME | custom.tickettailor.com. | Ticket Tailor box office (kambiumearth) |
| @ | MX 10 / MX 20 | mail.protonmail.ch. / mailsec.protonmail.ch. | Email (Proton) |
| @ | TXT | v=spf1 include:_spf.protonmail.ch ~all | Email SPF |
| @ | TXT | protonmail-verification=… | Proton domain verification |
| @ | TXT | google-site-verification=… | Google |
| 20250718._domainkey | TXT | v=DKIM1… | Email DKIM |
| _dmarc | TXT | v=DMARC1; p=quarantine | Email DMARC |
| _domainkey | NS | ns11/ns12.infomaniak.ch | DKIM delegation |
| autoconfig, autodiscover | CNAME | infomaniak.com. | Legacy mail autoconfig |
| community | A | 172.66.0.70 | OLD Carrd address. Delete if unused (open item) |

**Never touch** MX, TXT, DKIM, DMARC, _domainkey, sundays or events records when changing the website.

**Email:** info@kambium.earth is on Proton (Joshua's Proton Family plan). Infomaniak stays registrar only.

**GitHub Pages custom domains:** kambium-earth repo has `CNAME` file = kambium.earth. sundays repo has its own CNAME = sundays.kambium.earth.

**HTTPS:** the certificate for kambium.earth is issued and https works. "Enforce HTTPS" (repo Settings → Pages) did not stay ticked when clicked by script; Joshua should tick it by hand. Sundays has HTTPS enforced.

**Caching:** GitHub Pages caches pages up to 10 minutes (cannot be changed). The stylesheet version tag (rule 7) makes CSS changes show at once; HTML text can lag up to 10 minutes.

---

## 4. Connected services

| Service | Detail |
|---|---|
| **Ticket Tailor** | Two box offices: **kambiumearth** (events.kambium.earth) and **kambiumpartners** (tickettailor.com/events/kambiumpartners/…). events.kambium.earth shows only kambiumearth events, so the site's own Events section is the full list. The Claude Ticket Tailor connector reaches only the kambiumearth box office. |
| Sundays event | Ticket Tailor series es_2482274; Book links go to checkout for 29 Nov (ev_9314775). |
| Foundation Training | kambiumpartners event 2012165: Deep Nature Connection Mentoring Foundation Training, 11 to 14 Mar 2027, Relíquias (Vale da Lua). Early bird €265 until 5 Jan 2027, register by 14 Feb 2027. |
| **Tally** | Contact form aO99oq "Write to us" (home page, free plan, owner email on; cannot set reply-to). Kambium for Boys pre-registration rDyoBR (boys page, password removed 2 Nov 2026). Winter Wilderness Immersion application 0V6BJB (not embedded since 3 Dec 2026: `#apply` on /immersion has a button and the step 1 link, both opening https://tally.so/r/0V6BJB in a new tab; four pages plus a thank-you page that shows the bank details, so the IBAN lives only in the form, never in page HTML; fallback link https://tally.so/r/0V6BJB). Embeds use `data-tally-src` + Tally embed.js + a 2.5 s fallback loader. |
| **Proton Calendar booking** | Free discovery call: https://calendar.proton.me/bookings#GZW1XOMPQpm2MHKZGPfYGZZsphySYwBGRJtuwtjv81U= |
| **Google Analytics 4** | Account "Kambium Earth", property kambium.earth, stream "Kambium websites", ID **G-C5XQDPP2Z3**, on every page. Consent Mode v2: denied by default, granted only after "Yes, that's fine". Choice stored in localStorage key `kc`: `yes2` = analytics and Meta pixel (banner since 20261121), `no` = neither; the old value `yes` (analytics only) is treated as analytics and the banner is shown again. Footer "Cookie settings" reopens the banner. Joshua's uBlock blocks his own visits. Added in Ticket Tailor settings 20261121. To do: mention GA and the Meta pixel in the Policies doc. |
| **Meta pixel** | Dataset "Kambium websites", Pixel ID **29039678249060546**, owned by the Kambium•Earth-Based Learning business portfolio. On every page, but `fbevents.js` is only loaded after `kc` = `yes2` (function `kbPixel()` in the head). Sends PageView everywhere, ViewContent on sundays.kambium.earth, custom BookClick on any events.kambium.earth link. If the page URL has `ref=...` or `utm_source=meta`, booking links get `?ref=` so Ticket Tailor records the source. Also connected in Ticket Tailor (pixel + Conversions API), 20261121. |
| **Substack** | joshuaglass.substack.com, Articles section auto-loads the 3 latest posts via rss2json, with a static fallback of 3 posts in the HTML. |
| Telegram | https://t.me/kambiumearth |
| Instagram | https://instagram.com/kambium.earth |
| YouTube | Home: 4-day program video 8SbpHIgsKYU. /immersion: immersion video fJaUuL2GOsA in `#film` under the hero (added 15 Dec 2026, Joshua). Both shown as a tap-to-play poster (loads youtube-nocookie on tap; the click script sits before `</body>` on each page that has a `.yt`) with a "Watch on YouTube" link underneath. |
| Policies | Proton Drive link in the footer. |
| Joshua's site | https://www.joshuaglass.net/mentoring-young-men, linked only from /boys as a secondary option (Joshua, 16 Nov 2026). Not in the nav or on the home page. |

---

## 5. File structure

### kambium-earth repo
```
index.html        hub page
boys.html         Kambium for Boys (noindex)
mentoring/        index.html + mentoring.css (page-only styles, all scoped to main.mp)
youth.html        redirect to /boys
style.css         shared styles (Sundays base + hub additions appended at the end)
CNAME             kambium.earth
.nojekyll
docs/             WEB_GUIDE.md (this guide, master copy), STYLE_GUIDE.md
images/           photos (container01.jpg hero, image02-14.jpg, gallery*.jpg, logo.webp,
                  sundays.webp, og-home.jpg 1200x630, og-mentoring.jpg 1200x630, favicon.png, apple-touch-icon.png)
images/mentoring/ retina photos for /mentoring (full size + a -1200 or -800 phone copy, served with srcset)
immersion/        index.html + immersion.css (page-only styles, all scoped to main.ip)
images/immersion/ photos for /immersion (full size + phone copy, srcset) and immersion-thumb.jpg (Coming up row); og-immersion.jpg 1200x630 in images/
shapes/           riso masks: slab.webp, bium.webp, u.webp, b.webp
carrd-archive.html
```

### sundays-kambium-earth repo
```
index.html, style.css, CNAME, images/ (incl. og-sundays.jpg), shapes/
```

### Joshua's MacBook Air (macbook-air-jg-local)
- `~/KAMBIUM/` contains: `Claude outputs`, `Kambium Media`, `Learning Materials KEBL`, `NCX Promo (Nature Connection)`, `.obsidian` (an Obsidian vault).
- Website working files and photo candidates live in **Proton Drive** under `kambium.earth website/` (e.g. `sundays-site/_tmp/hubhero/` holds resized hero options).
- The repos are NOT cloned on the Mac. GitHub is the only source of truth for site code. Nothing on the Mac needs syncing after an edit.
- Video editing: DaVinci Resolve on the Mac (`~/DaVinci Resolve Media`).

To give Claude file access in a future chat, connect a folder in the Claude desktop app (e.g. `~/KAMBIUM/Kambium Media`).

---

## 6. Page structure

### Nav (same on index.html, boys.html, mentoring/index.html and immersion/index.html)
About (`#about`) · **Programs ▾** (link to `#events`; dropdown: All programs → `#events` (first item, added 1 Dec 2026), Community Sundays → sundays.kambium.earth, Winter Wilderness Immersion → /immersion/ (`data-until` 2027-02-19T14:00:00Z), Mentoring Foundation Training → Ticket Tailor 2012165, Boys → /boys) · **Immersion** (`li.nav-imm` → /immersion/, top-level link right after Programs, added 2 Dec 2026 by Joshua; carries the same `data-until` 2027-02-19T14:00:00Z so the dropdown script removes it when the immersion starts; visible at every width, `aria-current` on /immersion) · Articles (`#articles`, hidden under 900px) · Mentoring (`/mentoring/`, hidden under 900px; changed 16 Nov 2026 from joshuaglass.net) · Contact (`#contact`, dark capsule).
On boys.html every `#anchor` is written `/#anchor`.
At 900px and below (phones and tablets): a "Menu" capsule button, pushed to the far right of the header (`margin-left:auto`, fixed 12 Nov 2026), opens the full list, dropdown items shown indented. Same component on sundays.kambium.earth. The script sits just before `</body>`.

### kambium.earth home sections (ids)
1. Hero (`.hero.home`, photo container01.jpg, text left-aligned, h1 "A way in to the wild world of nature, community & yourself" (same wording in the og/twitter text on / and /boys), place line "Based in Portugal & USA" as a fact line with hairline, no pill, buttons "Join an event →" #events and "Write to us" #contact)
2. `#about` What we do: three cards, each with one bottom-aligned button (`.offer-btn`): Book a discovery call (Proton) / Join a Community Sunday / Foundation Training, March 2027
3. Photo strip
4. `#team` Your Guides (Joshua, Melina). `#lineage` (Jeannine Tidwell, Tim Corcoran) is HIDDEN with the `hidden` attribute until Joshua rewrites it
5. `#events` (dark): feature card for the Winter Wilderness Immersion (featured program from 1 Dec 2026, Joshua; replaces the Sundays card, so `#fe-next` and `#fe-arc` no longer exist and the events script skips them; after 10 Jan 2027 change its price line to €1,900) → "Coming up" programme list (`ul.prog#prog`, one row per Sunday and per event, in date order) → Telegram text line → `#past` collapsed `<details>` list. An events script just before the Video section moves each row whose `data-start` (UTC) has passed to the top of Past events, using its `data-when` text, so the next event is always first. When nothing is left it shows "New dates are on the way". Dropdown items carry `data-until` and are removed by a small script on every page once their event starts.
6. `#taste` light band: 4-day program video
7. `#articles` Substack feed (`#kb-feed`)
8. `#apply` Work or volunteer (sand)
9. Photo band
10. `#contact` (dark) Write to us: links + Tally aO99oq
11. `#order-complete` (shown only when linked, Ticket Tailor return page)
12. Footer: © line, Community Sundays, Policies, Back to top, Cookie settings; "Joshua Glass · NIF 320036120"
13. Floating "Join an event" capsule on phones (`.mobile-book`)

### boys.html
Intro (kicker "Kambium for Boys · Winter 2027", h1, paragraph, Who / Where / When / With, "Skip to the questions ↓" button) + photo image03.jpg, then `#questions` Tally rDyoBR card, then email line, then a secondary line pointing to Joshua's 1:1 mentoring for young men (joshuaglass.net). Facts come from the Tally form: boys 9 to 14, Sintra-Colares (place TBC), January to May 2027, Joshua Glass and Dylan Vincent.

### mentoring/index.html (/mentoring/)
Paths are absolute (`/style.css`, `/images/...`) because the page sits in a folder. Global head, header, footer, cookie banner and menu script are copied from boys.html; page CSS lives in `mentoring/mentoring.css` (own `?v=` tag), every rule scoped to `main.mp`, with `.mhero` and `.mfaq` renamed so style.css `.hero` and Sundays `.faq` don't leak in. Loads Lato 300 as an extra font link (page only).
Sections (ids, ground): `#hero` (photo, soft fade; phones centre Melina) · `#who` (parchment, sand "What changes" strip) · `#threads` (bark, cordage photo right) · `#included` (parchment, bird-skulls photo left) · `#session` (bark, willow shoot drawing) · `#begin` (parchment) · `#mentor` (bark, heading "Joshua Glass", bio and Pat's quote) · `#questions` (sand) · `#start` (closing photo, soft fade; phones centre Melina). A floating section navigator (slim tab of grain dots at the left edge, opens into a labelled panel on hover or keyboard focus; 901px and up on screens with a mouse) is built by script from `section[data-nav]`.
Every "Book a discovery call" button and the floating phone button ("Book a call") go to the Proton discovery-call link. Photo credit line "Photos: Melanie Pyne" is added to this page's footer.

### events/index.html (/events/)
Short link for Instagram bio and anywhere a `#` gets dropped (Joshua, 14 Dec 2026): kambium.earth/events/ redirects at once to `/#events` (meta refresh plus `location.replace`, keeps any `?utm_` query), `noindex`, home og image. index.html also carries a small script before `</body>` that scrolls to the `#hash` target again after load (0, 400 and 1200 ms, stops if the visitor touches, scrolls or types), because photos and the events script move the section after the browser's first jump. Use kambium.earth/events/ in bios and posts, never kambium.earth/#events.

### immersion/index.html (/immersion/)
Folder page like /mentoring: absolute paths, global head/header/footer/scripts copied from /mentoring, page CSS in `immersion/immersion.css` (own `?v=`), every rule scoped to `main.ip`, hero class `.ihero` so style.css `.hero` doesn't leak in. Eleven sections alternating grounds, no cards: `#hero` (photo, soft bark fade) · `#film` (bark, the 2-minute immersion video fJaUuL2GOsA as a `.yt` poster, max 960px, centred "Watch on YouTube →" in sand; added 15 Dec 2026, section dot "Video") · `#changes` (parchment, coast photo bleeding right) · `#who` (bark, embers detail photo) · `#skills` (parchment, a strip of five skill photos on top: Fire, Shelter, Wild food (2×2 collage), Cooking over fire, Tracking and craft; ten skills in two hairline columns; bones detail photo) · `#week` (bark, 3/2/2 numerals, five week themes, cliffs photo, Alentejo block headed by the training's title) · `#land` (parchment, path photo bleeding left; The Weather with an inline SVG chart of March lows and highs, What to Bring) · `#guides` (bark, three portraits, Pedro marked guest teacher) · `#terms` (parchment, data-nav "Price", was `#price` until 16 Dec 2026: totals as fact lines, cordage detail; right column holds the full terms from the FAQ doc: what tuition covers, early bird, three-part payment, deposit, cancelling, if we cancel, leaving early, passing your place on, scholarship with the five self-check questions and how we decide, work trade, the Alentejo training. Since 16 Dec 2026 (Joshua) each terms heading is a `details` toggle in `.terms.faq`, closed by default, reusing the #faq toggle styles, under a "Tap a heading to open it." line. The only place on the site with payment, cancellation and scholarship terms; totals only, never balances) · `#apply` (bark, three steps, then a `.btn.light` "Open the application form ↗" to https://tally.so/r/0V6BJB in a new tab; no Tally embed or Tally scripts on the page, Joshua's call 3 Dec 2026) · `#faq` (parchment, data-nav "FAQ", replaced `#questions` on 16 Dec 2026: `.faqgrid` with the heading, email line and candle photo left, then two groups "Applying and the Program" and "Living on the Land" as `details`/`summary` toggles with 1px hairlines, question in Tenor, answer in Lato, no cards; first question points to #terms and holds no money terms; ⇡ Back to Top). Section guide dots from `section[data-nav]`. Every Apply button and the floating phone button ("Apply") go to `#apply`; share links can use kambium.earth/immersion#apply. Footer credits: Melanie Pyne for craft details, Robin Glass (Joshua), Sabine Verbere (Pedro), "Photos of Terra Alta and the coast: courtesy of Terra Alta" until Pedro names his photographers. Arrivals are met in Ulgueira between 14:00 and 17:00 on 19 Feb, so `data-start` is 2027-02-19T14:00:00Z. The bones photo under Skills carries its own caption, "Photo: Nina Gausling" (Joshua asked for this one caption, 1 Dec 2026).

Shortened 2 Dec 2026 (Joshua): #week ends with a second `.alentejo.sunday` block for the optional Community Sunday on 7 Mar 2027 (students shadow and assist); #land keeps two lines of weather and three hard-to-find packing items; (#questions was replaced by #faq on 16 Dec 2026); the five-student minimum is a private rule and is not on the page. The hero ends with `.hhook` ("Learn to depend less on extractive systems…", pushed to the bottom of the hero); #changes opens with "This 5-week immersion gives you…" above the three points; #who, #skills and #week each end with a centred `.sechook` question (hook 1 in #changes stays the `.closer`). Week 3 is mentoring week (optional Community Sunday 7 Mar, included in tuition, then the Foundation Training 11 to 14 Mar). Since 16 Dec 2026 (Joshua) the "Five weeks" list shows only week 3, with "We shape the other weeks around the group and your own learning goals"; no week-by-week plan in public copy. Places: "six to eight places, including one or two scholarship places" (27 Dec 2026). Dogs line, same wording on the FAQ and /immersion/details/: "Two dogs live on site, and no other dogs or animals come onto the land during the immersion." "Runs with 5 students or more" is off both /immersion and the home page card (private rule).

Deposit changed 14 Dec 2026 (Joshua): €200 (was €400) on /immersion (#price, #apply step 1), the home page card and Tally 0V6BJB. #price "How payment works" now lists the balance paid in full on arrival: €1,550 early bird, €1,700 from 1 Jan, €1,600 past Terra Alta students, €1,950 supporter, €800 scholarship (work-trade balance stays off the page). Cancellation after acceptance (Joshua, 14 Dec 2026): full deposit refund up to 8 Jan 2027 (six weeks out), no refund from 9 Jan 2027; the half-refund tier is gone.

Applications are free since 27 Dec 2026 (Joshua and Melina): no money is sent with the application. Order: application, email to confirm interest, interview, acceptance, then one deposit of half the total (replaces the €200 deposit and the separate confirmation payment), rest on arrival. Early bird moved to Sunday 10 Jan 2027 (Joshua, 27 Dec 2026, OK from Pedro): €1,750 if the first half is paid by then, €1,900 from 11 Jan; past students' €1,800 also from 11 Jan. Public copy no longer uses the word "deposit" (Joshua): write "half to hold your place, the rest on arrival". Changed on /immersion (#terms, #apply, #faq), the home page card and Tally 0V6BJB (deposit question, proof upload and bank details removed). This replaces every earlier note here that says the deposit comes with the application.

### /immersion/details/ (hidden page for applicants)
`immersion/details/index.html`, `noindex, nofollow`, linked from nowhere on the site; Joshua sends the link to applicants and to people who ask on social media. Same head, header and footer as /immersion, shares `immersion.css` (rules at the end, marked "/immersion/details"), no Tally scripts, no section guide, no floating Apply button. Sections: `#details` (bark intro, links back to /immersion/) · `#weather` (parchment: full weather text and the March chart, the full What to Bring list, then Good to Know in `.know`) · `#ask` (bark, email line). Never give a class the name `wide` inside main.ip: `.ip .wide` is the 21:9 photo strip.

### sundays.kambium.earth sections (ids)
`#glance` The Day · `#sundays` The Sundays · `#join` (nav label "Price") · `#details` · `#families` · `#guides` · `#faq` · `#contact`. Nav has no link back to kambium.earth (Joshua removed it); the logo links to kambium.earth. Book button goes to Ticket Tailor checkout. Has the global Menu button at 900px and below (added 2 Nov 2026).

4-Sunday Pass (Joshua, 14 Dec 2026) replaces the Winter Arc on sundays.kambium.earth: `#join` feature card and hero ghost button "The 4-Sunday Pass", 17 Jan to 18 Apr, 20% off singles (€160 adult+child, €144 adult, €128 reduced+child, €112 reduced, €45 extra child), on sale until Thu 14 Jan 2027, 9 PM. The card carries `data-until="2027-01-14T21:00:00Z"` and a small script removes any `[data-until]` element after that time; the hero script removes `#hn-arc` at the same time. Ticket Tailor: bundles bu_111992 to bu_111996 in group tg_811699 (renamed "The 4-Sunday Pass · 17 Jan to 18 Apr"), built from the hidden "Arc member" ticket types like the Arc; bundles have no auto close, so set them to hidden after 14 Jan 9 PM. Rule: a later bundle never saves more than the Arc did (30%), to stay fair to Arc buyers.

Sundays hero (11 Nov 2026): text left-aligned; place shown as a fact line (Tenor caps, hairline under, no pill); buttons "Book Sun DD Mon →" (`#hn-btn`, Ticket Tailor checkout) and "All six Sundays" (`#hn-arc`, links to `#join`). Under the hero, a Next Sunday box (`aside.next-call`, parchment panel overlapping the photo's lower edge, approved by Joshua 12 Nov 2026 as an exception to the one-box rule) shows the date, the title and all six dates (`#hn-dates`: next underlined, past crossed out). The floating phone button reads "Book Sun DD Mon" too. A small script right after the hero holds the six dates and titles (copied from the Ticket Tailor ticket groups) and switches the line and button to the next Sunday at 10:30 Lisbon time on each Sunday, the moment it starts (changed 1 Dec 2026 from 16:30, same rule as the kambium.earth events list). It updates both Book buttons and the date row, removes the All six Sundays button after the Winter Arc closes (Thu 10 Dec 2026, 9 PM), and removes the box and shows "See the Sundays" after the last Sunday. Checkout still opens on the list of dates (all six share one Ticket Tailor link). No weekly commit or scheduled task is needed. The static text in the HTML reads 13 Dec (updated 1 Dec 2026; seen only by link previews and no-JS visitors).

---

## 7. Styling

Source: Kambium Design System (Claude Design, extracted 23 Oct 2026; master written copy docs/STYLE_GUIDE.md in this repo; standalone Claude Design closes 14 Dec 2026, export a copy).

Where the style actually lives: the live sites use the `:root` tokens and component CSS in each repo's `style.css` (kambium-earth and sundays-kambium-earth share the same base). A style change is a global change: update both style.css files, bump both version tags, and update docs/STYLE_GUIDE.md so the written guide matches the code. Current stylesheet versions: kambium.earth 20261112a, Sundays 20261128a. Exception to the shared base: Sundays style.css ends with a Sundays-only hero block marked "Sundays hero (20261111)"; it is page-specific and is not copied to kambium.earth.

**Grounds:** only two. Parchment #F7F0E8 (page, cards, most reading) and Bark #401810 (dark sections, footer, primary buttons). The site also uses `--sandbg #EEDFCC` for the light video and Work-with-us bands. Never add a third ground colour.

**Tokens (in style.css :root):**
`--parchment #F7F0E8` · `--bark #401810` · `--rust #8B3A19` (links, kickers, focus) · `--rust6 #6E3A22` (headlines) · `--ember #C0783F` · `--clay #C8A088` (muted text, hairlines) · `--sand #E1C9A9` (capsules, secondary button, text accents on bark) · `--sandbg #EEDFCC` · `--moss #5E6139` · `--body #5a2c1a` · `--wrap 1160px` · `--pad clamp(20px,5vw,56px)` · `--sec clamp(56px,8vw,96px)` · `--nav-h 84px` (64px on phones).
Sun #F7E511: on bark only, one or two highlighted words at most. No cool greys, blues, purples or decorative gradients.

**Type:** Tenor Sans for all headings, caps lines, kickers and rails (regular weight only, caps tracked .14 to .22em). Lato for body (400 on the site; 300/400/700 allowed). Section titles in Title Case. Never a third font. Body measure max 64ch.

**Components (class names):**
- Buttons: `.btn.primary` (bark), `.btn.light` (parchment on dark), `.btn.ghost` (outline on dark), `.btn.sandbtn` (sand). All capsules. Outline on parchment: `.offer-btn`.
- `.kicker` small tracked caps label above an h2. `.subhead` caps subheading. `.rail` keyword rail (words separated by • in clay).
- `.sec` section, `.sec.dark` bark section, `.sec.sand` sand section. Each `.sec` gets riso grain and a large faded logo shape via `::before` (set per section with `--sm` mask, `--sc` colour, `--so` opacity).
- `.photo` wrapper (rounded, striped placeholder if the image fails; images use `onerror="this.classList.add('missing')"`).
- `.form-card` parchment card holding Tally iframes.
- `.prog` Coming up list rows: `.pdate` (big day number + month/year), `.pthumb` 72px thumbnail, `.ptext` (h4 title + place), Book button.
- `.yt` tap-to-play video poster.
- `.menu-btn` + `.nav.open` global phone and tablet menu.
- Cards: radius 10 to 16px, 1px clay hairline (55% on parchment, 35% on bark), soft warm shadow, no coloured left borders.

**Layout:** container 1160px, reading column 720px, breakpoints 900px (Menu button, single-column cards) and 760px (phone layout, floating Join button).

---

## 8. How Claude makes changes

**Never ask Joshua to drag and drop files onto GitHub (Joshua, 17 Nov 2026).** Claude commits itself.

**First choice: git push straight from the Claude session (works since 2 Dec 2026).** No Terminal, no browser, images included, one commit for everything.
1. Call `add_repo` with owner `kambiumearth`, repo `kambium-earth` (or `sundays-kambium-earth`) and access `push`. It attaches the repo to the session through Claude's GitHub app.
2. Clone it exactly as the tool says (`git clone --depth 1 https://github.com/kambiumearth/<repo> /home/claude/<repo>`), make and check the changes there, commit.
3. `git -c push.negotiate=true push origin HEAD:main`, then verify live (step 4 of the Chrome method below). GitHub Pages deploys through Actions, so a GitHub Actions incident (githubstatus.com) can delay the live site even after a good push.
4. If `add_repo` is refused, use the options below. Never go back to the GitHub upload page first: on 2 Dec 2026 it hung on "Processing your files" six times in a row. Those stalled uploads then committed by themselves about an hour later and one of them put back an old /immersion page (fixed 2 Dec 2026, 23:07 UTC). After any upload page attempt, check `git log origin/main` again later and compare the files with the intended version.

**Second choice: the outbox (set up 17 Nov 2026).** Claude's shell on Joshua's Mac can read GitHub but Cowork blocks it from pushing, so Joshua runs one command and the push happens in his own Terminal.
1. Connect the folder `KAMBIUM/kambium.earth website` to the session. In device_bash, clone the repo fresh into `$HOME` (outside the connected folders, so nothing in Joshua's folders is ever deleted), apply the changes with a script, check them and commit.
2. Save the commit with `git format-patch -1 HEAD --stdout` as `_outbox/<YYYYMMDD><letter> <repo>.patch` in that folder, and confirm it applies to a fresh clone.
3. Ask Joshua to paste into Terminal: `bash ~/KAMBIUM/"kambium.earth website"/_tools/push.sh`. The script applies each patch to a fresh clone, pushes with his token and moves the patch to `_outbox/sent`. If a patch no longer applies, rebuild it from the current GitHub files.
4. Verify the commit and the live page (step 4 of the Chrome method below).
5. The token (Contents read and write on kambium-earth and sundays-kambium-earth only, expires November 2027) is in `_credentials/github-token.txt`. Never print it, copy it elsewhere or commit it. To renew: regenerate at github.com/settings/personal-access-tokens, paste `pbpaste > ~/KAMBIUM/"kambium.earth website"/_credentials/github-token.txt` into Terminal, copy the token, then press Enter.

**Third choice: the GitHub connector** (added 17 Nov 2026, signed in as kambiumearth; on 17 Nov it could read but every write was refused). If it gains write access, it works from any Claude session with no computer needed.
1. Read the current file with `get_file_contents` (owner `kambiumearth`, repo `kambium-earth` or `sundays-kambium-earth`, ref `main`).
2. Commit text files (HTML, CSS, JS, Markdown) with `push_files`: several files in one commit on `main`, with a short commit message.
3. Confirm with `list_commits` that the commit is there, then verify live (step 4 below).
4. The connector takes whole files as text, so it suits small and medium text edits. For large generated pages (the mentoring page with its drawings), edits across many files, and images or other binary files, use the Chrome method below, which applies exact replacements to the files fetched from GitHub and attaches them in the upload tab by script. Never a manual drag.

**Fallback: the Claude in Chrome extension**, which is logged in to GitHub (kambiumearth) and Infomaniak on Joshua's Mac. Joshua's computer must be awake with Chrome open. The desktop app's built-in Browser pane is NOT logged in to GitHub.

**Commit a text file change in Chrome:**
1. Open `https://github.com/kambiumearth/<repo>/upload/main` in a Chrome tab.
2. In JS: get the latest commit SHA from `api.github.com/repos/kambiumearth/<repo>/commits?per_page=1` (from the Chrome tab), fetch each file at that SHA from `raw.githubusercontent.com` (fetching `/main/` can be stale for minutes), apply exact string or regex replacements that must match exactly once, build `File` objects, attach them to `input[type=file]` with `DataTransfer`, set `[name=message]` with the native value setter, then click "Commit changes".
3. Keep each JS call under about 40 seconds (long sleeps time out). Click Commit in a separate call if needed and confirm via the API that the commit message appears.
4. Verify live: fetch the page with `?x=<timestamp>` and `cache:'no-store'` until the change appears (deploys take 1 to 3 minutes), then check visually.
5. To reuse the same edit across repos, store the edit code in `localStorage` on github.com and run it in each repo's upload tab.

**Binary files** (images): fetch as Blobs from raw.githubusercontent.com inside the upload tab. New images: draw in a canvas on a live Kambium page, then hand the Blob to the upload tab.

**GitHub settings pages** block screenshots; use JS only there.

**Phone-width testing:** in the cloud workspace, download the repo files from raw.githubusercontent.com into a folder and render with Playwright at the test-matrix widths, external requests aborted. The cloud cannot reach *.github.io, kambium.earth, dns.google or most external hosts (proxy 403), and has no GitHub token. Check DNS by opening `https://dns.google/resolve?name=…&type=…` in Chrome.

**DNS edits:** Infomaniak DNS zone → Advanced view textarea; set the value with the native setter + input event, Save, then check Google DNS. Only with Joshua's explicit go-ahead.

**Claude cannot:** create GitHub repos, sign in to anything, enter the NIF or any financial data, or tick some GitHub settings that need a real click.

**After editing:** if Joshua edits files on GitHub himself, check his diff for accidental deletions (on 2 Nov an edit removed the hero buttons and a closing `</div>`).

---

## 9. Recurring tasks

**Add an event**
1. Add a row to `ul.prog` in index.html, in date order (date, 72px thumbnail, title, place and key price/deadline, Book link to that event's own checkout, Coliven listing or box office). Give the `<li>` `data-start` (start time in UTC, e.g. `2027-03-11T10:00:00Z`; Lisbon is UTC in winter, UTC+1 in summer) and `data-when` (the date and place line shown once it is past).
2. Add it to the Programs dropdown in index.html, boys.html AND mentoring/index.html, with `data-until` set to the same start time.
3. If the event has a page-level offer (like the Foundation Training card button), update that too.
4. Nothing to do when it happens: the scripts move it to Past events and drop it from the dropdown at its start time. Tidy the static HTML now and then (move past rows into `#past` by hand) so link previews and no-JS visitors see current dates.
5. Events are also listed on Coliven (from Dec 2026), where many people will read details and check out.

**Change styles:** edit style.css in both repos, then bump `?v=` in every HTML file.

**New page:** copy the head, header (with Menu button) and footer/scripts from index.html, fix `#anchor` links to `/#anchor`, give it its own title, description, canonical and og tags, add `noindex` if it's not public yet, add it to the nav where Joshua says, test at all widths.

**New Sundays season:** update the dates, titles, start times and Winter Arc deadline in the hero script on sundays.kambium.earth, the date spans in `#hn-dates`, and the static Next Sunday text, so they match Ticket Tailor. On kambium.earth add one `ul.prog` row per Sunday and update the feature card and the `#fe-arc` deadline in the events script.

**Unhide lineage:** remove the `hidden` attribute from `div#lineage` once Joshua sends the new text.

**Social previews:** after changing an og image, run Facebook Sharing Debugger "Scrape Again". Use `?v=` on og image URLs.

---

## 10. Debug and QA

**Weekly scheduled task** "Weekly Kambium website debug": Mondays 08:43 Lisbon, cloud only, read-only, sends a summary to Joshua's phone and saves a dated report in the Claude project.

**Debug checklist (end of session or on request), at the test-matrix widths:**
1. HTML validity (`npx html-validate@8` on raw files): unclosed tags, duplicate ids.
2. Every local asset referenced in HTML/CSS exists in the repo.
3. Every external link and embed responds (check from Chrome; the cloud can't reach most hosts).
4. Phones and tablets: no horizontal scroll, Menu button opens and lists every link, tap targets 44px, floating CTA visible, Tally forms load, video poster plays or falls back to YouTube.
5. Desktop: dropdown works on hover and keyboard focus, hero buttons present.
6. Global components identical on every page and repo.
7. Events: no past dates under Coming up or in the dropdown; site dates match Ticket Tailor.
8. Meta: title, description, canonical, og image reachable; GA tag and cookie banner present.
9. No leftover placeholders ("TODO", "KEY_PENDING", "lorem", or `.gap` / `.gap-photo` build markers).
10. Tidy check: list repo images no page, CSS or guide references, duplicate files (same checksum), stray working files (drafts, backups, .DS_Store, upload or launch folders) and any `_to_delete` folders waiting for Joshua. Report only; delete nothing.

**Last full debug (2 Nov 2026):** HTML valid on all pages (only a cosmetic lowercase doctype note), all local assets present, no horizontal overflow at 360 to 1440px. Fixed: no menu on phones and tablets (global Menu button on both sites, 44px targets), video black on phones (tap-to-play poster plus YouTube link).

---

## 11. Open items

- Tick "Enforce HTTPS" for kambium.earth (Joshua, by hand).
- Unpublish both Carrd sites (Joshua).
- Delete the old `community` DNS record if unused.
- Lineage text rewrite, then unhide.
- /mentoring names Tim Corcoran and Jeannine Tidwell (link: twineagles.org home) and "their lineage of mentors" (link: https://www.twineagles.org/lineage.html) for now. Joshua will make a dedicated lineage page on kambium.earth; repoint the link then.
- /immersion: Pedro and Melina are checking bios, Terra Alta facts, food, prices and terms (list in the project doc "20261202 immersion checks for Pedro and Mel"); fix anything they correct. Settled 2 Dec 2026: Pedro confirmed the photos as they are (credit stays "courtesy of Terra Alta"), and the walk from Ulgueira is 20 minutes everywhere on the page. Credit the bow drill and night candle and embers photos if Joshua names a photographer.
- Foundation Training thumbnail: Melina is updating the Ticket Tailor image (Todoist task, label `melina`).
- Crossed-out €300 on the All Six Sundays card: keep or remove?
- Testimonials: only Mathilde's verified quote so far.
- Melina's bio check.
- Add GA ID in Ticket Tailor; mention GA in the Policies doc.
- Ask Joshua: should Book buttons point to Coliven listings once those exist?
- Later: automatic events sync (daily GitHub Action reading both Ticket Tailor box offices via API; Joshua adds the API keys as GitHub secrets).
- Buttons (`.btn`) are 42px tall site-wide, below the 44px tap-target rule; the Sundays hero buttons are 45px on phones. Raise `.btn` padding in both repos.
- Lesson logged 2 Nov 2026: the phone menu was added to kambium.earth but not to Sundays, and tablets (761 to 900px) had hidden nav links. Both fixed. Always treat nav, footer, banner and CTA as global components (section 1b).
