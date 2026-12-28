# Bogmallo Beach Resort: market and website audit

**Research date:** 26 December 2026 · **Measured website baseline:** 28 December 2026  
**Shared methodology and scoring rules:** [docs/research/audit-methodology.md](https://github.com/Viz-07/india-hotel-remakes/blob/cloud-redesign/docs/research/audit-methodology.md)  
**Raw measurements:** [official/bogmallo.json](https://github.com/Viz-07/india-hotel-remakes/blob/cloud-redesign/docs/research/site-audits-2026-12-28/official/bogmallo.json) · [official/bogmallo-mobile.json](https://github.com/Viz-07/india-hotel-remakes/blob/cloud-redesign/docs/research/site-audits-2026-12-28/official/bogmallo-mobile.json)

## Executive snapshot

Bogmallo is positioned as a five-star, beach-facing South Goa resort operated by Trade Wings Hotels Limited, near Dabolim airport. The official funnel is relatively complete: rooms, dining, facilities, weddings, meetings, offers and direct booking. Its main strategic proposition is convenient access combined with a secluded beachfront setting.

## Official website and digital funnel

The official site presents a strong top-of-funnel proposition: “Exclusive Beachfront Paradise,” sea views, greenery and proximity to Dabolim airport. Accommodation is highly segmented — deluxe, corner suites, hillside rooms, chalets and family rooms — with individual room detail pages.[2]

The funnel includes:

1. Awareness/consideration: resort story, gallery and airport/beach positioning.
2. Room discovery: room categories and amenities.
3. Conversion: “Book Direct and Avail Special Discount,” Swiftbook booking link and offers.
4. Secondary conversion: weddings, conferences, dining and facilities.
5. Contact: email and telephone.

The direct funnel is clearer than the digital presence of some peers, but on 28 December 2026 the homepage was heavy, slow on a phone and carried two script errors (details below).

## Measured website baseline (28 December 2026)

Single cold-cache load per width in headless Chrome (desktop 1440×900; phone 390×844 emulating an Android device and touch), native motion preference, 3.5 s after `load`. Lab snapshot, not field data.

| Measure | Desktop | Phone |
|---|---:|---:|
| Page weight (transfer) | 6,147 KB | 6,219 KB |
| Completed requests | 137 | 145 |
| TTFB | 451 ms | 276 ms |
| First Contentful Paint | 916 ms | 720 ms |
| DOMContentLoaded | 3,122 ms | 8,925 ms |
| Load | 9,095 ms | 10,652 ms |
| Largest Contentful Paint | 916 ms (hero `VIDEO`) | 10,712 ms (image `Black-and-Red-Bold-Coming-Soon-Your-Story.webp`) |
| Cumulative Layout Shift | 0.0006 | 0.235 |
| Long-task blocking time (sum of time past 50 ms per long task) | 686 ms across 14 tasks | 883 ms across 14 tasks |
| Document decoded | 100 KB | 100 KB |
| Horizontal overflow | 0 px | 0 px |

- **What makes the page heavy:** oversized unoptimised images, not scripts: `conf-15.webp` 415 KB, `sea-view-chelet-main.webp` 311 KB, `premium-chelet-main.webp` 251 KB, `family-room-main.webp` 234 KB, `16th-dec.webp` 203 KB, `w05.jpg` 161 KB. The HTML is small (29 KB compressed) but the page is ~6.1 MB.
- **Images:** 57 images; 23 of 57 have no alt text (15 have no `alt` attribute, 8 have an empty one); **0 are lazy-loaded** and 53 of 57 have no width/height.
- **Third parties:** 28 hosts; `settings.swiftbook.io` (25 requests) and `review.staah.net` (9) dominate, alongside Google, Clarity, Tripadvisor and Meta tags.
- **Phone behaviour:** on the phone profile the layout shift (0.235) and a 10.7 s LCP image come from late-loading offers/banner content; the earlier visual review also found the full-screen fraud warning covering the page on arrival.
- **Console errors (both widths):** `TypeError: $(...).magnificPopup is not a function` and `Error fetching script data:`. No visible breakage was linked to them in the 26 December review.

## Technical SEO and metadata

From the same homepage load on 28 December 2026:

| Check | Finding |
|---|---|
| Title (71 characters) | `Bogmallo Beach Resort – 5-star hotel and luxury resort near Goa Airport` — long for search snippets |
| Meta description (150 characters) | Present, keyword-led |
| Canonical | Present, self-referencing: `https://www.bogmallobeachresort.com/` |
| Robots meta | `max-image-preview:large` (indexable) |
| Viewport | `width=device-width, initial-scale=1` |
| Open Graph / Twitter | **None** |
| H1 / headings | 1 H1 (`An Exclusive Beachfront Paradise`); 6 H2, 47 H3 |
| Structured data | **None** (no Hotel/LodgingBusiness JSON-LD) |
| Language / links / words | `lang=en`; 148 links (120 internal, 28 external); 1,107 words desktop / 1,089 phone |
| Console errors | 2 (see above) |

## Conversion path (28 December 2026)

- Booking link detected: Swiftbook (`swiftbook.io/inst/#home?propertyId=…`), plus five `BOOK NOW` / `Book Now` labels.
- Phone view exposes four `tel:` links (`+91 832 6729100`, `+91 832 6729142`, `+91 832 6729143`, `+91 832 6729100`), three `mailto:` addresses (`online@`, `salesgoa@`, `bbrsales@`) and two WhatsApp links; one form and three iframes are embedded.
- The 26 December review found the second phone link (`+91 832 6729142 / 3`) splits the “3” into its own link; the scan still shows the separate `tel:+918326729143` entry. The booking engine and forms were not submitted or tested.

## Review signals

Accessible Tripadvisor search/listing information on 26 December 2026 showed:

- Approximately **4.0/5**
- **1,896–1,847 traveller reviews** in two visible search-result variants — best stated as “roughly 1.8k reviews displayed,” not a precise count.[3]

Booking.com search results displayed **238 verified reviews** for the property; the automated direct page was blocked by a challenge and no defensible Booking rating was captured.[4]

Sentiment should not be quantified without a systematic review coding pass. Search-result and listing snippets were insufficient to establish a reliable distribution. Plausible recurring themes — location, sea-facing rooms, food and service — should be confirmed through a review export or manual sample rather than assumed.

## Customer journey

**Discovery:** likely search, OTA, family/repeat-guest and wedding referral traffic. The official site reinforces airport access and beach proximity.  
**Consideration:** guests compare room categories, sea views and value; individual room pages support product differentiation, especially for chalets and family rooms.  
**Conversion:** direct discount claim and booking engine create a direct-booking path, alongside OTAs; the blocking arrival notice and heavy phone load add friction.  
**Stay:** official collateral emphasises beach parties, weddings, dining and resort facilities; the airport-accessible South Goa proposition may suit short breaks, families and older travellers as well as event groups.  
**Advocacy:** official assets can support post-stay review requests and repeat booking, but no measurable loyalty or CRM evidence was accessible.  
**Indicative journey gap:** the site promotes weddings and conferences, yet the degree of dedicated pre-booking sales qualification, downloadable packages, response-time information and conversion tracking is unknown.

## Festive/seasonality evidence

No specific Bogmallo Christmas, New Year or Diwali 2026 programme was verified in accessible content. The homepage events list still showed 6,12,16,17,24 and 25 December entries on 26 December. The official “Events” and “Offers” pages and 2026 market context would need review for exact packages.[2]

Goa generally has stronger demand around winter, holidays and festivals, with monsoon and shoulder periods offering promotional opportunities; this is a market inference, not a hotel occupancy claim.[1]

## Commercial and distribution signals

- Direct booking engine and direct-discount language.[2]
- Swiftbook integration, suggesting an independent-channel management setup.
- OTA availability/distribution via Tripadvisor/Booking.com listings.[3][4]
- Weddings and conferences are prominent, indicating a group-events revenue mix.
- Airport and South Goa positioning may support short-stay and arrival/departure demand.
- No accessible evidence of GDS, channel-manager/provider, membership, package history or RevPAR/ADR was found.

## Named comparator set

Selected for location and segment overlap on 28 December 2026. They frame the commercial discussion only: **no competitor website was audited and no competitor metric is claimed.**

| Comparator | Location | Why included |
|---|---|---|
| Coconut Creek Resort | Bogmalo | Same village; beachfront leisure resort competing for the same airport-close stay |
| Stonewater Eco Resort | Bogmalo | Same village; upscale beach resort with leisure and event business |
| Heritage Village Resort & Spa Goa | Cansaulim | Nearby South Goa upscale resort with wedding, spa and family leisure mix |

## Scored priorities

Score = Impact × (6 − Effort); bands: **20–25 do first (0–30 days)**, **12–19 schedule (30–90 days)**, **≤11 later (90–365 days)**. Scores rank actions within this property only.

| Action | Impact | Effort | Score | Band |
|---|---:|---:|---:|---|
| Say “barely 10 minutes from Dabolim” near the top of the homepage | 4 | 1 | 20 | Do first |
| Remove past events, correct “Wedding celebartion” and state direct-discount terms | 4 | 1 | 20 | Do first |
| Replace the full-screen fraud warning with a slim notice and enlarge its close button | 5 | 2 | 20 | Do first |
| Compress the six heaviest images, enable lazy-loading and add image dimensions | 5 | 2 | 20 | Do first |
| Fix the phone links (the “/ 3” split link) | 3 | 1 | 15 | Schedule |
| Add alt text to the 23 of 57 images without it | 3 | 2 | 12 | Schedule |
| Trim the 71-character title; add Open Graph/Twitter cards and Hotel JSON-LD | 3 | 2 | 12 | Schedule |
| Fix the two console errors and remove stale December event artwork | 2 | 2 | 8 | Later |
| Run a review coding exercise and respond to recurring themes | 3 | 3 | 9 | Later |

## Strengths

- Airport proximity and beachfront South Goa positioning.
- Broad room segmentation.
- Dedicated wedding and conference propositions.
- Direct booking path with offer language.
- Established review volume.
- Fits the phone screen without horizontal overflow.

## Risks

- OTA rating around 4.0 is respectable but may not differentiate strongly enough from larger competitors.
- Review counts differ across search indexes.
- “Direct and save” claims require rate transparency and parity.
- Event, wedding and leisure audiences may compete for one brand story.
- Blocking warning overlay and a 6.1 MB page with no lazy-loading harm first impressions and mobile data use; phone LCP measured 10.7 s.
- No Open Graph/Twitter tags or structured data; title is long.
- Seasonal exposure and monsoon operations are not quantified.

## Opportunities

1. Build a measurable direct-booking funnel with member-only benefits rather than relying only on discount messaging.
2. Develop airport-arrival, South Goa, family and staycation itineraries.
3. Publish wedding/conference lead times, inclusions and response SLAs.
4. Create property-specific festive calendars and limited, non-commoditised packages.
5. Perform a representative review coding exercise and close service gaps.

## Priorities (narrative)

**0–90 days:** benchmark direct/OTA pricing and review themes; add concise package and inclusions pages; validate the mobile funnel.  
**3–6 months:** launch occasion-based campaigns and CRM remarketing; instrument search-to-booking conversion.  
**6–12 months:** use proven segments to negotiate/optimize channel mix and assess event vs. leisure profitability.

## Methodology and limitations

Shared definitions, device settings and scoring rules are in [docs/research/audit-methodology.md](https://github.com/Viz-07/india-hotel-remakes/blob/cloud-redesign/docs/research/audit-methodology.md). The official site was reachable on 28 December 2026 and the homepage was measured. Tripadvisor search/listing snippets and Booking search data were accessible on 26 December 2026, although direct OTA pages were unstable or challenged. Counts can change and may include multiple editions/listings. The booking engine was not entered, no forms were submitted, and no claim of market share, occupancy, ADR or guest mix is made.

## Source register

- [1] Goa Tourism: https://www.goatourism.gov.in/ — accessed 26 Dec 2026.
- [2] Bogmallo Beach Resort official: https://www.bogmallobeachresort.com/ — read 26 Dec 2026; homepage measured 28 Dec 2026.
- [3] Tripadvisor listing: https://www.tripadvisor.in/Hotel_Review-g1092070-d307409-Reviews-Bogmallo_Beach_Resort-South_Goa_District_Goa.html — listing/search snapshot observed 26 Dec 2026.
- [4] Booking.com search/listing: https://www.booking.com/hotel/in/bogmallo-beach-resort.html — direct page challenged; search snippet showed 238 verified reviews, 26 Dec 2026.
- [M] Measured baseline: `docs/research/site-audits-2026-12-28/official/bogmallo.json` and `bogmallo-mobile.json` (28 Dec 2026), produced with `docs/design/site-check/audit.mjs`.

---
