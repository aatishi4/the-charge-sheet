# The Charge Sheet blog: playbook

Last updated 2026-09-28. The working manual for the blog: the Monday run reads it, and any session drafting or scheduling a post follows it. Aatish keeps a private idea backlog outside the repo; end each Monday run with a "For the backlog" list (new ideas he raised, in his words, and questions he skipped).

## The weekly rhythm

1. Monday morning (about 7am CT) a scheduled run scans the past 7 days of news, picks 3 stories, and asks Aatish 4 to 6 questions.
2. Aatish answers in that run whenever he gets to it. Messy, voice-transcribed, one-word answers are all fine. "Skip" is a valid answer.
3. The run drafts the weekly post (and an essay if an answer earned one), pushes to a `post/<slug>` branch, and sends the preview link.
4. Nothing goes live until Aatish says merge. Merged posts go out on the next open Tuesday or Thursday at 7am Central.

## Voice

- First person, Aatish: an operator who built and ran a charging business for six years. Knows the hardware, the sales cycle, the utility bill and the pro forma.
- Dry, blunt, self-aware, a one-liner where it earns its place. Not a hype account, not a doom account.
- No em dashes. Bullets end with periods. Short paragraphs.
- Never a sales pitch. No vendor recommendations he hasn't made himself.
- Never invent his opinion. His take comes from his answers. If a story got no answer, it gets facts only, or it gets cut.
- Don't publish default-based calculator results (break-even sessions, fleet 80 vs 100%) in copy. Link to the calculator instead.
- Don't name or hint at XCharge customers, partners, or anything non-public from his time there. Benchmark sites stay anonymized as they are on the Benchmarks page. When he names one of his own sites in an answer, write "one of my sites".

## Weekly post format (kind: weekly)

- File: `posts/YYYY-MM-DD-<slug>.md`, dated the Monday of the run while it's a draft, then renamed to its publish day when scheduled (see Publishing schedule). Front matter: title, description (1 to 2 sentences, under 160 chars), date, tags, `kind: weekly`, `draft: true`.
- Title: the sharpest claim of the week, not "Weekly roundup #12".
- Opening line: "Three things worth your time this week, and one thing I would do about them." (Vary it once it gets stale.)
- Three numbered sections. Each: a claim-style H2, 1 to 2 short paragraphs of facts with bold numbers and inline source links, then **Why it matters:** in his voice from his answer.
- Then **What I'd do** (one action for a site host, operator or fleet manager).
- Optional **History rhymes** section (3 to 5 sentences) when he answered the history question.
- Close with links into the site where relevant (guide or tool URLs below).
- 600 to 900 words. Readers are busy.

## Essay format (kind: essay)

- Comes from an answer with more in it than a weekly post can hold. 800 to 1,500 words.
- Same voice rules. One argument per essay. A concrete story or number in the first three paragraphs.
- If the answer isn't enough for a full essay, put it in the "For the backlog" list with his words and the follow-up question it needs.

## The questions (3 per week, one per story; rewritten 2026-10-12 from Aatish's feedback)

- Exactly 3 questions, one per story. No separate history question, essay prompt or follow-up list. Pending follow-ups for scheduled posts wait in the Idea backlog; raise one only if a post can't go out without it.
- Kinds of question that get his best answers: hot takes ("Is X the iPhone or the Nokia? Pick one."), advice to a reader ("What would you tell a host whose network just got sold?"), and war stories from his six years ("Tell me about a site that...").
- Never role-play hypotheticals. No "If you ran a fleet on the Atlanta lane..." or "You host four DCFCs on a TOU tariff...".
- Never obvious. If any industry insider would give the same answer, rewrite it. Aim for a question with a contrarian or surprising answer.
- Cross-industry and history analogies are the brand. Build at least one question around a nerdy, specific parallel (Swiss mechanical watches vs quartz, Nokia vs iPhone, iPhone vs Android, gas stations, AC vs DC). Put the analogy inside the story question as an either/or rather than asking it separately.
- Short: each question 2 to 3 sentences, answerable out loud in about 2 minutes. Story block above each question: bold headline, 2 to 3 lines with the key number in bold, source links.

## News scan

Window: the past 7 days. Scope, in priority order:
1. EVSE business and policy: networks, pricing, utilization, reliability, NEVI and other federal or state funding, utility tariffs, demand charges, make-ready programs, NACS/J3400 transition at the site level.
2. Fleet electrification: depot charging, medium and heavy duty, fleet TCO, school and transit buses.
3. EV market: sales and share, OEM strategy shifts, used EV prices, model launches that change charging demand.
4. History rhymes: any story where electrification repeats an older build-out.

Storage and grid only when it directly touches charging sites.

Where to look (start here, go wider as needed): Electrek, InsideEVs, Utility Dive, Canary Media, Charged EVs, Reuters autos and energy, Bloomberg Green headlines, Tom Moloughney's State of Charge trackers, Paren reliability and pricing reports, Stable Auto, Cox Automotive / Kelley Blue Book EV sales reports, Argonne light-duty sales data, AFDC station counts, FHWA NEVI updates, state energy office and PUC dockets, FreightWaves, Trucking Dive, ACT News, CALSTART.

Rules:
- Pick stories that change a decision for a site host, operator or fleet, not the loudest headline.
- Every number gets an inline link to where it came from. Prefer the primary source (report, filing, press release, docket) over the article about it.
- Cross-check any number that carries the argument against a second source. If they disagree, say so or drop it.
- No quote longer than 15 words. Paraphrase.
- Don't repeat a story covered in the Topic log unless there is new data.

## Site links to use

Guides: /how-ev-charging-works/, /ev-charging-business-model/, /ev-charging-site-selection/, /ev-charging-station-financing/, /battery-storage-ev-charging/, /ev-charger-connectivity/, /buying-ev-chargers/, /fleet-ev-charging/, /ev-charging-benchmarks/, /ev-charging-glossary/.
Tools: /ev-charging-site-planner/, /ev-charger-installation-cost/, /sba-loan-calculator-ev-charging/, /fleet-charging-calculator/, /ev-charging-utilization-forecast/, /ev-charger-cellular-signal-check/.

## Art, figures and photos

Every post gets line art in the site's style. Photos are optional.

- **Header art (every post):** `posts/art/<slug>.svg`, `viewBox="0 0 720 150"`. Or set `art: <spot>` in front matter to reuse a site spot (basics, primer, realestate, finance, storage, connectivity, vendors, fleet, benchmarks). With neither, the post falls back to the generic blog spot.
- **Figures (one per post that has a number worth seeing):** a line of its own, `{{art <name> | Caption in Markdown.}}`, drawing from `posts/art/<name>.svg`, 720 wide, any height. Plays when scrolled into view. The caption is the figure's accessible label, so it must say what the figure shows, including the key numbers and the source. Conceptual figures say "Illustrative, not a forecast." No default-based calculator numbers.
- **Build from the parts kit:** `tools/parts.py` has ready pieces that stand on a ground line: `charger` (l2 or dc), `car`, `truck`, `store`, `hotel`, `house`, `depot`, `gas_pump` (1910s, for history), `pole`, `wires`, `transformer`, `badge`, `bolt`, `battery`, `cable`, `flowline`, `label`, plus `hbars` for bar figures. `write('<name>', body)` saves `posts/art/<name>.svg` (`h=None` sizes a figure to its content). `python3 tools/parts.py demo kit.html` writes a page showing every part and motion. Prefer parts over hand-drawn shapes so posts stay consistent; add a new part to the kit when a post needs one.
- **Drawing vocabulary** (from tools/spots.py): strokes `ln` (ink), `lt` (light line), `lb` (blue), `la` (amber), `dash`; fills `fm fw fi fb fa fas fs`; text classes `b` and `a`. Animations: `d` (draws a stroke; needs `pathLength="1"`, and it overrides `dash`), `fade`, `grow` (bars up), `growx` (bars across), `fill` and `filly` (fill across or up from `--from`, 0 to 1: battery charge, a gauge), `drive` (a vehicle rolls in from `--dx`, default -160px), `rise` (fades in while lifting: step-by-step diagrams), `flow` (moving dashes), `ping`, `bob`, and `count` on a `<text>` (its number counts up from `data-from`, default 0; the final value stays in the markup). Stagger with `style="--d:.3s"`; keep a figure's whole sequence under about 3 seconds.
- **Motion and position never share an element.** A motion class that moves things (`grow growx fill filly drive rise ping bob`) on an element that also has `transform="..."` makes it jump to the drawing's origin while it plays, and reduced-motion screenshots hide the bug. Put the position on an outer `<g transform>` and the motion on an inner `<g>`; `parts.at()` and the vehicle parts do this, and the build refuses the mistake.
- **Legibility:** header labels are 11px and hidden on phones, so header art must read without words. Figure text is 14px in a 720-wide drawing, which renders around 7px on a phone. Keep figure labels short and let the caption carry the numbers.
- **LinkedIn card (every post, Aatish's standing ask, 2026-12-14):** once the header art is final, run `python3 tools/og_images.py <slug>`. It writes `og/blog-<slug>.png` (1200x630): the title, the post's own header art, and a byline band. Commit it with the post. It is the link preview on LinkedIn and X, and the build uses it as the post's `og:image`. Also send it to Aatish with the preview link so he can attach it to his LinkedIn post. If the art or title changes, redraw it. `python3 tools/og_images.py posts` redraws every post card.
- **Check before pushing:** `SHOW_DRAFTS=1 python3 tools/build_pages.py`, then screenshot the post in light and dark, desktop and phone. Reduced-motion and no-JavaScript both show the finished drawing. Also take one screenshot with motion on, about 4 seconds after load, to catch anything that ends up in the wrong place.
- **Photos:** `{{photo <src> | alt text | credit in Markdown}}`. Store downloads in `img/blog/`, at most 1600px wide, JPEG around 80% quality.
  - First choice for history pieces: public-domain archives (Library of Congress, National Archives, Wikimedia Commons items marked public domain). Credit the archive.
  - Stock: Unsplash, through the Unsplash connector if it's connected. Use the image URL the API returns (Unsplash requires hotlinking) and credit "Photo: <name> on Unsplash" with both linked.
  - Never: news photos or anything scraped, AI images of real people, brands or places, or photos that identify XCharge sites or customers.

## Publishing

- Repo: github.com/aatishi4/the-charge-sheet. Branch `post/<slug>`; preview at `https://post-<slug>.the-charge-sheet.pages.dev/blog/<slug>/` (drafts show on previews, 404 on chargesheet.io).
- Build check before pushing: `SHOW_DRAFTS=1 python3 tools/build_pages.py` must run clean and the post must render.
- On "merge": schedule it (see Publishing schedule) and merge to main.
- If the push is refused (the scheduled session may not be authorized for the repo): save the post and a `git format-patch` somewhere Aatish can reach (the Project's `claude/blog-queue/`) and send them as files. Say plainly that it wasn't pushed.

## Publishing schedule

- Posts go live **Tuesdays and Thursdays at 7:00am Central**, ahead of every LinkedIn post that day (his earliest is 8:30am; teasers go at 9:30am). Moved from 9:00am on 2026-11-02. Scheduled posts carry `publish: YYYY-MM-DDT07:00:00-05:00` in front matter (use `-05:00` during daylight time, `-06:00` from the first Sunday in November to the second Sunday in March), and `date:` and the file name match that day. Scheduled posts have no `draft: true`.
- Until its publish time a post shows only on preview builds, with a "Scheduled <date>" badge. It is left out of the live blog, feed, sitemap and home page.
- A Cloudflare Worker (`workers/scheduled-publish/`, setup in DEPLOY.md section 10) checks `/blog/schedule.json` every 5 minutes and calls the Pages deploy hook as soon as a post's `publish:` time passes, so posts go up within a few minutes of 7:00am Central. The GitHub Scheduled publish workflow (`.github/workflows/scheduled-publish.yml`) is a backstop only: GitHub starts it hours late. `tools/due_posts.py` does its check; `BLOG_NOW=2026-10-13T14:05:00Z python3 tools/build_pages.py` shows what the live site will look like at a given time.
- On "merge": remove `draft: true`, give the post the next open slot (rules below), rename the file to that date, set `date:` and `publish:`, and merge to main. The post goes live at 7am on its day, not at merge. Tell Aatish the date it landed on.
- Slot rule: a weekly takes the earliest Tuesday that doesn't already hold a weekly, and any essay it displaces moves to the next open slot. Essays take the next open slot in order.
- A weekly that goes out more than a few days after its news opens with "Three things from <period> worth your time..." instead of "this week", and cross-links earlier posts it builds on.
- On a post's publish day, confirm `https://chargesheet.io/blog/<slug>/` returns 200 and the post is in `/blog/feed.xml`.

## History bank (leads to verify before using; add as you go)

- Before drive-in gas stations (first purpose-built ones around 1913), drivers bought gasoline at general stores, pharmacies and hardware stores. Curbside pumps at existing businesses: destination charging.
- AC vs DC, Edison vs Westinghouse (1880s to 1890s): a standards war won by the option that scaled cheaper. Parallel: CCS vs NACS vs CHAdeMO.
- Rural Electrification Administration (1936): private utilities wouldn't serve farms because density didn't pencil. Parallel: rural corridors, NEVI, "only charger for miles".
- Around 1900, electric cars were a large share of US cars; Detroit Electric and Baker sold to city buyers. Range, roads and the electric starter (1912) killed them.
- Hartford Electric Light Company ran a battery-swap service for electric trucks in the 1910s. Parallel: every swap startup since.
- Lincoln Highway (1913): a private coast-to-coast route built on sponsorship before federal money. Parallel: privately funded corridors.
- 1930s gasoline price wars and the rise of branded stations. Parallel: the fast-charging price war.
- Railroad gauge standardization. Verified 2026-09-28 (Wikipedia, Track gauge in the United States): starting May 31, 1886, Southern railroads moved one rail 3 inches, from 5 ft to 4 ft 9 in, on about 14,000 miles of track in about 36 hours; inside spikes were pre-driven at the new gauge. Parallel: connector transition. Asked 2026-09-28, skipped as too abstract; reuse only with a simpler question.
- Telephone interconnection and long-distance access rules. Parallel: roaming and open networks.
- Early ATM networks (proprietary until shared networks won). Parallel: charging network interoperability.
- The quartz crisis (1970s to 1980s): cheap, accurate quartz watches nearly wiped out Swiss mechanical watchmaking, which survived by becoming a luxury product. Parallel: ICE cars as the niche, emotional purchase once EVs are the default. (Aatish's idea.)

## Essay prompt bank (rotate; mark used with a date)

- What I'd tell a hotel owner who got a charger pitch this week. (Used 2026-09-24.)
- The line in the pro forma everyone gets wrong. (Used 2026-09-24.)
- Uptime numbers: why 97% can mean a broken site. (Used 2026-09-28.)
- What a demand charge actually did to a real site (anonymized).
- Hardware is a commodity; installation is not. Where the money goes.
- The site host pitch that works and the one that doesn't.
- What I learned taking a charging company public, that an operator can use.
- NACS for site hosts: what to do with the chargers you already own.
- Level 2 is underrated. Or overrated. Pick one.
- The first 90 days after a charger goes live.
- Why fleet charging is a scheduling problem pretending to be a hardware problem.
- Grants are not free money: the strings that cost the most. (Close to the Colorado question he skipped 2026-09-28; wait a few weeks.)
- What "open source" means for a charging business.
- The worst question a customer ever asked me that turned out to be the right one.
- Pricing: per kWh, per minute, idle fees, and what drivers actually respond to.
- Where the next 5 years of charging margin comes from, if anywhere.

## Topic log (one line per post; newest first)

Schedule set 2026-09-28, shifted 7 days later on 2026-09-29; 2026-10-19 run added a weekly and two essays. 2026-10-26 added the Tesla essay (Thu 11/12); 2026-11-02 run added the robotaxi weekly (Tue 11/17). Next open slot: Thu 2026-11-19 (-06:00). "Why I built The Charge Sheet" (Tue Oct 13) is pinned as the first post: never displace it, even for a weekly. 2026-12-14 run scheduled the consolidation weekly (Tue 12/15, merged on his say-so) and drafted the Minnesota-tax weekly, which takes Tue 2026-12-22 on merge.

- 2026-12-14 Monday run, weekly DRAFT (branch post/charging-is-fueling; takes Tue 2026-12-22 on merge): Charging is fueling. Tax it like fueling. Minnesota 5 cents/kWh from July 1, 2027, exempt under 50 kW and free charging, highest flat rate of 10 states (his take: charging is fueling, margins can carry it, show tax and base rate separately on signage, screen and backend, price it in as cost of goods, don't design around it); Charge with Uber at Electrify America, over 40% off, plus Voltera 822 stalls (his take: closer to Expedia selling empty off-peak rooms, but expect congestion at EA, plan for it, more distributed architecture); BNEF pack prices +5% to $117, North America +16% to $145, and BAAJA Section 2108 wholesale market access by about mid-2028 (his take: batteries where they make sense, grid services will pay over time, no change to build strategy for now). History rhymes: Oregon 1919 gas tax. Figure: charging-tax-by-state.
- 2026-12-15 Tue weekly (scheduled 2026-12-14): Consolidation is coming. The small site isn't going anywhere. Drafted 2026-11-09, refreshed with Mercedes HPC North America at 100 sites and 934 ports and no EVgo deal yet.
- 2026-11-17 Tue weekly (scheduled): Robotaxis are a new kind of tenant. Price them like real estate. Waymos filling San Diego fast chargers (his take: new tenant class, price like the real estate, landlords bake charging into the asset); California 97% per-port uptime rules (his take: good start, "dispensed" says nothing about how much power, needs open hourly port data like Tesla shares); Blink renames to Blink Energy, $100M ATM (facts only).
- 2026-11-12 Thu essay (scheduled): Tesla is franchising the Supercharger. Charging needs franchise rules. (41% fewer net new stalls, sessions +29%; Supercharger for Business is the McDonald's play; franchise bar: experience, 2 to 4 years of liquidity, brand standards, placement rules.)
- 2026-11-10 Tue essay (scheduled): Nobody lends on a charger. They lend on you. (his 22% two-year offer with his house as collateral; 12 to 20% typical; SBA works if you bring comparables and skin in the game; Fastned 6% driver bonds.)
- 2026-11-05 Thu essay (scheduled): Charging is a business, not a charity. (his 45-55 to 65 cent price steps, utilization up; pricing for convenience; Tesla +15%.)
- 2026-11-03 Tue essay (moved from 2026-10-27 for the weekly): Nobody gets ten sessions on day one.
- 2026-10-27 Tue weekly (scheduled): Flat utilization is a good sign. Paren Q3 sessions +26%, utilization 15.9% (his take: healthy market, hold at 11%); Tesla +15% vs others flat (short take); Fastned 6% retail bonds (short take).
- 2026-10-29 Thu essay (scheduled): Uptime says the charger is online. It doesn't say it works (his take: uptime means reporting; failures are POS/CMS/charger handoffs, pre-auth holds, port timeouts; measure first-time charge success, 80%+ is good). About 600 words; wants one anonymized story before it goes out.
- (was 2026-10-27, now 2026-11-03) Tue essay: Nobody gets ten sessions on day one (utilization ramp, with his one-a-week to two-to-three-a-day story over 2 to 2.5 years).
- 2026-10-22 Thu essay (scheduled): What I'd tell a hotel owner about a free charger (own it, don't sublease; finance it).
- 2026-10-20 Tue weekly (scheduled): Half the cables should still be CCS. Ionna's first NACS-only sites (his take: half the cables CCS until ~80% of new EVs have NACS); Tesla Semi volume production, 1.7 kWh/mile, 1.2 MW (his take: production isn't adoption); Colorado $23.2M for 270 ports at 35 sites (facts only).
- 2026-10-15 Thu weekly (scheduled): 2,500 electric semis ordered, zero chargers announced. ZET SCALE order (his take: chicken and egg, infrastructure cost vs diesel); California SB 969 / SB 1283 / AB 1820 (facts only); Cox August new EVs -46.9%, used +14.7% (facts only).
- 2026-10-13 Tue essay (scheduled, first post): Why I built The Charge Sheet.
- 2026-09-25 weekly (draft, not scheduled): fast-charging price war (Ionna, Walmart pricing), build-out outrunning utilization. Uses Paren Q1 numbers; Q2 is out. Refresh or retire.
