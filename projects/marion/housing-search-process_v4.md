# Team Marion: Housing Search Process

*AI-assisted canvassing and screening for the Richmond rental search. Version 4, revised October 25, 2026, from working sessions between Troy and Claude (with Rachel's input). This is the instruction document Claude follows when screening listings; update it whenever a lesson changes how screening should work.*

---

## 1. Purpose

Add a third leg to the search. Rachel and Darren have been canvassing; this process gives Troy a real role in canvassing despite a 40-hour work week, by having a saved search feed email alerts that Claude screens.

**This complements Rachel's work; it does not replace it.** Her judgment is built into the rules below (see the red-flag phrases), and the human steps (agent questions, visits, final calls) stay human.

The requirements themselves live in **Housing Requirements – Medium/Long Term** (Google Doc). This document is about *how* listings get screened against them.

**Where things live**
- **Housing Requirements – Medium/Long Term (Rev 1):** https://docs.google.com/document/d/1semQVnYj75kMAh_WJkUK2AXDwp7AfzykyTAyq0jxbqY/edit
- **Tracker – Both Phases:** https://docs.google.com/spreadsheets/d/1ulh3o3RwCzYsPazhewOGymJXVRXLE0LiHC3rqnvx4r8/edit
- **This document:** troy-kb repo, `C:\workspaces\troy-kb\projects\marion`

---

## 2. Who we're housing

The requirements say *what* the home needs. This section says *who* it's for, so judgment calls on near-misses and unknowns serve the actual people.

**Mom (Marion), 84**
- In treatment for lung cancer with a daily oral medication, started late October 2026. For now she's independent, energetic, and on the go; her nickname is the "Energizer Bunny."
- Her good stretch may not last indefinitely. The home should work on her harder days too: a short walk from bed to bathroom, a comfortable place to rest during the day.
- She leans toward the relocation and wants it in stages, not all at once.
- Her daily rhythms: an evening walk, two recliners for TV time, an afternoon nap.

**Dad (Thomas)**
- Uses a walker, and sometimes a wheelchair. His condition is progressive, so needs will tighten over time, not loosen.
- In his own words, he's "one fall away." Every step, threshold, and tub wall is a fall risk, not a mere inconvenience.
- The 2025 relocation into their current senior apartment was hard on him. He worries most about logistics and about the burden on his sons.
- **Screening implication:** when weighing near-misses, favor what's safest for Dad over what's nicest for everyone else.

**The second household: Darren, Tracy, and Argos**
- Darren and Tracy are retired, live largely in an RV, and spend time in California with family. Their time in Richmond may come in stretches rather than year-round. How much they'll be on site is an open family question.
- Argos is an 80 lb greyhound.
- **Screening implication:** E5 assumes Darren and Tracy on site. If that changes, E5 and E6 change with it. Note homes that would work either way.

**What's coming with them**
- Their own furniture, notably a split-king Sleep Number bed and two recliners. A furnished rental (furnished rentals are not out of scope) requires creative solutioning and possible implementation in stages.
- More belongings than a rental will hold. Off-site storage is expected; the goal is time to place things thoughtfully, not a landfill.

**Language to use**
- Say "relocation," not "move."
- Don't say "kept" or "keeping" about Mom's belongings; those words imply forever. Say "bring" or "brought."

**What changes these requirements**
- A change in Dad's mobility (walker to wheelchair full-time).
- A change in Mom's treatment or how she's tolerating it.
- A family decision about how much Darren and Tracy will be on site.

*Medical detail here is limited to what affects housing decisions, since this document may be shared.*

---

## 3. The pipeline at a glance

1. **Saved search** (Zillow, more sites later) filters the market and emails new listings to Troy's Gmail.
2. **Dedupe:** skip anything already on the tracker. Check the tracker first, every time; Rachel and Darren find listings too. *(Example: 14448 Ashleyville Ln arrived through the new search on Oct 25, but Darren had already put it on the tracker.)*
3. **Stage one, words check:** Claude reads the full description, glances at the cover photo, and screens out definite fails.
4. **Stage two, deeper look:** for survivors, Claude reviews every photo and any floor plan.
5. **Stage three, human questions:** Troy (or Rachel) asks the agent or owner what only they can answer, or the family visits.
6. **Tracker:** serious listings get a row, including ones that end up classified as having "Out" status.

**Verdicts are three, not two:**
- **Pass:** meets every Essential that can be judged so far.
- **Pass with flags:** reaches Troy, but marked with specific doubts to resolve.
- **Fail:** a definite miss on an Essential. Screened out.

**Verdicts** apply at every stage and get updated as a listing moves through. Stage one mostly decides Fail or forward; stage two confirms or overturns; stage three settles the flags.

**Rule: screen out only definite fails.** "Likely fail" and "unknown" move forward.

---

## 4. Operating mode

- **Now: hybrid.** Stage one can run in the background (Gmail and descriptions). Stage two runs when Troy says "run the deeper look," this could address a single listing, or multiple listings at a time--it's whatever has been built up, made it to Stage 2 (deeper look).
- **Troy's reactions set the order.** When Troy reacts to a stage-one batch ("click in," "most interested"), the listings he flags go first in stage two.
- **Later: fully background,** once this document is solid. Conditions: Troy's computer on and awake with the Claude desktop app open (the browser lives there), the scheduled task set to run without approvals, and the listing sites pre-allowed.
- **Each run starts fresh.** Before screening, it reads three things: this document, the Housing Requirements – Medium/Long Term doc, and the tracker (links in section 1, "Where things live"). It knows nothing else.

---

## 5. Saved search (Zillow)

Account: Troy's Zillow account on **troyrysedorph@gmail.com**, so alerts land in the Gmail Claude can read.

**One search: "Rental For The Rents"** ("the Rents" is the family's name for Mom and Dad). Alerts: **Instant.**

**ZIPs (five, Zillow's limit):** 23112, 23113, 23114, 23235, 23236.

**Filters:** For rent · **$2,250 to $10,000** · 4+ beds · 2+ baths · large dogs allowed · houses only (apartments, condos, townhomes excluded).
- **The $10,000 ceiling** is deliberate and matches the requirements document.
- **The $2,250 floor** (added Oct 25): listings below it consistently lacked the combination of features Mom and Dad need, and didn't feel like a place they belong. Hill Top ($2,050) and Adkins ($2,150) were the evidence. Zillow filters on base rent, so required monthly fees aren't counted against the floor.
- **Large dogs allowed** stays on. Unlike laundry, the pet field is never blank: a test on Oct 25 (14 results with the filter, 27 without) found every extra listing marked "No Pets" or small dogs only. The residual risk is a landlord who would negotiate ("no pets, but we can discuss"); Rachel's and Darren's canvassing covers that.

After any change to the search, ask Claude to **"check the search"**: Claude opens Zillow's saved-searches page, confirms there's only one search, and reads its ZIPs and filters against this section.

**Deliberately not filtered:**
- **In-unit laundry:** many listings leave the field blank (Liberty Oaks, Leiden), so the filter silently drops good ones.
- **Single-level / keywords:** Zillow's rental data has no stories or main-floor-bedroom fields, and listings describe the same layout in many ways ("downstairs master," "main level," "first-floor primary suite"). Language understanding does this job, not filters.
- **Move-in date:** leave off so earlier-available places still show.

**Zillow quirks learned the hard way:**
- **Five-region limit** per search. The search is now full; adding a ZIP means dropping one.
- **Editing a saved search spins off a new one** with a Zillow-chosen name. Delete the old one afterward so alerts don't double up.
- **No draw-a-boundary tool** on the current site.
- **"Results within 4 miles"** shown below the results are *not* part of the saved search and won't come as alerts.
- **The renter profile pop-up is optional.** Close it; the message still sends. Don't enter income or credit (the application plan is undecided).
- **Alerts only fire on new listings.** Anything already listed when a search is created needs a one-time manual sweep.

---

## 6. ZIP codes and E1

E1: ≤30 min to 919 Roll Dr and ≤40 min to Massey. Measured off-peak from each ZIP's center as Google Maps resolves it (Saturday, Oct 24).

| ZIP | Area | Roll Dr | Massey | Status |
|---|---|---|---|---|
| 23114 | Midlothian | 6 | 26 | In |
| 23112 | Midlothian (Brandermill, Woodlake, Swift Creek) | 12 | 24 | In |
| 23113 | Midlothian (Robious) | 12 | 28 | In |
| 23235 | Bon Air | 16 | 17 | In |
| 23236 | North Chesterfield | 15 | 19 | In |
| 23225 | Forest Hill, Woodland Heights | 20 | 13 | Out (Troy's call, Oct 25: too far in town; perceived distance) |
| 23220 | The Fan | 25 | 7 | Out (Troy's call) |
| 23832 | Chesterfield (Courthouse) | 18 | 25 | Candidate; big ZIP, far edge may run long |
| 23229 | Tuckahoe | 24 | 21 | Candidate |

Big ZIPs (23112, 23832) can straddle the E1 line at their edges. Include them and let screening catch fringe listings.

---

## 7. Stage one: the words check

Runs on every alert. Cheap.

1. **Read the entire description.** Never just the opening. *(Lesson: Maclear's "First-Floor Primary Suite" was past the first 700 characters, and a truncated read missed it.)* If a tool truncates the text, fetch the rest. If a read comes back blocked, strip URLs and the characters ? & = and read it again.
2. **Glance at the cover photo.** Note the stories and any visible front steps in a few words ("Cover: two-story, ~5 front steps" / "Cover: ranch, walkway"). This is a note and a way to set the stage-two order, **never a reason to fail:** Maclear looks two-story from the street and passes on its first-floor primary suite.
3. **Judge E2 by meaning, not keywords.** Single-level living for Mom and Dad means a bedroom, a full bath, the kitchen, and living space on one level. Accept any phrasing that says so.
4. **Definite fails:** the description puts every bedroom upstairs (War Admiral, Sagecreek), or describes a multi-level townhome layout with living space upstairs.
5. **Tub-only is a fail.** E7 requires a walk-in or roll-in shower on Mom and Dad's level; a tub/shower combination doesn't qualify. So if the only full bath on Mom and Dad's level is a tub/shower combination, it's a **Fail**, not a flag. *(Applied to Leiden, Oct 24.)* If the bath type is unknown, move it forward.
6. **Red-flag phrases** (Rachel's Castle Hill lesson): "optional," "flex room," "bonus room," "could be used as," "converted," "can configure as." Near a first-floor-bedroom claim, these mean **Pass with flags:** *verify it's a true bedroom (E2: a door that closes and a closet) with a real full bath.*
7. **Hints, not proof:** a half bath (2.5 baths) often means powder room downstairs and full baths upstairs. Three full baths in a newer build often means a first-floor suite.
8. Also note from the description: availability date, pets (and any weight limit), laundry, garage, lease terms, required monthly fees (for the all-in rent). Days on market can be noted as a fact; it isn't used in any step.

---

## 8. Stage two: the deeper look

Runs only on stage-one survivors. With the contact sheet (below), roughly 1 to 3 screenshots per listing plus a few zooms.

**Map the levels first.** Before judging bathrooms or rooms, work out where the entry, the parents' bedroom, a full bath, and the kitchen sit. If daily life requires stairs between any of them, the home fails main-level living (E2). When the listing doesn't say, look for: a floor plan, stair photos, 2.5 baths, or a railing in the living room.

**Then check in this order, and stop early if it fails:**

1. **Front entry photo first.** Count the steps. Is there a paved walkway (E12)? Is there a garage? *(This is the first thing a caregiver looks at; Troy spotted Liberty Oaks' steps immediately.)*
2. **If there's a garage,** the garage-to-house steps matter more than the front steps. Note them if visible; otherwise make it a stage-three question.
3. **Floor plan,** if any (often the last photos). It settles E2 outright (Liberty Oaks, Barnwell).
4. **Bathrooms:** walk-in shower or tub? Glass door, curb height, size. Room for a walker (E14 is about a 5-foot turning circle). A curtain rod across a tub wall means tub/shower combination.
5. **Rear entry:** deck or porch steps, in case it's the better way in.

**Entry steps don't fail a listing on their own.** Under E3, an entry that has a ramp, or could be made to have one, qualifies; E13 asks whether the landlord allows the ramp. A garage entry is often the best candidate, since a temporary ramp there doesn't alter the property's appearance. Record the step count and the approach; whether a ramp is allowed becomes a stage-three question. The path to that entry still has to be paved (E12).

**Techniques:**
- **Contact sheet.** Render every listing photo in one numbered grid in the browser tab, then screenshot it (scrolling for long listings) and zoom on the photos that matter. This replaced paging through photos one at a time. The script is in the appendix.
- **Few photos means stage three, not Fail.** With 10 to 14 photos, the photos often can't place the bedroom or the shower. Move it forward with questions (the undisclosed 23236 listing, Oct 24).
- **Photo order is evidence.** Listing photos usually follow a walk-through, so rooms shown before the staircase are likely on the main floor (Maclear).
- **Use description details as anchors.** A "vaulted ceiling" in the description plus a vaulted bedroom photo places that bedroom (Mill Spring).
- **Record entry steps as a count,** not just pass/fail. Four steps with a walkway (Mill Spring) is a far better ramp prospect than six steps on pine straw (Liberty Oaks). Rough ramp length: about 1 foot per inch of rise.
- Photos flatter. Treat the read as a first pass, not a verdict.

---

## 9. Stage three: human questions

When a listing clears stages one and two as far as they can go, the deciding facts come from a person.

- **Claude drafts the questions from the question bank below, using its wording.** Don't write questions from scratch. If a listing needs a question the bank doesn't have, draft it, flag it as new, and propose adding it to the bank.
- **Claude drafts in a code block,** so the text pastes cleanly. **Troy or Rachel sends it**, typically through Zillow's "Ask a question" button.
- **Replies arrive in Troy's Gmail.** Claude reads them and updates the verdict.
- Keep the first message short and deal-breaker-focused. Ramp, grab-bar, pet, and lease questions can follow if the first answers are good.

**Question bank:**
- Is there a bedroom on the first floor? *(Ask first, when the listing doesn't make the bedroom's floor clear.)*
- Is the downstairs bedroom a permanent bedroom, with a door that closes and a closet?
- Do any of the downstairs bathrooms have a low-step way into the shower?
- How many steps are there from the garage into the house?
- Would the owner allow a ramp at the entry and grab bars in the bathroom?
- There's an 80 lb greyhound family member, Argos. Would Argos be allowed?
- Is the availability date current? Could it be earlier?
- How flexible is the lease term?

Opening line that has worked: *"Hi, we're looking for a home for my elderly parents; my father uses a walker."*

---

## 10. Tracker logging

- **The tracker is read-only for Claude.** Claude drafts rows; Troy pastes them in himself, one at a time.
- **Rows for serious listings,** including ones that end up Out. The Out rows preserve the learning.
- Follow the tracker's column order exactly (Num through Link), as tab-separated text in a code block.
- **Status:** Looking / Contacted / Visited / Out. **Contacted means a question is out and we're waiting on an answer.** Status does double duty (what we've done, and in the case of Out, the verdict). Not perfect, but good enough; no separate Verdict column.
- **Notes start with the verdict** ("Pass with flags: walk-in shower floor unknown") and end with a one-line summary ("Great layout undone by entry and bath").
- **Actions Taken records provenance:** where it was found (e.g., "Rental For The Rents alert"), who reviewed it (Claude stage two, Troy, Rachel), messages sent.
- Shared document: no personal reactions in Notes.

---

## 11. Words we use

These terms are an agreement in both directions. When Troy or Rachel uses a word that doesn't seem to fit what they mean, Claude asks before acting on it, rather than guessing.

- **Geography:** the map and the drive times. "Geographically strong" means the drive times are likely to be pleasing. It says nothing about the neighborhood.
- **Neighborhood:** the feel and the upkeep. "Bad location" usually means a neighborhood judgment: not a place for Mom and Dad.
- **"Good location":** generic; probably both geography and neighborhood. If it matters to a decision, ask which.
- **"A gem":** unqualified, a property that seems to fire on all cylinders. Not a geography term.
- **Perceived distance:** rare. A place that feels far even when the drive times work (Woodland Heights).
- **Neighborhood calls belong to Troy and Rachel.** Claude records them; Claude doesn't make them.

---

## 12. Roles

- **Claude:** screens alerts (stages one and two), drafts questions, reads replies, drafts tracker rows (read-only access; Troy pastes), measures drive times, checks the saved search.
- **Troy:** owns the saved search and accounts, sends questions, makes final calls on what reaches the tracker, pastes tracker rows.
- **Rachel:** role **TBD**, to be settled on her terms. Natural fits: daytime agent questions (stage three), rigorous review of flagged finds, her own canvassing as before. Her Castle Hill lesson is already built in.
- **Darren:** shared tracker access; his Feeder list is a separate source.

---

## 13. Calibration cases

**West sweep, October 24**

| Listing | Verdict | Why |
|---|---|---|
| 16001 Maclear Dr | **Pass**, contacted | First-floor primary suite with glass walk-in shower; 2-car garage; 13/27 min |
| 5813 Mill Spring Ln | **Pass with flags**, contacted | "Optional downstairs master" (red flag); one walk-in shower, floor unknown; 4 steps with walkway |
| 14011 Liberty Oaks Ct | **Out** | Floor plan confirms main-level living, but ~6 steps on pine straw, no garage, small baths with a tub |
| 11713 Leiden Ln | **Fail** | Two downstairs bedrooms, but both baths are tubs (E7 shower rule) |
| 13737 War Admiral Dr | **Fail** (stage one) | All bedrooms upstairs |
| 2905 Sagecreek Cir | **Fail** (stage one) | Bedrooms upstairs |
| Woodlake ranch (Furnished Finder) | Looking, fails E6 as written | 3 BR only; fits Mom and Dad plus a spare |
| 2311 Castle Hill Rd | **Out** | The original misleading listing: "first-floor living" was a powder room with a shower squeezed in |

**East sweep, October 24** (none of these went on the tracker)

| Listing | Verdict | Why |
|---|---|---|
| Undisclosed address, 23236 ($3,345 furnished) | **Pass with flags**, question sent Oct 24 | Two-story colonial; primary suite has a glass walk-in shower, but its floor is unknown; only 10 photos; 2-car garage; ~5–6 front steps |
| 2018 Orangewood Rd | **Fail** | Two-story; both baths tub/shower; "can configure as 5 bedrooms" |
| 9106 Barnwell Cir | **Fail** | Floor plan: all bedrooms upstairs (the 2.5-bath pattern); upstairs baths are tubs |
| 325 Fairwood Dr | **Fail** | Split-level: kitchen, bedrooms, and den on three levels; a good walk-in shower couldn't save it |
| 712 Hill Top Dr | **Fail** | Full bath is a tub/shower; second bath unconfirmed. Now below the price floor |
| 821 Adkins Rd | **Fail** (very likely) | Split-foyer (stair railing in the living room); one tub bath. Now below the price floor |
| 901 W 30th St, 401 W 24th St | **Out** (Troy's call) | Perceived distance; 23225 since dropped |

Still unreviewed: 5908 Gates Mill Pl, 2206 Adelay Dr, 5801 Bent Creek Rd.

---

## 14. Open items

1. [ ] Gmail label and filter ("Housing Alerts") so alerts form one clean pile.
2. [ ] Finish the unreviewed listings: Gates Mill, Adelay, Bent Creek.
3. [ ] Decide 3+ vs 4+ bedrooms (the Woodlake question). The search is currently set to 4+.
4. [ ] Settle Rachel's role with her.
5. [ ] Family decision on the rental application (whose income and credit), before any site's renter profile gets filled in.
6. [ ] Second listing site with the same recipe (Realtor.com or Redfin; Furnished Finder has produced a lead).
7. [ ] Ask whether the post-chemo rationale for E8 still applies to Mom's oral medication (pharmacist, Oct 26).
8. [ ] First background test run, now that this document has been through a revision.

**Closed in version 4:** large-dogs filter (kept; see section 5); links to the Requirements doc and tracker (section 1); runs read the Requirements and tracker (section 4); aligned with Requirements Rev 1 (E2 true bedroom, E3 ramp logic, E7 shower rule).

**Closed in version 3:** alert frequency (Instant); one-time East sweep (done Oct 24); Verdict column (not adding; see section 10); East/West split (merged into one search).

---

## Appendix: contact-sheet script

Run in the browser tab with the javascript tool, from any zillow.com page. It replaces that tab's page with the photo grid, so use a working tab. Pass a listing's `/homedetails/...` URL.

```javascript
window.sheet = async (url) => {
  const html = await fetch(url).then(r => r.text());
  const m = html.match(/<script id="__NEXT_DATA__"[^>]*>([\s\S]*?)<\/script>/);
  const j = JSON.parse(m[1]);
  const c0 = j.props.pageProps.componentProps.gdpClientCache;
  const c = typeof c0 === 'string' ? JSON.parse(c0) : c0;
  const p = c[Object.keys(c)[0]].property;
  const ph = (p.responsivePhotos || []).map(x => {
    const s = x.mixedSources?.jpeg || [];
    const pick = s.find(z => z.width >= 384) || s[s.length - 1];
    return pick?.url;
  }).filter(Boolean);
  document.body.innerHTML = '<div style="display:grid;grid-template-columns:repeat(6,1fr);gap:3px;background:#fff">' +
    ph.map((u, i) => '<div style="position:relative"><img src="' + u + '" style="width:100%;height:170px;object-fit:cover"><span style="position:absolute;top:2px;left:2px;background:yellow;font:bold 14px Arial;padding:1px 4px">' + (i + 1) + '</span></div>').join('') +
    '</div>';
  document.body.style.margin = '0';
  document.documentElement.style.overflow = 'auto';
  document.body.style.overflow = 'auto';
  document.body.style.height = 'auto';
  window.scrollTo(0, 0);
  return ph.length;
};
```

The same `property` object holds the full `description`, `price`, `bedrooms`, `bathrooms`, `livingArea`, and `daysOnZillow`. Scroll the grid with `window.scrollTo(0, <pixels>)`.
