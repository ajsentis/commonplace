# The Iara Handbook

**Version 1.0, 2026-08-13**

Iara (Inbox, Areas, Resources, Archive) is an organizational scheme based on PARA, with the Projects folder hollowed out: projects live in the task manager, and the vault keeps one hub note for each.

Iara has three components:

- A pocket notebook for capture.
- Super Productivity for anything actionable.
- The Obsidian vault for reasoning and reference.

One idea governs all of it: every captured item gets exactly one destination, and the destination follows from how long the item has to survive.

Read §1 through §3. The rest is procedure for reference, and Appendix A is setup you do once.

---

## 1. The rules

Everything derives from these. When a procedure further down conflicts with one, the rule wins.

1. **One destination per captured item.** Never two.
2. **Links point outward from Obsidian.** Obsidian notes reference SP project names and external URLs. What travels back is a name, never content.
3. **Reasoning lives in Obsidian.** No exceptions.
4. **If the text dies with the task, it is not a permanent note.**
5. **A permanent note gets at least one link before you close it.** An unlinked claim is unfinished. Reference notes are exempt (§7).
6. **Never transcribe a backlog.**
7. **Resources stays flat.** Structure comes from links, not folders.
8. **The weekly review happens even when the week was thin.**
9. **Change Iara at most once a month, and write down why** (§15).

---

## 2. The components and their structure

Three permanent components, each with one job, plus an optional fourth slot for heavyweight projects. The system works only if the boundaries hold.

| Component | Job | Never holds |
|---|---|---|
| **Pocket notebook** | Fleeting capture, all day | Anything permanent |
| **Super Productivity** (SP) | Everything actionable | Reasoning, reference |
| **Obsidian** | Ideas, reasoning, reference, research | Task lists, project schedules |
| *(optional)* **Project tool** | Logistics for one big project: dates, dollars, vendors, decisions-of-record | Thinking, research |

Projects live in SP, Obsidian keeps one hub note each, and everything else worth keeping lives in Resources (§7).

### Inside the vault

The whole structure is eight folders. Any item can be placed by answering two questions: how long does it have to survive, and do you maintain it or merely know it?

| Folder | What it holds |
|---|---|
| **`00 Inbox`** | Only what you genuinely cannot route yet. A one-week lease, not a destination |
| **`10 Areas`** | Ongoing responsibilities, one dashboard note each: the present state of what you maintain |
| **`20 Resources`** | Claims, MOCs, and everything kept for reference (§7). The bulk of the vault |
| **`30 Archive`** | Finished projects, retired Areas, anything inert. Out of sight, never deleted |
| **`Daily`** | One note per day: capture fallback, working log, and the only chronology |
| **`Projects`** | One hub note per *active* project — the Obsidian end of a project that lives in SP (§10) |
| **`Templates`** | The four note types whose shape you know in advance (Appendix A) |
| **`_attachments`** | Sketch photos, PDFs, images. The underscore sorts it out of the way |

The index numbers hold the folders in order, most urgent to most inert. Nothing nests: Resources stays flat by rule 7, and the rest hold one note per thing.

**`10 Areas` holds responsibilities, not topics.** Each is one dashboard note: current state, standing facts, open threads, links to the relevant projects and MOCs. `Home.md` carries the age of the roof and whether the HVAC is worth another service call. You will never finish "Home." That is what makes it an Area. `Finances`, `Health`, `Work` often round out the rest of the list. **Keep it under ten.**

**`Daily` is the vault's only chronology.** One dated line under *Log* per thing that happened, linked to what it belongs to. That is what lets every other note stay in the present tense, and what makes overwriting an Area note safe.

**Areas versus Resources:** Areas are responsibilities you maintain; Resources are things you know about or keep, where a claim like `Panel-ready appliances constrain cabinet depth` sits flat next to a four-line `Kitchen paint colors`. If you're unsure where it should be, it probably belongs in `20 Resources`.

### Inside Super Productivity

SP mirrors the live half of PARA and nothing else. Two kinds of project, and the kind decides the lifespan.

| SP project | Mirrors | Ends |
|---|---|---|
| One per **Area** | `10 Areas/Home.md` | Never. The responsibility is permanent |
| One per **active project** | `Projects/Powder Room.md` | At close-out. Completed, then archived (§10) |

Your Areas barely change, so the list is those plus however many projects are actually running. Under ten of the first and a handful of the second is a list you can read at 7am, which is the only property that matters.

**Area projects are what make rule 1 work.** "Reseal the deck" is actionable and belongs to no project, so without a `Home` project in SP it has nowhere to land — and things with nowhere to land come back as a second inbox somewhere.

**Names match exactly.** The SP project name is the Obsidian note title, character for character: `Home` and `Home.md`, `Powder Room` and `Projects/Powder Room.md`. That matching string is the entire integration (§11), so type it carefully once and never rename casually. An Area project carries its Area note's title and nothing else, since an Area has no logistics that expire.

**Tasks land in a project when they are routed, never before.** The nightly pass already decides where each item goes (§3). Your SP Inbox should stay empty, and anything sitting in it at the weekly review was routed lazily.

**Subtasks: one level, and only to break up a task you will finish in one sitting.** If a task needs a plan it is a project. If a project needs a plan, that plan is in the hub's open questions (§10).

**Dates only when the date is real.** A deadline, an appointment, a thing that must happen before another thing. Everything else stays in its project until you pull it into today. Scheduling work you merely intend to do turns the calendar into a backlog you re-schedule every morning (rule 6).

**Tags: start with none.** Projects answer "what is this for" and dates answer "when". A context tag like `@errand` earns its place the first time you are standing in a hardware store wanting that list, and not one day before.

**Leave the rest switched off** — time tracking, pomodoro, metrics, break reminders, issue integrations. If a number does not appear in the health check, you do not need the feature that generates it (§13).

### The fourth slot

Some projects have enough moving logistical parts — a renovation, a move, a wedding — to justify a dedicated tool for a while. Treat it as **temporary infrastructure, not part of the system.** Stand it up for one project, tear it down after.

- Logistics only. Reasoning stays in Obsidian.
- Structure edits max once every two weeks. More than that and you are playing with the tool instead of doing the project.
- Batch updates into the weekly review, never nightly.
- **Decide the exit at setup time.** When the project ends, archive the tool and write one Obsidian note of lessons learned. That note is the durable artifact; everything else can disappear.

---

## 3. Routing

The core operation. Every captured item gets exactly one destination.

| The item is… | It goes to… |
|---|---|
| Actionable | **Super Productivity** |
| Logistics for the big project (date, dollar, vendor, decision) | **Project tool** if one is running; otherwise the project hub |
| A reusable idea or principle | **Obsidian permanent note** in Resources, linked on creation |
| Something you will look up rather than think about | **Obsidian reference note** in Resources, unlinked is fine. One line about something you maintain goes in the Area note (§7) |
| A document someone else wrote | **The link**, cited from the note that uses it. A copy only if it must survive (§7) |
| Context worth keeping but not thinking | **Obsidian daily note** |
| Something that happened | **Obsidian daily note**, one line under *Log*, linked to what it belongs to |
| Nothing | Cross it out |

### When two destinations seem to apply

They rarely do. Usually you are treating two items as one.

- **Actionable *and* a principle.** Two items from one line of handwriting. The action goes to SP tonight, the claim becomes a permanent note tonight, and neither is a copy of the other.
- **A decision.** The decision plus one line of why goes on the record (project tool, or the hub's *Decisions & reasoning*), and the full reasoning goes to a permanent note linked from that record (§11).
- **Genuinely undecidable.** `00 Inbox`, one-week lease (§5).

**The five-second rule.** If routing takes longer than five seconds you are deliberating, not routing. Take the cheaper option: Resources over Areas, daily note over permanent note, delete it rather than put it in the Inbox.

---

## 4. The day

### Capture, all day

The notebook is the primary surface. **Star a page as you write it** if it will need routing, and date every page. The nightly pass then skims for stars instead of re-reading everything. The notebook is itself an archive, which is what makes rule 6 affordable: unstarred pages are not lost, they are just not worth moving.

When the notebook is not on you, the **Obsidian daily note** is the only digital fallback. Not the phone's notes app, not an email to yourself, not an SP inbox task.

### The nightly pass: 5 to 10 minutes

1. Open the notebook to today's starred pages.
2. Route each item to exactly one destination (§3).
3. Write any permanent notes in your own words, each linked to an existing note before you close it.
4. Cross out what did not graduate.
5. Route anything captured in the daily note, then clear it.
6. Tick the checkbox in the daily note.

**Two out of eleven items transferred is a good night.** One to three permanent notes a day is realistic, and zero is common.

### After a gap

Handle only starred pages from the last 48 hours. Everything older stays on paper, permanently. No catch-up session, no list of the days you missed. The backlog is what kills the habit, so the backlog does not get to exist.

---

## 5. The weekly review: 30 minutes, same slot every week

This is where the system corrects itself.

1. **Re-read the week's permanent notes.** Sharpen the wording or delete the note. A note you cannot defend a week later was a transcription.
2. **Link the orphan claims.** A permanent note with no backlinks gets connected or gets cut. Reference is exempt (§7).
3. **Empty `00 Inbox`.** Route or delete. Nothing carries over twice.
4. **Batch the external project-tool updates.** Big projects move at weekly cadence anyway, and nightly logistics entry is where friction starts.
5. **Look for a cluster of roughly ten notes on one theme.** If you find one, write the MOC (§8). If not, write nothing.
6. **Review the SP project list against reality.** Close what is done, and check that every SP project that is not an Area still has a live hub note.
7. **Check the health numbers** (§13).

End state: Inbox empty, no orphan claims from this week, SP list matching what you are actually doing.

---

## 6. Longer cycles

### Monthly: 20 minutes

- **Archive sweep.** Every finished project moves to `30 Archive` with the full close-out (§10). Half-archived projects are the most common source of vault confusion.
- **Areas audit.** Is each one still a responsibility you hold? Retired Areas go to Archive, and the count stays under ten. Rewrite *Current state* while you are there — it is the only text in the vault meant to go stale, so overwrite it and leave the history in the daily notes.
- **Orphan sweep.** Find permanent notes with no backlinks that survived past the week they were written. Connect or cut. Unlinked reference is not a finding (§7).
- **System change window.** Search `tag:#iara` and read the last change note first: it says what to check this month. This is the only time you may change Iara itself (§15), and usually the answer is no change.

### Quarterly: 45 minutes

- **Restore test.** Recover one note and one attachment from backup to a scratch location. An unverified backup is not a backup (§14).
- **SP data export**, to the same location every time.
- **MOC health** (§8). An MOC that lists forty notes without commentary is a folder in disguise. Split it, or write the sentence that says why each group hangs together.
- **Attachments check.** Caption images that have none, or delete them (§12).
- **Month three only:** the plugin freeze lifts (Appendix A).

### Yearly: one sitting

Read the Archive index and the year's MOCs. The question is not "what did I do" but **"which claims turned out to be wrong?"** Correct or delete those. A permanent note you no longer believe is worse than no note.

---

## 7. What lives in Resources

Resources is the reference drawer: everything worth keeping that is not a responsibility and not a project. Permanent notes are one resident of several, and the only one the claim rule governs.

| Kind | Titled | The rule on it |
|---|---|---|
| **Permanent note** | as a claim — `Slab moisture gates flooring choice` | Your thinking. Linked before you close it (rule 5) |
| **MOC** (§8) | by topic — `Home Renovation MOC` | Groups your claims and says why each group holds |
| **Explainer** | by topic — `How radiant floor heating works` | How something works. A description is not an argument, so it is not claim-titled |
| **Literature note** | by source — `Fine Homebuilding — subfloor prep, Mar 2024` | One source in your words. Write it when the source is worth revisiting and has not yet produced a claim of yours. When it does, that claim cites this note |
| **Kept source** | `src - Bosch SHX78 install manual` | Verbatim third-party text, kept only when the document itself must survive |
| **Raw reference** | by what you will type to find it — `Kitchen paint colors` | Copied on purpose. Rephrasing a model number is a transcription error waiting to happen |
| **Collection** | by what it collects — `Books read 2026` | A list, kept as a list. Commentary means thinking, and the thinking leaves for a note of its own |

### Permanent notes require links

Unconnected reasoning is inert, so rule 5 makes you link the note while you still remember why you wrote it.

Only notes that carry your thinking fall under rule 5, and your own words do not decide which those are: a literature note is entirely in your words and still holds someone else's thinking. What makes a note yours is the claim. Reference notes carry someone else's thinking or nobody's, so they are titled for lookup and owe no links. A warranty PDF is not thinking about anything, and demanding a link produces a fake link, not a connected vault.

### Writing a permanent note

**The graduation test.** A thought becomes a permanent note when it **changes a decision you would otherwise make**. Everything else is context for the daily note. "These two things are similar" does not graduate. "A plant's water needs decide the planting layout" does, because it rules options out.

**Title it as a claim.** The single highest-value habit in the system.

| Don't | Do |
|---|---|
| `Flooring` | `Slab moisture gates flooring choice` |
| `Contractors` | `Late-discovered dependencies cost more than slow tasks` |
| `Meal prep` | `Cooked grains degrade in texture after day 4` |

Claim-titles force atomicity: if you cannot state the note as a claim, it holds more than one idea. They also make the `[[` picker useful and let you read a note's link list as an argument rather than a directory. **If the title needs an "and", split the note.** The rule is a filter, so it stays on permanent notes only — forcing `Kitchen paint colors` into `The kitchen trim is Simply White in satin` costs you the plain words you would have searched for.

**Write the links as sentences.** Under *Links*, give the reason for the connection. `[[Slab moisture gates flooring choice]]` tells you nothing in two years. "Same constraint as [[Slab moisture gates flooring choice]]: the substrate decides before preference does" is the note doing its job.

**Your own words, always.** Paste it or paraphrase it closely and you have moved text without thinking. The rewrite is the work, and a note you cannot write without looking at the source is not ready. This governs the two kinds you write, permanent and literature notes.

### Writing a reference note

**Title it with the words you will type to get it back.** That is the whole convention, and it is what keeps a full drawer from costing the claims anything: `flooring moisture` gets the argument, `kitchen paint` gets the codes, and the two sets never contend for one query.

**No template**, because references have many forms.

**Keep the link, not the document.** Cite the URL on the note that uses it. Copy the document only when it must survive: a manual, a warranty, a page that will rot, anything with no stable address. The `src - ` prefix earns its ugliness twice — it marks verbatim third-party text, the one kind of reference you could mistake for your own summary, and typing `src` lists every source you kept. PDFs and scans go in `_attachments`, embedded from the `src - ` note with one line on what it is and why you kept it (§12). A kept copy needs a title you would search for and an honest answer to why a link would not have done.

**Standing facts versus reference notes.** A fact about something you maintain goes in the Area note under *Standing facts* if it fits on one line: filter size, the contractor's number, the year the roof went on. When it outgrows a line it becomes a reference note the Area note links to. Four surfaces with a brand, a colour, and a sheen each is `Kitchen paint colors`, not four lines in `Home.md`. A dashboard with a filing cabinet inside it stops being readable at a glance, which was the only thing it was for.

---

## 8. Writing a MOC

A Map of Content is a note about how a cluster of other notes fits together. It is the only second-order structure in the vault, because Resources is flat (rule 7).

### What triggers one

Ten or so notes on one theme, noticed at the weekly review. You do not decide to write a MOC; you notice the material is there and that the `[[` picker has stopped showing you what you want. Never write one from a plan: a MOC that exists before its notes is an empty outline that pulls you into filing notes to satisfy it.

It is not an index, a folder, or a tag — those say a note belongs to a set, and a MOC says why the set holds together. It is not a project hub, which runs one project and dies to Archive, and not an Area note, which is a responsibility.

The test: **delete the prose and keep the links. Did you lose anything?** If not, you wrote an index.

### How to write one: 20 minutes, one sitting

1. Open the cluster and read the titles. They are claims (§7), so they alone are enough to work from.
2. **Group them into three to five groups.** This is the work, and the only step where thinking happens.
3. Give each group a heading and one sentence saying what its notes have in common. If that sentence is hard to write, the group is wrong.
4. Under each heading, list the notes as sentences with reasons.
5. End with **Open threads**: what this cluster raised and has not answered. That is what makes a MOC worth reopening.
6. Link the MOC from the relevant Area note, then stop.

If everything lands in one group, you have a permanent note rather than a MOC. Write it as a claim and wait. Reference on the subject hangs off the group it belongs to, under the same sentence-with-a-reason rule.

**This does not get a template file.** A MOC's shape is the grouping, and the grouping is the work. Written into a form it becomes an index, which is the failure this section exists to prevent.

### Worked example: `Home Renovation MOC`

> **The substrate decides before preference does.** `Slab moisture gates flooring choice` came first and set the pattern: what is underneath rules options out before taste gets a turn. `Small rooms invert the material budget` marks its limit, since a small floor makes price irrelevant and does nothing about moisture. `Trades who ask about the substrate before quoting are the ones who finish on budget` is the same fact seen from the hiring side. Reference for this group: `How radiant floor heating works` is why the question came up at all, and `Fine Homebuilding — subfloor prep, Mar 2024` is where the thresholds came from.
>
> **Work that moves upstream is expensive.** `Wall-hung fixtures move work upstream of drywall` and `Late-discovered dependencies cost more than slow tasks` are one claim at two scales. The powder room taught the specific case, the kitchen the general one.
>
> **Fixtures set the room, not the reverse.** `Panel-ready appliances constrain cabinet depth`: a 1.5in spec decided a walkway.
>
> **Open threads.** Does the upstream rule hold for anything that is not structural? Nothing here yet about scheduling trades against each other. The substrate group is close to ten notes, and splits if it gets there.

Six notes, three groups, and one thing learned that none of the six says on its own. That last part is the whole justification for the format.

### Maintenance

- **Growing.** Add notes at the weekly review, into the group where they belong. A note that fits no group means the MOC needs a fourth group or the note belongs elsewhere.
- **Splitting.** When one group reaches about ten notes, promote it to its own MOC. Leave one line and a link behind.
- **Quarterly check** (§6). A MOC that drifted back into a bare list gets its sentences rewritten or gets deleted. Deleting costs nothing, since the notes it points at are untouched.

---

## 9. Getting things back out

1. **Quick switcher first** (`Cmd/Ctrl+O`). Type the claim if the note is your own thinking, the topic or the source if it is reference. This works because of the naming convention and for no other reason (§7).
2. **Full-text search second**, when you remember a phrase but not the claim.
3. **Backlinks third.** Open the nearest hub or MOC and read outward. That is how you find the note you forgot you wrote.
4. **Never the file tree.** If you are browsing folders, the note was titled badly. Fix the title while you are there.

Every failed search is a diagnostic. When you cannot find a note you know exists, rename it to the words you searched for.

---

## 10. Project lifecycle

### Opening

1. Create the SP project.
2. Create the hub note in `Projects/` from the template, plain project name as the title.
3. Fill `sp-project:` and, if a fourth-slot tool exists, `external:` and the exit condition (§2).
4. Put the hub note's title in the SP project notes. This is the SP → Obsidian bridge: a name, not a link, retyped into the quick switcher (§9).

The hub is a hub. If you catch yourself writing a checklist in it, that belongs in SP.

### Running

The hub collects open questions, decisions with one line of reasoning each, and links to permanent notes. Touch it at the weekly review, not nightly.

### Closing

One sitting, or the project stays half-closed for months.

1. Set `status: complete` in the hub frontmatter and add the end date.
2. Move the hub note to `30 Archive`. The daily-note lines that link to it follow the move; that is what the link-update setting in Appendix A is for.
3. **Permanent notes stay in Resources.** The project ended. The ideas did not. This is the entire point of the split.
4. Complete or delete the SP project.
5. If a fourth-slot tool ran, export what you want, archive the tool, and write the lessons-learned note in Resources.
6. Check the hub's decisions: does each one link to the reasoning that survives it?

### Worked example: the powder room

Three fixtures, a two-week schedule, one contractor. SP project `Powder Room`, hub note `Projects/Powder Room.md`, frontmatter `sp-project: Powder Room`, `started: 2026-09-14`. The SP project notes hold one string: `Powder Room`.

`external:` stays blank on purpose: one vendor, about nine decisions. If you find yourself wondering whether a project needs a fourth-slot tool, it does not.

Two weeks of traffic sort themselves by the routing table. Tasks carry the model numbers and rough openings. "Tile setter says the mosaic needs a flatter substrate than what's down there" is context for the daily note: it moved the schedule, not your beliefs. *"Wall-hung toilet, buys back 9in of floor in a room that has 38in of it"* is a hub decision. Two claims graduate to Resources: `Small rooms invert the material budget`, because a ten-dollar-per-square-foot upgrade costs 180 dollars across an 18-square-foot floor, and `Wall-hung fixtures move work upstream of drywall`, because the carrier is framed in before the walls close and a late change is a demolition.

**The contractor** shows the boundaries at their finest. One person generates six kinds of text in two weeks, and each kind has one address.

| When | What | Where |
|---|---|---|
| Before day 1 | Why this bid won: *"Ruiz. The only one who asked about the stack before quoting."* | Hub, *Decisions & reasoning* |
| Day 1, once | Phone number, license number, the agreed draw schedule | SP project notes (§11), needed repeatedly while the job runs |
| Ongoing | "Call Ruiz about sconce height", "Release the second draw" | SP tasks, with dates |
| Ongoing | "Ruiz thinks the vent can share the existing chase" | Daily note. Context, not a principle |
| Once, if it generalizes | `Trades who ask about the substrate before quoting are the ones who finish on budget` | Resources, into the MOC's substrate group |
| Close-out | The verdict: name, number, whether you would hire them again | `Home.md`, under *Standing facts* |

The last row gets missed. A contractor outlives the project that introduced them, so their record cannot sit in a hub note bound for Archive. The number moves rather than duplicating: it lives in SP while the job runs, because that is where you are already looking at 7am, then lands in `Home.md` at close-out while the SP copy dies with the project. Put text where retrieval is cheap at the time you will want it (§11).

**Closing,** the day the contractor leaves: `status: complete` and the end date; `Powder Room.md` to `30 Archive`; both claims stay in `20 Resources`; SP project marked complete; the contractor's line moves to `Home.md` with the verdict attached; check that the wall-hung decision links to the note explaining it.

Both claims link into notes written during the kitchen, a project already archived. That is the split earning its keep: the kitchen is over, what it taught you is not.

---

## 11. Boundaries

### Logistics versus reasoning

The genuinely ambiguous case whenever a project has its own tool. Decide it once.

- **The decision plus one line of why** → the project tool, on the record. *"Engineered hardwood. Solid was a warranty risk on this slab."*
- **The full reasoning** → Obsidian permanent note, linked from that record. `Slab moisture gates flooring choice`, with the readings, what the installer said, and what you would do differently.

Without this rule you open the tool in a year and find a choice with no rationale, or find the tool retired and the reasoning gone with it. With no project tool the boundary is identical: the hub carries the decision line and links out.

### Super Productivity versus Obsidian

SP has real note-taking features, so this comes up constantly. **The test is survival: does this text still matter after the task is checked off?** No → SP. Yes → Obsidian.

| Place in SP | What it is for | Lifespan |
|---|---|---|
| **Task description** | Scratch space for doing the task: the phone number, three measurements, steps in order | Dies with the task |
| **Project notes** | Operational reference you need repeatedly while the project runs: account numbers, delivery window, gate code, **the hub note's title** | Dies with the project |
| **Project bookmarks** | Links and files with real addresses: the supplier's site, a spec sheet, a delivery tracker | Dies with the project |

**What goes in a task description:** whatever you would otherwise have to go and find while standing there at 7am, and nothing else. The measurement you would re-measure, the number you would re-look-up, the steps in order. A task you can lose your place in gets a checklist. No template: the shape changes with every task and the text dies tomorrow, so a form around it is paid for every time and recovered never.

"Order the wall-hung carrier" holds the rough opening, the model number, and *"carrier bolts to framing before drywall"*. It does not hold why wall-hung won: that is a decision line in the hub and a claim in Resources. Two things a task description never holds:

- **Anything after the word "because."** That sentence is reasoning, it outlives the task, and it fails the survival test.
- **A link into the vault.** What crosses back into SP is a name, never an address (rule 2). If the task needs the note, the hub's title is already in the project notes and you retype it into the switcher (§9).

**The bridge runs on names, not links.** SP project notes hold the hub's title, the hub's frontmatter holds `sp-project`, and the two strings match. A shared name survives what a URL does not: a vault rename, a move to a phone, an export and re-import, or replacing SP itself.

**Why the boundary is shaped this way.** Retrieval in SP degrades sharply once work is finished: a completed task drops out of the list you actually read, and getting its description back means digging the task up and restoring it. Obsidian is the opposite, searchable forever at zero effort. So **put things where retrieval is cheap at the time you will want them.** Operational text is needed now and never again, so friction later costs nothing. Reasoning is needed later by definition, so it goes where later is free.

---

## 12. Sketches and attachments

Photograph it, drop it into `_attachments` as `sketch-YYYY-MM-DD-topic.jpg`, and embed it: `![[sketch-2026-08-12-kitchen-island.jpg]]`. Then **write one sentence underneath saying what the sketch decided** — "moved the island 8in toward the window so the dishwasher door clears."

Images are not searchable, so that caption is the only thing that will ever surface the sketch again. Uncaptioned images are deletion candidates at the quarterly check.

---

## 13. Health check

Run this at the weekly review. Numbers, not impressions.

| Signal | Healthy | Fix if not |
|---|---|---|
| `00 Inbox` after review | 0 items | You are using it as a lazy destination. Route harder at capture |
| Permanent notes this week | 3 to 15 | Above: transcribing. Below and falling for weeks: the nightly pass has stopped. Reference does not count |
| Orphan permanent notes this week | 0 | Connect or cut, now. Unlinked reference is not an orphan (§7) |
| Areas | Under 10 | Something in there is a Resource or a finished responsibility |
| Active hubs | One per SP project that is not an Area | Close the drift in either direction (§2) |
| SP projects | Your Areas, plus what is running | A project nobody has touched in a month is finished or was never a project |
| Nightly checkbox ticked | 5+ nights | Three missed nights in a row is the failure pattern, not a bad week |
| Days since last system change | 30+ | §15. Does not apply before day 30 |

### Troubleshooting

| Symptom | Actual cause | Fix |
|---|---|---|
| Nightly pass keeps getting skipped | The pass is too long: you are transferring unstarred items | Star less during the day, transfer only stars |
| Notes exist but you never find them | A permanent note with a topic title, or reference titled as something other than what you would type | Rename to what you searched for as you rediscover them (§9) |
| Resources fills with material you never reopen | Keeping copies the link would have covered | Apply the must-survive test (§7). Delete the rest; the source is still where it was |
| Vault feels like a pile | No MOCs, or MOCs with no commentary | Weekly step 5, then §8 |
| Everything lands in the daily note | Graduation test not being applied | Ask what decision the note would change (§7) |
| Capture scattered across apps | More than one digital fallback | Delete the others. The daily note is the only one |
| Fourth-slot tool feels like the project | Structure editing | Freeze structure for two weeks, batch updates weekly |
| Reasoning found in an SP task description | Survival test skipped | Move it to Resources, link it from the hub |
| Reluctance to open the vault | Small accumulated debt: an unroutable inbox, an unclosed project | Do the monthly sweep first |

---

## 14. Durability

The vault is plain markdown, which is what makes it a long-term store. That guarantee holds only if the files exist somewhere else too.

- **The vault folder gets versioned or synced.** Git gives you history and a diff. A sync service gives you less work. Pick one; never rely on it being both.
- **`_attachments` is the bulk of the size.** If a size limit forces a choice, the markdown is what must survive.
- **SP data is not plain text.** Find the export in SP's settings once, then repeat it quarterly to the same location (§6).
- **A fourth-slot tool holds your data hostage by default.** Confirm it can export before you commit to it, not when you are closing the project.
- **Test the restore quarterly.** A backup you have never restored from is a hypothesis.

---

## 15. Changing Iara

A system like this fails when maintaining it becomes the project, so changes to Iara are themselves governed.

### Setup is not change

None of this applies until the first monthly sweep (Appendix B). Until then the handbook is still being written and sits at 1.0. A rule you cannot execute, a destination nothing defines, a section that contradicts a rule: fix those on the spot. There is no month of use to argue from, and versioning a system while you are still building it records noise and calls it history. If a fix taught you something worth keeping, write the permanent note.

### Once it is running

- **One change per month, at the monthly window**, not the day the idea arrives.
- **Write the change down** in a permanent note tagged `#iara`: what changed, what problem it solves, what you expect to be different in a month. That tag is the only one the method requires.
- **The problem must have appeared in the health check or troubleshooting table.** A change motivated by an article you read is not a change, it is tinkering.
- **Revisit at the next monthly window**, which starts by collecting the tagged notes (§6). If nothing improved, revert. Reverting almost never happens, which is why it must be written into the rule.
- **Plugins count as changes.** So do new templates, new folders, and new frontmatter fields.
- **Every change bumps this handbook.** Minor version for a rule change, major for a change to the components themselves. The note holds the reasoning, the version tells you which handbook you were following at the time.

The durable core is notebook → SP + Obsidian. Everything else is scaffolding for one project at a time, and scaffolding is supposed to come down.

---

## Appendix A: Setup

Do this once. Days 1 and 2, then stop.

### Vault

Create a new vault, named something boring and permanent, since you will type it for years.

```
00 Inbox/
10 Areas/
20 Resources/
30 Archive/
Daily/
Projects/
Templates/
_attachments/
```

Create them empty and do not add a ninth.

### Settings to change immediately

- Files & Links → **Default location for new attachments**: `_attachments`
- Files & Links → **New link format**: shortest path
- Files & Links → **Automatically update internal links**: on
- Editor → **Readable line length**: on
- Appearance → a font size you can read at 11pm, because that is when you will use it

### Core plugins on

| Plugin | Why |
|---|---|
| **Daily notes** | Capture surface. Folder `Daily/`, format `YYYY-MM-DD`, assign the daily template |
| **Templates** | The four below. Folder `Templates/` |
| **Backlinks** | The engine of the whole method |
| **Outgoing links** | Shows what a note points to |
| **Tag pane** | Light use only |
| **Command palette** | `Cmd/Ctrl+P`, how you will do most things |
| **Quick switcher** | `Cmd/Ctrl+O`, how you will navigate. Not the file tree |

### Core plugins off

- **Graph view.** Pretty, not a working tool. Nobody navigates by it, and turning it off removes a procrastination surface.
- **Canvas, Audio recorder, Slides.** Until a specific need appears.

### Community plugins

**Frozen for three months.** You cannot tell what you need until you have a few hundred notes, and plugin-tinkering is the most common way vaults die. At month three, verify names and maintenance status in the in-app browser before installing anything: *Calendar* or *Periodic Notes* if daily notes feel manual, *Templater* if templates need dates filled automatically, *Dataview* if you cannot stand maintaining MOCs by hand (highest time-sink risk of the three), and quick-capture options if mobile friction is real. After month three, plugins are governed by §15 like any other change.

### Templates

`Templates/Daily.md`

```markdown
## Captured

## Log

## Routed
- [ ] Notebook pass done
```

Keep it this small. A daily note with twelve headings becomes a form you fill out instead of a place you think.

`Templates/Permanent Note.md`

```markdown
---
created: 
tags: 
---

## Claim

## Why it matters

## Links
```

**Claim** is one paragraph in your own words. **Links** holds full sentences connecting this note to existing ones, with the reason. Permanent notes only: reference gets no template and no frontmatter (§7).

`Templates/Project Hub.md`

```markdown
---
status: active
sp-project: 
external: 
started: 
---

## What this is

## Open questions

## Decisions & reasoning

## Related notes
```

`sp-project:` holds the Super Productivity project name. `external:` holds a URL if the project has a dedicated tool, otherwise blank. This frontmatter is the entire integration: not automation, one place to click through from.

`Templates/Area Dashboard.md`

```markdown
---
status: active
---

## Current state

## Standing facts

## Open threads

## Related notes
```

**Current state** is a short paragraph you rewrite at the monthly audit, not a log. **Standing facts** holds numbers, specifications, and people, one line each, including the contractor verdicts that outlive the projects that found them (§10). **Open threads** holds questions only, because the moment you know what to do about one it is actionable and SP takes it. **Related notes** links the active hubs and the MOCs.

An Area note is the one place in the vault where old text gets overwritten, and it never grows a change log. The roof was resealed, so the line about the old sealant goes. Nothing is lost: the event is already dated in that day's note under *Log* — `Painted the house yellow [[House Painting]]`. The daily notes hold the history, the Area note holds the present, and the present is the only reason to open it. Event and state are two items, not one, so rule 1 holds.

`status: complete` and a move to Archive retires an Area, the same way a project closes.

### Naming conventions

§7's table names every kind of note in Resources. The rest: project hubs and Area notes take the plain name (`Kitchen Renovation`, `Home`), MOCs end in `MOC`, sketches are `sketch-YYYY-MM-DD-topic.jpg`, and dates are always `YYYY-MM-DD`.

---

## Appendix B: The first two weeks

- **Days 1–2:** folders, templates, settings, and one SP project per Area (§2). Then stop. Install nothing, and do not add an SP project for a project you have not started.
- **Days 3–14:** notebook all day, nightly pass every night, permanent notes only when a claim is obvious.
- **Deliberately under-graduate.** The predictable failure is fifteen permanent notes a day for two weeks, then none forever.
- **Do not build MOCs.** They come from clusters that already exist (§8).
- **First weekly review at day 7**, even if it feels thin.
- **First monthly sweep at day 30**, which is also the first time you are allowed to want anything changed (§15).

---

## Appendix C: Quick reference

**Routing:** actionable → SP. Logistics → project tool or hub. Reusable idea → Resources, claim-titled and linked. Something to look up later → Resources, plain title, unlinked is fine. Context → daily note. Nothing → cross it out.

**SP shape:** one project per Area, one per active project, names identical to the notes. No inbox, no tags until a list needs one.

**Nightly (5–10 min):** starred pages → route → write and link → cross out → tick the box.

**Weekly (30 min):** re-read the week's notes → link orphan claims → empty Inbox → batch tool updates → MOC if a cluster exists → reconcile SP → health numbers.

**Monthly (20 min):** archive sweep → Areas audit → orphan sweep → the one allowed system change.

**Quarterly (45 min):** restore test → SP export → MOC health → attachment captions.

**Tests.** Survival: does it outlive the task? Graduation: does it change a decision? Ownership: is the thinking yours, so it is claim-titled and linked? Cluster: ten notes on a theme, then the MOC. Index: delete a MOC's prose, and if nothing is lost it was one. Five seconds: stop deliberating, take the cheaper option.

**After a gap:** 48 hours of starred pages. Nothing older. Ever.

---

## Appendix D: Choosing a tool

An example that crosses sections instead of sitting inside one. The case is a household budget system, and the shape is general: you need a tool for some part of your life, you do not know which one, and the choosing produces text that has to be routed like everything else.

**The instinct is close and drops one piece.** Research it in Resources, put the setup in SP, then record the answer in the Area note. Three correct destinations and no record of the decision. §3 splits a decision in two: the choice with one line of why goes on the record, the reasoning goes to a note linked from it. With no project and no project tool there is no record, because an Area note has *Standing facts* and not *Decisions & reasoning*.

**So it is a project, and the research is the tell.** Anything you can settle in one task does not need a survey first. Choosing a system, importing history, setting categories, and running a trial month is a project the size of the powder room, and the hub costs one file. Open it before the research rather than after (§10): SP project `Budget System`, hub `Projects/Budget System.md`, `external:` blank, and *Open questions* holding "which system" while that is still an open question. The hub catches the decision, so it has to exist before the decision does.

Then the traffic sorts itself.

| What | Where |
|---|---|
| What each candidate does, what it costs, whether it exports | `Household budget system options`, reference, titled for lookup and unlinked (§7) |
| The choice and one line of why | Hub, *Decisions & reasoning*, citing the options note |
| "Import the 2025 statements", "Set the category list" | SP tasks in `Budget System` |
| The login, the import format that finally worked | SP project notes. Dies with the setup |
| Whatever a month of use teaches, if it changes a decision | Resources, claim-titled and linked (§7) |
| What you settled on and where it exports to | `Finances.md`, *Standing facts*, at close-out |

**Keep the options note a list.** It carries a lookup title, so writing "and this is why we picked it" into it makes reference carry your thinking, which is the one hybrid §7 exists to prevent. The commentary leaves for a note of its own, the same as any collection. Date it: a comparison of products goes stale without ever becoming wrong, which is not a failure the yearly read catches (§6).

**Make the export a column, not a discovery** (§14). A budget tool accumulates years of data you cannot re-enter, so whether you can get it out is a selection criterion. Finding out at the point you want to leave is finding out too late.

**It is not a fourth slot.** A fourth slot is scaffolding for one project and comes down after (§2). This is permanent infrastructure for a domain, like a bank account, so the exit rule does not apply and the ordinary boundaries do: transactions and categories, nothing actionable, no reasoning. Every budget tool ships goals and reminders, and every one of those is SP's job.

**Do not pre-write the claim.** You have not used the thing yet. If one comes it arrives after a month, and it will not be about the tool.

**Closing,** the day the trial month ends: `status: complete` and the end date; the hub to `30 Archive`; the SP project completed; one line into `Finances.md` under *Standing facts* naming what you use and where it exports to. The options note stays in Resources, and it is the part you will actually reopen — in two years, when the tool has started to annoy you and you are about to redo the survey you already did.

This assumes `10 Areas/Finances.md` and an SP project named `Finances` exist already (§2). Without the Area project, "review the category list" is actionable and belongs to no project, so it has nowhere to land.
