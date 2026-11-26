# Team Marion: Housing Search Process

*AI-assisted canvassing and screening for the Richmond rental search. Version 2, revised October 24, 2026, from a working session between Troy and Claude (with Rachel's input). This is the instruction document Claude follows when screening listings; update it whenever a lesson changes how screening should work.*

---

## 1. Purpose

Add a third leg to the search. Rachel and Darren have been canvassing; this process gives Troy a real role in canvassing despite a 40-hour work week, by having saved searches feed email alerts that Claude screens.

**This complements Rachel's work; it does not replace it.** Her judgment is built into the rules below (see the red-flag phrases), and the human steps (agent questions, visits, final calls) stay human.

The requirements themselves live in **Housing Requirements – Medium/Long Term** (Google Doc). This document is about *how* listings get screened against them.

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
- Don't describe Mom's belongings as being "kept" or "keeping."

**What changes these requirements**
- A change in Dad's mobility (walker to wheelchair full-time).
- A change in Mom's treatment or how she's tolerating it.
- A family decision about how much Darren and Tracy will be on site.

*Medical detail here is kept to what affects housing decisions, since this document may be shared.*

---

## 3. The pipeline at a glance

1. **Saved searches** (Zillow, more sites later) filter the market and email new listings to Troy's Gmail.
2. **Dedupe:** skip anything already on the tracker.
3. **Stage one, words check:** Claude reads the full description and screens out definite fails.
4. **Stage two, deeper look:** for survivors, Claude reviews photos and any floor plan.
5. **Stage three, human questions:** Troy (or Rachel) asks the agent or owner what only they can answer, or the family visits.
6. **Tracker:** serious listings get a row, including ones that end up classified as having "Out" status.

**Verdicts are three, not two:**
- **Pass:** meets every Essential that can be judged so far.
- **Pass with flags:** reaches Troy, but marked with specific doubts to resolve.
- **Fail:** a definite miss on an Essential. Screened out.

**Rule: screen out only definite fails.** "Likely fail" and "unknown" move forward.

---

## 4. Operating mode

- **Now: hybrid.** Stage one can run in the background (Gmail and descriptions). Stage two runs when Troy says "run the deeper look," this could address a single listing, or multiple listings at a time--it's whatever has been built up, made it to Stage 2 (deeper look).
- **Later: fully background,** once this document is solid. Conditions: Troy's computer on and awake with the Claude desktop app open (the browser lives there), the scheduled task set to run without approvals, and the listing sites pre-allowed. Each run starts fresh and knows only what this document says.

---

## 5. Saved searches (Zillow)

Account: Troy's Zillow account on **troyrysedorph@gmail.com**, so alerts land in the Gmail Claude can read.

| Search (Zillow's name) | ZIPs |
|---|---|
| For Rent in 23114, 23112, 2311… ("West") | 23112, 23113, 23114 |
| For Rent in 23236, 23235, 2322… ("East") | 23225, 23235, 23236 |

**Filters on both (must stay identical):** For rent · up to $10,000 · 4+ beds · 2+ baths · large dogs allowed · houses only (apartments, condos, townhomes excluded).

After any change, ask Claude to **"diff the searches"**: Claude reads both searches' settings from Zillow's saved-searches page and confirms they match.

**Deliberately not filtered:**
- **In-unit laundry:** many listings leave the field blank (Liberty Oaks, Leiden), so the filter silently drops good ones.
- **Single-level / keywords:** Zillow's rental data has no stories or main-floor-bedroom fields, and listings describe the same layout in many ways ("downstairs master," "main level," "first-floor primary suite"). Language understanding does this job, not filters.
- **Move-in date:** leave off so earlier-available places still show.

**Zillow quirks learned the hard way:**
- **Five-region limit** per search, hence the West/East split (each has two spare slots).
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
| 23114 | Midlothian | 6 | 26 | In (West) |
| 23112 | Midlothian (Brandermill, Woodlake, Swift Creek) | 12 | 24 | In (West) |
| 23113 | Midlothian (Robious) | 12 | 28 | In (West) |
| 23235 | Bon Air | 16 | 17 | In (East) |
| 23236 | North Chesterfield | 15 | 19 | In (East) |
| 23225 | Forest Hill | 20 | 13 | In (East) |
| 23220 | The Fan | 25 | 7 | Out (Troy's call) |
| 23832 | Chesterfield (Courthouse) | 18 | 25 | Candidate; big ZIP, far edge may run long |
| 23229 | Tuckahoe | 24 | 21 | Candidate |

Big ZIPs (23112, 23832) can straddle the E1 line at their edges. Include them and let screening catch fringe listings.

---

## 7. Stage one: the words check

Runs on every alert. Cheap.

1. **Read the entire description.** Never just the opening. *(Lesson: Maclear's "First-Floor Primary Suite" was past the first 700 characters, and a truncated read missed it.)*
2. **Judge E2 by meaning, not keywords.** Single-level living for Mom and Dad means a bedroom, a full bath, the kitchen, and living space on one level. Accept any phrasing that says so.
3. **Definite fails:** the description puts every bedroom upstairs (War Admiral, Sagecreek), or describes a multi-level townhome layout with living space upstairs.
4. **Tub-only is a fail.** E2 already requires that "the shower has a low step or is roll-in." So if the only full bath on Mom and Dad's level is a tub/shower combination, it's a **Fail**, not a flag. *(Applied to Leiden, Oct 24.)* If the bath type is unknown, move it forward.
5. **Red-flag phrases** (Rachel's Castle Hill lesson): "optional," "flex room," "bonus room," "could be used as," "converted." Near a first-floor-bedroom claim, these mean **Pass with flags:** *verify it's a true bedroom (closet, a door that closes) with a real full bath.*
6. **Hints, not proof:** a half bath (2.5 baths) often means powder room downstairs and full baths upstairs. Three full baths in a newer build often means a first-floor suite.
7. Also note from the description: availability date, pets (and any weight limit), laundry, garage, lease terms, required monthly fees (for the all-in rent).

---

## 8. Stage two: the deeper look

Runs only on stage-one survivors. Expensive: roughly 15 screenshots and several minutes per listing.

**Check in this order, and stop early if it fails:**

1. **Front entry photo first.** Count the steps. Is there a paved walkway (E12)? Is there a garage? *(This is the first thing a caregiver looks at; Troy spotted Liberty Oaks' steps immediately.)*
2. **If there's a garage,** the garage-to-house steps matter more than the front steps. Note them if visible; otherwise make it a stage-three question.
3. **Floor plan,** if any (often the last photo). It settles E2 outright (Liberty Oaks).
4. **Bathrooms:** walk-in shower or tub? Glass door, curb height, size. Room for a walker (E14 is about 5 feet of turning space).
5. **Rear entry:** deck or porch steps, in case it's the better way in.

**Techniques:**
- **Photo order is evidence.** Listing photos usually follow a walk-through, so rooms shown before the staircase are likely on the main floor (Maclear).
- **Use description details as anchors.** A "vaulted ceiling" in the description plus a vaulted bedroom photo places that bedroom (Mill Spring).
- **Record entry steps as a count,** not just pass/fail. Four steps with a walkway (Mill Spring) is a far better ramp prospect than six steps on pine straw (Liberty Oaks). Rough ramp length: about 1 foot per inch of rise.
- Photos flatter. Treat the read as a first pass, not a verdict.

---

## 9. Stage three: human questions

When a listing clears stages one and two as far as they can go, the deciding facts come from a person.

- **Claude drafts the questions** (in a code block, so they paste cleanly). **Troy or Rachel sends them**, typically through Zillow's "Ask a question" button.
- **Replies arrive in Troy's Gmail.** Claude reads them and updates the verdict.
- Keep the first message short and deal-breaker-focused. Ramp and grab-bar questions can follow if the first answers are good.

**Question bank:**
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

- **Rows for serious listings,** including ones that end up Out. The Out rows preserve the learning.
- Follow the tracker's column order exactly (Num through Link), as tab-separated text in a code block.
- **Status:** Looking / Contacted / Visited / Out. Put "Pass with flags" and the flags in Notes.
- **Actions Taken records provenance:** where it was found (e.g., "West Zillow saved-search sweep"), who reviewed it (Claude stage two, Troy, Rachel), messages sent.
- Shared document: no personal reactions in Notes.
- End Notes with a one-line verdict ("Great layout undone by entry and bath").

---

## 11. Roles

- **Claude:** screens alerts (stages one and two), drafts questions, reads replies, drafts tracker rows, measures drive times, diffs saved searches.
- **Troy:** owns the saved searches and accounts, sends questions, makes final calls on what reaches the tracker.
- **Rachel:** role **TBD**, to be settled on her terms. Natural fits: daytime agent questions (stage three), rigorous review of flagged finds, her own canvassing as before. Her Castle Hill lesson is already built in.
- **Darren:** shared tracker access; his Feeder list is a separate source.

---

## 12. Calibration cases (October 24 sweep, West)

| Listing                           | Verdict                               | Why                                                                                                  |
| --------------------------------- | ------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| 16001 Maclear Dr                  | **Pass**, contacted                   | First-floor primary suite with glass walk-in shower; 2-car garage; 13/27 min                         |
| 5813 Mill Spring Ln               | **Pass with flags**, contacted        | "Optional downstairs master" (red flag); one walk-in shower, floor unknown; 4 steps with walkway     |
| 14011 Liberty Oaks Ct             | **Out**                               | Floor plan confirms main-level living, but ~6 steps on pine straw, no garage, small baths with a tub |
| 11713 Leiden Ln                   | **Fail**                              | Two downstairs bedrooms, but both baths are tubs (E2 shower rule)                                    |
| 13737 War Admiral Dr              | **Fail** (stage one)                  | All bedrooms upstairs                                                                                |
| 2905 Sagecreek Cir                | **Fail** (stage one)                  | Bedrooms upstairs                                                                                    |
| Woodlake ranch (Furnished Finder) | Looking, fails E6 as written          | 3 BR only; fits Mom and Dad plus a spare                                                             |
| 2311 Castle Hill Rd               | Out (still says "Visited" on tracker) | The original misleading listing: "first-floor living" was a powder room with a shower squeezed in    |

Still unreviewed in West: 5908 Gates Mill Pl, 2206 Adelay Dr, 5801 Bent Creek Rd.

---

## 13. Open items

- [ ] Alert frequency on both searches: Instant or Daily.
- [ ] Gmail label and filter ("Housing Alerts") so alerts form one clean pile.
- [ ] One-time sweep of the East search.
- [ ] Finish West: Gates Mill, Adelay, Bent Creek.
- [ ] Decide 3+ vs 4+ bedrooms (the Woodlake question).
- [ ] Settle Rachel's role with her.
- [ ] Family decision on the rental application (whose income and credit), before any site's renter profile gets filled in.
- [ ] Second listing site with the same recipe (Realtor.com or Redfin; Furnished Finder has produced a lead).
- [ ] Consider a "Verdict" column on the tracker if Pass with flags proves useful.
- [ ] Ask whether the post-chemo rationales for E7 and E8 still apply to Mom's oral medication (pharmacist, Oct 26).
- [ ] First background test run, once this document has been through a revision.
