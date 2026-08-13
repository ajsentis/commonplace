# The Iara Handbook

**Version 1.0, 2026-08-12**

Iara is a personal knowledge system with three components. A pocket notebook captures, Super Productivity holds anything actionable, and an Obsidian vault holds reasoning and reference. One idea governs it: every captured item gets exactly one destination, and the destination follows from how long the item has to survive. This handbook is the operating manual. It holds the rules, the daily and weekly procedures, and the maintenance cycles that keep the system from rotting. Setup is in Appendix A, and you need it once.

If you read nothing else, read §1 through §3: the laws, the containers they govern, and the routing that fills them. The rest is procedure you can look up.

---

## 1. The laws

Everything in Iara derives from these. When a rule further down seems to conflict with one of these, the law wins.

1. **One destination per captured item.** Never two.
2. **Links point outward from Obsidian.** Obsidian notes reference SP project names and external URLs. What travels the other way is a name, never content: SP carries the hub note's title so you can find it, and nothing else crosses.
3. **Reasoning lives in Obsidian.** No other tool gets an exception, ever, for any reason.
4. **If the text dies with the task, it is not a permanent note.**
5. **A permanent note gets at least one link to an existing note before you close it.** You have not finished writing an unlinked claim. Reference is not held to this (§7).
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

**Organizing method:** PARA, with a hollowed-out Projects folder. Projects live in SP. Obsidian keeps only a hub note per project. Permanent notes and everything kept for reference live in Resources (§7).

### Inside the vault

Eight folders, and that is the whole structure. Which one an item lands in follows from two questions: how long does it have to survive, and do you maintain it or merely know it.

| Folder | What it holds | What it is for |
|---|---|---|
| **`00 Inbox`** | Only what you genuinely cannot route yet | A one-week lease, not a destination |
| **`10 Areas`** | Ongoing responsibilities, one dashboard note each | The present state of what you maintain |
| **`20 Resources`** | Claims, MOCs, and everything kept for reference (§7) | Everything you know or keep. The bulk of the vault |
| **`30 Archive`** | Finished projects, retired Areas, anything inert | Out of sight. Nothing is deleted |
| **`Daily`** | One note per day | Capture fallback, working log, and the only chronology |
| **`Projects`** | One hub note per *active* project | The Obsidian end of a project that lives in SP (§10) |
| **`Templates`** | The four templates (Appendix A) | Note types whose shape you know in advance |
| **`_attachments`** | Sketch photos, PDFs, images | The underscore sorts it out of the way |

The numbers hold the PARA four in order in the file tree, and the order runs from most urgent to most inert. Nothing nests inside any of them. Resources stays flat by law, and the rest hold one note per thing, so there is nothing to nest.

**`00 Inbox` is near-empty by design.** It is where you admit you cannot route something yet, and it costs a week.

> *Example:* `Something about warranty transfer on appliances?` You know it matters. You do not yet know whether it is a task, a decision, or a principle. It sits here for a week, then gets routed or deleted (§5).

**`10 Areas` holds responsibilities, not topics.** Each is one note acting as a dashboard, from the Area Dashboard template: current state, standing facts, open threads, links to the relevant projects and MOCs. **Keep it under ten.**

> *Example:* `Home.md` holds the house's standing facts and open threads. Age of the roof, when the HVAC was last serviced, whether that unit is worth another service call or a replacement, links to `Kitchen Renovation` and the `Home Renovation MOC`. You will never finish "Home." That is what makes it an Area.
>
> The someday fixes are not here. "Reseal the deck" is actionable, so it goes to SP like anything else (law 1). The Area note keeps the question you have not settled yet, which is the part SP has no place for.
>
> Others: `Finances`, `Health`, `Work`. That is often the whole list.

**`20 Resources` is where most of the vault ends up.** It takes anything useful that is neither a responsibility nor a project, which is a wide net: your own claims and everything you keep for reference, side by side and flat. It is also the only folder with rules about what the notes inside it look like, and §7 is those rules.

> *Example:* `Panel-ready appliances constrain cabinet depth.md` is a claim in your own words, linked to `Kitchen Renovation` and to `Slab moisture gates flooring choice`. You wrote it while picking a dishwasher. You will use it again on a different room, a different house, or when a friend asks.
>
> Next to it sits `Kitchen paint colors.md`, which is four lines of brand, colour, and sheen. No claim, no links, and nothing wrong with it. You will open it in six years holding a chipped cabinet door.

**`Daily` is the vault's only chronology.** Anything that happened gets one dated line under *Log*, linked to the hub or Area it belongs to. That is what lets every other note in the vault stay in the present tense, and what makes overwriting an Area note safe.

> *Example:* `2026-08-12.md` holds "plumber says the stack is cast iron," "call Dana back," and a half-formed thought about sequencing. By tomorrow one is a task in SP, one is context that stays here, and one may have graduated into Resources.

**Areas versus Resources is the fuzziest boundary in PARA, and it does not repay deliberation.** Areas are responsibilities you maintain. Resources are things you know about or keep. `Home` is an Area. `Panel-ready appliances constrain cabinet depth` is a Resource, and so is `Kitchen paint colors`. Hesitate more than five seconds and it goes in Resources.

### Inside Super Productivity

SP mirrors the live half of PARA and nothing else. Two kinds of project, and the kind decides the lifespan.

| SP project | Mirrors | Ends |
|---|---|---|
| One per **Area** | `10 Areas/Home.md` | Never. The responsibility is permanent |
| One per **active project** | `Projects/Powder Room.md` | At close-out. Completed, then archived (§10) |

The list is therefore your Areas, which barely change, plus however many projects are actually running. Under ten of the first and a handful of the second is a list you can read at 7am, which is the only property that matters.

**Area projects are what make law 1 work.** "Reseal the deck" is actionable, so it goes to SP and not into `Home.md`. It also belongs to no project and never will. Without a `Home` project in SP it has nowhere to land, and things with nowhere to land come back as a second inbox somewhere.

**Names match exactly.** The SP project name is the Obsidian note title, character for character: `Home` and `Home.md`, `Powder Room` and `Projects/Powder Room.md`. That matching string is the entire integration (§11), so it is worth typing carefully once and never renaming casually. An Area project carries its Area note's title in the SP project notes for the same reason a project hub does (§10), and carries nothing else. An Area has no logistics that expire.

**Tasks land in a project when they are routed, never before.** The nightly pass already decided where each item goes (§3), so nothing arrives in SP undecided. If your version ships an Inbox, it stays empty. Anything sitting in it at the weekly review was routed lazily, and it is the same failure as a full `00 Inbox`. The notebook captures and the daily note is the only digital fallback (§4). An SP inbox would be a second one.

**Subtasks: one level, and only to break up a task you will finish in one sitting.** If a task needs a plan it is a project. If a project needs a plan, the plan is not in SP either, it is the hub's open questions (§10).

**Dates only when the date is real.** A deadline, an appointment, a thing that must happen before another thing. Everything else stays in its project until you pull it into today. Scheduling work you merely intend to do turns the calendar into a backlog you have to re-schedule every morning, and law 6 is the rule about backlogs.

**Tags: start with none.** The test §15 applies to the vault applies here too: a tag earns its place when a list you actually open needs a set that projects and dates cannot produce. Projects already answer "what is this for" and dates answer "when". A context tag like `@errand` earns its place the first time you are standing in a hardware store wanting that list, and not one day before.

**Leave the rest switched off** until a review step needs what it produces. Time tracking, pomodoro, metrics, break reminders, issue-provider integrations. The worklog is the one feature the method leans on, and it fills itself (§11). Otherwise the rule is the one governing plugins: if a number does not appear in the health check, you do not need the feature that generates it (§13, §15).

What SP never holds is a separate question, and §11 answers it.

### The fourth slot

Some projects have enough moving logistical parts (a renovation, a move, a wedding, a big trip) that they justify a dedicated tool for a while. Treat that tool as **temporary infrastructure, not part of the system.** Stand it up for one project, tear it down after.

Rules for whatever occupies the slot:

- It holds logistics only. Reasoning stays in Obsidian.
- Structure edits max once every two weeks. More than that and you are playing with the tool instead of doing the project.
- Updates get batched into the weekly review, never done nightly.
- **Decide the exit at setup time.** When the project ends, archive the tool and write one Obsidian note of lessons learned. That note is the durable artifact. Everything else can disappear.

If the slot is empty, the system is notebook → SP + Obsidian, and it loses nothing essential.

---

## 3. Routing

The core operation. Every captured item gets exactly one destination.

| The item is… | It goes to… |
|---|---|
| Actionable | **Super Productivity** |
| Logistics for the big project (date, dollar, vendor, decision) | **project tool**, if one is running; otherwise the project hub |
| A reusable idea or principle | **Obsidian permanent note** in Resources, linked on creation |
| Something you will look up rather than think about | **Obsidian reference note** in Resources, unlinked is fine. One line about something you maintain goes in the Area note instead (§7) |
| A document someone else wrote | **The link**, cited from the note that uses it. A copy only if it must survive (§7) |
| Context worth keeping but not thinking | **Obsidian daily note** |
| Something that happened | **Obsidian daily note**, one line under *Log*, linked to what it belongs to |
| Nothing | Cross it out |

### When two destinations seem to apply

They rarely do. Usually you are treating two items as one.

- **Actionable *and* a principle.** These are two different items that came from one line of handwriting. The action goes to SP tonight. The claim becomes a permanent note tonight. Neither one is a copy of the other.
- **A decision.** The decision plus one line of why goes on the record (project tool, or the hub's *Decisions & reasoning*). The full reasoning goes to a permanent note, linked from that record. See §11.
- **Genuinely undecidable.** `00 Inbox`, and it has a one-week lease. The weekly review either routes it or deletes it.

**The five-second rule.** If routing takes longer than five seconds, you are deliberating instead of routing. Default to the cheaper option: Resources over Areas, daily note over permanent note, cross it out over Inbox.

---

## 4. The day

### Capture, all day

The notebook is the primary surface. **Star a page as you write it** if it will need routing, and date every page. The nightly pass then skims for stars instead of re-reading everything.

The notebook is itself an archive. That is what makes law 6 affordable: unstarred pages are not lost, they are just not worth moving.

When the notebook is not on you, the **Obsidian daily note** is the only digital fallback. Not the phone's notes app, not an email to yourself, not an SP inbox task. One fallback.

### The nightly pass: 5 to 10 minutes

1. Open the notebook to today's starred pages.
2. Route each item to exactly one destination (§3).
3. Write any permanent notes in your own words, each linked to at least one existing note before you close it.
4. Cross out what did not graduate.
5. Tick the checkbox in the daily note.

**Two out of eleven items transferred is a good night.** One to three permanent notes a day is realistic. Zero is common and fine.

### After a gap

Handle only starred pages from the last 48 hours. Everything older stays on paper, permanently. Do not schedule a catch-up session, do not keep a list of the days you missed. The backlog is what kills the habit, so the backlog does not get to exist.

---

## 5. The weekly review: 30 minutes, same slot every week

The keystone. It matters more than the nightly pass, because this is where the system self-corrects.

1. **Re-read the week's permanent notes.** Sharpen the wording or delete the note. A note you cannot defend a week later was a transcription.
2. **Link the orphan claims.** A permanent note with no backlinks gets connected or gets cut. Reference is exempt and always was: it is stored, not thought about, and it earns its place by being there when you look (§7).
3. **Empty `00 Inbox`.** Route or delete. Nothing carries over twice.
4. **Batch the external project-tool updates here.** Big projects move at weekly cadence anyway, and nightly logistics entry is where friction shows up first.
5. **Look for a cluster of roughly ten notes on one theme.** If you find one, write the MOC (§8). If you do not, write nothing.
6. **Review the SP project list against reality.** Close what is done, and check that every SP project that is not an Area still has a live hub note (§2).
7. **Check the health numbers** (§13).

End state: Inbox empty, no orphan permanent notes from this week, SP list matches what you are actually doing.

---

## 6. Longer cycles

The weekly review keeps the contents honest. These keep the structure honest.

### Monthly: 20 minutes

- **Archive sweep.** Every finished project moves to `30 Archive` with the full close-out (§10). Half-archived projects are the most common source of vault confusion.
- **Areas audit.** Read each Area note. Is it still a responsibility you hold? Retired Areas go to Archive. Keep the count under ten. Rewrite *Current state* while you are in there, because it is the only text in the vault that is meant to go stale. Overwrite it. The history is in the daily notes.
- **Orphan sweep.** Search for permanent notes with no backlinks that survived past the week they were written. Connect or cut. Unlinked reference in the results is not a finding, and the titles tell you which is which (§7).
- **System change window.** Search `tag:#iara` to collect the change notes, and read the last one before anything else. It says what to check this month. This is also the only time you are allowed to change Iara itself (§15), and usually the answer is no change.

### Quarterly: 45 minutes

- **Restore test.** Recover one note and one attachment from backup, to a scratch location. An unverified backup is not a backup (§14).
- **SP data export.** Write the export to the same place every time.
- **MOC health** (§8). An MOC that lists forty notes without commentary is a folder in disguise. Split it, or write the sentence that says why each group hangs together.
- **Attachments check.** Look for images with no caption underneath (§12). Caption them or delete them.
- **Month three only:** the plugin freeze lifts. See Appendix A.

### Yearly: one sitting

Read the Archive index and the year's MOCs. The question is not "what did I do" but **"which claims turned out to be wrong?"** Correct or delete those notes. A permanent note you no longer believe is worse than no note.

---

## 7. What lives in Resources

Resources is PARA's reference drawer: everything worth keeping that is not a responsibility and not a project. Areas hold what you maintain, `Projects` holds what you are finishing, Resources holds the rest. It is most of the vault.

Permanent notes are one resident of several. They are the ones that carry your reasoning, and they are the only ones the claim rule governs.

### The residents

| Kind | Titled | Example |
|---|---|---|
| **Permanent note** | as a claim | `Slab moisture gates flooring choice` |
| **MOC** (§8) | by topic | `Home Renovation MOC` |
| **Explainer** | by topic | `How radiant floor heating works` |
| **Literature note** | by source | `Fine Homebuilding — subfloor prep, Mar 2024` |
| **Kept source** | `src - ` and the document's own title | `src - Bosch SHX78 install manual` |
| **Raw reference** | by what you will type to find it | `Kitchen paint colors` |
| **Collection** | by what it collects | `Books read 2026` |

Flat, no subfolders (law 7).

### The line that matters is not the title

It is **whose thinking the note carries.**

- **Yours.** Permanent notes, and the MOCs built over them. A permanent note is titled as a claim and gets at least one link before you close it (law 5). This is the material the vault exists for, and both rules on it are load-bearing.
- **Someone else's, or nobody's.** Everything else in the table. Stored rather than thought about, titled for lookup, and fine sitting unlinked until something needs it.

Your own words do not decide which side a note falls on. A literature note is entirely in your words and still holds someone else's thinking: the summary is shorter than the source, not yours. An explainer describes a mechanism you did not invent. Both are reference. What makes a note yours is the claim, which is also the thing you are on the hook for at the yearly review (§6).

That distinction is what the linking rule runs on. Reasoning that is not connected to your other reasoning is inert, so law 5 makes you connect it while you still remember why. Reference has no such job. A warranty PDF is not thinking about anything, and demanding a link to justify it produces a fake link, not a connected vault.

### Writing a permanent note

#### The graduation test

A thought becomes a permanent note when it **changes a decision you would otherwise make**. Everything else is context and belongs in the daily note.

"These two things are similar" is not a permanent note. "Slab moisture gates flooring choice" is, because it rules options out.

#### Title it as a claim

The single highest-value habit in the system.

| Don't | Do |
|---|---|
| `Flooring` | `Slab moisture gates flooring choice` |
| `Contractors` | `Late-discovered dependencies cost more than slow tasks` |
| `Meal prep` | `Batch-cooked grains degrade in texture after day 4` |

Claim-titles force atomicity. If you cannot state the note as a claim, it holds more than one idea. They also make the `[[` picker useful and let you read a note's link list as an argument rather than a directory.

**If the title needs an "and", split the note.**

#### Why the claim rule stays here and nowhere else

It is a filter. If you cannot state the idea as a claim, you usually do not have one yet. You have a topic, and topics quietly accumulate ideas until the note is too tangled to split. That pressure is worth applying to anything meant to carry thinking.

Applied to a paint code it is theater. Forcing `Kitchen paint colors` into `The kitchen trim is Simply White in satin` buys no rigour and costs you the plain words you would have searched for. A rule that works by forcing thought does nothing where there is no thought to force.

#### Write the links as sentences

Under *Links*, write the reason for the connection, not the bare link. `[[Slab moisture gates flooring choice]]` tells you nothing in two years. "Same constraint as [[Slab moisture gates flooring choice]]: the substrate decides before preference does" is the note doing its job.

#### Your own words, always

If you paste it or paraphrase it closely, you have moved text without thinking. The rewrite is the work. A note you cannot write without looking at the source is not ready.

This is a rule about permanent notes and literature notes, the two kinds you write. Raw reference gets copied on purpose. Rephrasing a model number is not thinking, it is a transcription error waiting to happen.

### Writing reference

**Title it with the words you will type to get it back.** That is the whole convention. It is also what keeps a full drawer from costing the claims anything: you type `flooring moisture` when you want the argument and `kitchen paint` when you want the codes, so the two sets never contend for the same query in the switcher.

**No template.** §8's test applies. A template is for a note whose shape you know before you write it, and reference is not one shape but five, from a three-line paint list to a page of notes on an article.

**Literature notes.** One source, summarized in your words, titled by source so you can see at a glance whose material it is. Write one when a source is worth revisiting and has not yet produced a claim of yours. When it does, that claim becomes its own note and cites this one.

**Explainers.** How something works. Topic-titled on purpose, because a description is not an argument. Keep the pair straight: `How radiant floor heating works` is the mechanism, `Radiant floors rule out thin flooring over slab` is what you concluded from it, and only the second one is claim-titled and linked on creation.

**Collections.** `Recipes to try`, `Books read 2026`. A list, kept as a list. A collection that starts growing commentary is turning into thinking, and the thinking leaves for a note of its own.

**Kept sources.** Default: keep the link, not the document. Cite the URL from the note that uses it. The source has done its job by being read.

Keep a copy only when the document itself has to survive. A manual, a warranty, a page that will rot, anything with no stable address. Title it with the `src - ` prefix:

```
src - The 9 Delights
src - Bosch SHX78 install manual
```

The prefix earns its ugliness twice. It marks verbatim third-party text, which is the one kind of reference you could later mistake for your own summary, and typing `src` lists every source you kept. If the source is a PDF or a scan, the file goes in `_attachments` and the `src - ` note embeds it with one line saying what it is and why you kept it (§12).

A kept copy does not need a permanent note citing it to earn its place. The must-survive test already decided that. What it needs is a title you would search for and an honest answer to why a link would not have done.

**Standing facts versus reference notes.** A fact about something you maintain goes in the Area note under *Standing facts*, as long as it fits on one line: filter size, the contractor's number, the year the roof went on (§10). When a fact outgrows a line it becomes a reference note and the Area note links to it. Four surfaces with a brand, a colour, and a sheen each is `Kitchen paint colors`, not four lines in `Home.md`. An Area note is a dashboard, and a dashboard with a filing cabinet inside it stops being readable at a glance, which was the only thing it was for.

---

## 8. Writing a MOC

A Map of Content is a note about how a cluster of other notes fits together. It is the only second-order structure in the vault, because Resources is flat (law 7).

### What triggers one

Ten or so notes on one theme, noticed at the weekly review. You do not decide to write a MOC. You notice that the material is already there and that the `[[` picker has stopped showing you what you want.

Never write one from a plan. A MOC that exists before its notes is an empty outline, and it will pull you into filing notes to satisfy it.

### What it is not

| It is not | Because |
|---|---|
| An index | A list of titles adds nothing that search does not already give you |
| A folder | Same hierarchy the flat Resources folder exists to avoid |
| A tag | A tag says a note belongs to a set. A MOC says why the set holds together |
| A project hub | A hub runs one project and dies to Archive. A MOC is about a subject and stays |
| An Area note | An Area is a responsibility you maintain. A MOC is a subject you know something about |

The test: **delete the prose and keep the links. Did you lose anything?** If not, you wrote an index.

### How to write one: 20 minutes, one sitting

1. Open the cluster and read the titles. A cluster is permanent notes, so the titles are claims (§7) and they alone are enough to work from.
2. **Group them into three to five groups.** This is the work. It is the only step where thinking happens.
3. Give each group a heading and one sentence saying what its notes have in common. If that sentence is hard to write, the group is wrong.
4. Under each heading, list the notes as sentences with reasons. Same rule as the Links section of a permanent note.
5. End with **Open threads**: what this cluster raised and has not answered. This is what makes a MOC worth reopening.
6. Link the MOC from the relevant Area note, then stop.

If everything lands in one group, you have a permanent note rather than a MOC. Write it as a claim and wait.

Reference on the subject can hang off the group it belongs to, under the same sentence-with-a-reason rule. This is where the unlinked drawer usually gets picked up, and it is a side effect of writing the MOC rather than a reason to write one. The groups still come from the claims.

### Shape

```markdown
# Home Renovation MOC

One paragraph: what this cluster covers, and what you now believe
that you did not believe before writing it.

## The substrate decides before preference does

## Work that moves upstream is expensive

## Open threads
```

**This does not get a template file.** A template is for a note whose shape you know before you write it. A MOC's shape is the grouping, and the grouping is the work. Written into a form it becomes an index, which is the failure the rest of this section exists to prevent.

### Worked example: `Home Renovation MOC`

> **The substrate decides before preference does.** `Slab moisture gates flooring choice` came first and set the pattern: what is underneath rules options out before taste gets a turn. `Small rooms invert the material budget` marks the limit of that pattern. A small floor makes price irrelevant. It does nothing about moisture.
>
> **Work that moves upstream is expensive.** `Wall-hung fixtures move work upstream of drywall` and `Late-discovered dependencies cost more than slow tasks` are one claim at two scales. The powder room taught the specific case, the kitchen taught the general one.
>
> **Fixtures set the room, not the reverse.** `Panel-ready appliances constrain cabinet depth` is the clearest case: a 1.5in spec decided a walkway.
>
> **Open threads.** Does the upstream rule hold for anything that is not structural? Nothing here yet about scheduling trades against each other.

Five notes, three groups, and one thing learned that none of the five notes says on its own. That last part is the whole justification for the format.

### Maintenance

- **Growing.** Add notes at the weekly review, into the group where they belong. A note that fits no group is a signal: either the MOC needs a fourth group, or the note belongs to a different cluster.
- **Splitting.** When one group reaches about ten notes of its own, promote it to its own MOC. Leave one line and a link behind.
- **Quarterly check** (§6). A MOC that has drifted back into a bare list gets its sentences rewritten, or gets deleted. Deleting one costs nothing, since the notes it points at are untouched.

---

## 9. Getting things back out

Retrieval habits decay quietly, so make them explicit.

1. **Quick switcher first** (`Cmd/Ctrl+O`). Type the claim if the note is your own thinking, the topic or the source if it is reference. This works because of the naming convention and for no other reason: each kind is titled with the words you would use to ask for it (§7).
2. **Full-text search second**, when you remember a phrase but not the claim.
3. **Backlinks third.** Open the nearest hub or MOC and read outward. This is how you find the note you forgot you wrote.
4. **Never the file tree.** If you are browsing folders, the note was titled badly. Fix the title while you are there.

Every failed search is a diagnostic. When you cannot find a note you know exists, rename it to the words you searched for.

---

## 10. Project lifecycle

### Opening

1. Create the SP project.
2. Create the hub note in `Projects/` from the template, plain project name as the title.
3. Fill `sp-project:` and, if a fourth-slot tool exists, `external:`.
4. Put the hub note's title in the SP project notes. This is the SP → Obsidian bridge. It is a name rather than a link, because no clickable address into a vault survives a rename or a second device. You retype it into the quick switcher (§9).
5. If you are standing up a fourth-slot tool, write the exit condition in the hub *now* (§2).

The hub is a hub. If you catch yourself writing a checklist in it, that belongs in SP.

### Running

The hub collects open questions, decisions with one line of reasoning each, and links to permanent notes. It gets touched during the weekly review, not nightly.

### Closing

Do the whole sequence in one sitting, or the project stays half-closed for months.

1. Set `status: complete` in the hub frontmatter, and add the end date.
2. Move the hub note to `30 Archive`. The daily-note lines that link to it follow the move, which is what the link-update setting in Appendix A is for.
3. **Permanent notes stay in Resources.** The project ended. The ideas did not. This distinction is the entire point of the split.
4. Complete or delete the SP project.
5. If a fourth-slot tool ran, export anything you want, archive the tool, and write the lessons-learned note in Resources.
6. Check the hub's decisions: does each one link to the reasoning that survives it?

### Worked example: the powder room

A small project, start to finish. Read it against the dishwasher example in §11: that one shows where a given piece of text goes, this one shows how a project opens and stops.

**Opening.** Three fixtures, a two-week schedule, one contractor.

- SP project: `Powder Room`
- Hub note: `Projects/Powder Room.md`, from the template
- Frontmatter: `sp-project: Powder Room`, `started: 2026-09-14`, `external:` blank
- SP project notes: `Powder Room`, the hub note's title, which is also the SP project name

`external:` stays blank on purpose. The room has one vendor and about nine decisions in it. If you find yourself wondering whether a project needs a fourth-slot tool, it does not.

**Running.** Two weeks of traffic, sorted by the routing table:

> **SP tasks:** "Order the wall-hung carrier", "Confirm the vanity clears the door swing", "Book the electrician for the sconce". The descriptions hold model numbers and the rough opening dimensions.
>
> **Daily note, `2026-09-16`:** "tile setter says the 2x2 mosaic needs a flatter substrate than what's down there." Context. It moved the schedule, not your beliefs.
>
> **Hub, Open questions:** "Sconces or overhead? Depends on whether the mirror ends up recessed."
>
> **Hub, Decisions & reasoning:** *"Wall-hung toilet. Buys back 9in of floor in a room that has 38in of it."*
>
> **Resources:** `Small rooms invert the material budget`. A ten-dollar-per-square-foot upgrade costs 180 dollars across an 18-square-foot floor. The tile you rule out everywhere else is affordable here. Linked to `Slab moisture gates flooring choice`, because the substrate still decides before preference does.
>
> **Resources:** `Wall-hung fixtures move work upstream of drywall`. The carrier gets framed before the walls close, so a late change is not a change, it is a demolition. Linked to `Late-discovered dependencies cost more than slow tasks`.

**The contractor.** One person generates traffic in six places over two weeks, and none of it is the same kind of text. This is the case that exercises every boundary in the handbook at once.

| When | What | Where |
|---|---|---|
| Before day 1 | The bids, and the one line for why this one won: *"Ruiz. The only one who asked about the stack before quoting."* | Hub, *Decisions & reasoning* |
| Day 1, once | Phone number, license number, the agreed draw schedule | SP project notes (§11). You need it repeatedly while the job runs |
| Ongoing | "Call Ruiz about sconce height", "Release the second draw" | SP tasks, with dates |
| Ongoing | What they say on site: "Ruiz thinks the vent can share the existing chase" | Daily note. Context, not a principle |
| Once, if it generalizes | `Trades who ask about the substrate before quoting are the ones who finish on budget` | Resources, into the MOC's substrate group |
| Close-out | The verdict: name, number, and whether you would hire them again | `Home.md`, under *Standing facts* |

The last row is the one that gets missed. A contractor outlives the project that introduced them, so their record cannot sit in a hub note bound for Archive. Areas hold standing facts about a responsibility you keep, and "who to call about plumbing in this house" is exactly that.

So the phone number moves rather than duplicating. It lives in SP while the job runs, because that is where you are already looking at 7am. At close-out it moves to `Home.md` and the SP copy dies with the project. Same rule as §11: put it where retrieval is cheap at the time you will want it. The address changes when that time changes.

Both new notes link into notes written during the kitchen, a project that is already archived. That is the split earning its keep. The kitchen is over, what it taught you is still in Resources, and it surfaced two rooms later through the `[[` picker.

**Closing.** One sitting, the day the contractor leaves:

1. `status: complete` and the end date in the hub frontmatter
2. `Powder Room.md` moves to `30 Archive`
3. `Small rooms invert the material budget` and `Wall-hung fixtures move work upstream of drywall` stay in `20 Resources`
4. SP project marked complete
5. Contractor's line moves from SP project notes to `Home.md`, with the verdict attached
6. No tool to tear down, so no lessons-learned note. The hub's four decision lines are the record
7. Check: the wall-hung decision links to the note that explains it

**What survives.** The SP project becomes a worklog entry. The hub sits in Archive if you ever need the dates. Ruiz is in `Home.md`, where you will look for them in three years without remembering which room they worked on. Two claims stay in Resources, and they join `Home Renovation MOC` at the next weekly review. Those two are the only parts that will change what you do in the next bathroom.

---

## 11. Boundaries

### Logistics versus reasoning

The genuinely ambiguous case whenever a project has its own tool. Decide it once, apply it everywhere.

- **The decision plus one line of why** → the project tool, on the record
- **The full reasoning** → Obsidian permanent note, linked from that record

> The project tool records *"Engineered hardwood. Solid was a warranty risk on this slab."* Obsidian holds `Slab moisture gates flooring choice` with the readings, what the installer said, and what you would do differently.

Without this rule you will open the tool in a year and find a choice with no rationale, or find the tool retired and the reasoning gone with it.

**The same boundary applies with no project tool.** The hub note carries the decision line under *Decisions & reasoning* and links out to the permanent note. Only the address changes.

### Super Productivity versus Obsidian

SP has real note-taking features, so this question comes up every time you write something down. **The test is survival: does this text still matter after the task is checked off?** No → SP. Yes → Obsidian.

| Place in SP | What it is for | Lifespan |
|---|---|---|
| **Task description** | Scratch space for doing the task: the phone number, three measurements, steps in order. Supports markdown and checklists | Dies with the task |
| **Project notes** | Standing operational reference you need repeatedly while the project runs: account numbers, delivery window, gate code, **the hub note's title** | Dies with the project |
| **Project bookmarks** | Links, files, commands that genuinely have addresses: the supplier's site, a spec sheet, a delivery tracker | Dies with the project |

#### What goes in a task description

The row above is the rule. This is the test: **put in whatever you would otherwise have to go and find while standing there at 7am, and nothing else.** The measurement you would re-measure, the number you would re-look-up, the constraint that rules an option out, the steps in the order they have to happen. Markdown and checklists render, so a task you can lose your place in gets a checklist.

> *Example:* "Order the wall-hung carrier" holds the rough opening, the model number, and *"carrier bolts to framing before drywall"*. It does not hold why wall-hung won. That is a decision line in the hub and a claim in Resources.

There is no template for this and there should not be. A task description's shape changes with every task and the text dies tomorrow, so a form around it is paid for every time and recovered never (§8).

Two things it never holds:

- **Anything after the word "because."** That sentence is reasoning. It will outlive the task, so it fails the survival test above. The decision plus one line of why goes to the hub, the reasoning goes to Resources.
- **A link into the vault.** What crosses back into SP is a name, never an address (law 2). If the task genuinely needs the note, the hub's title is already in the project notes and you retype it into the switcher (§9).

**The bridge runs on names, not links.** SP project notes hold the hub's title, the hub's frontmatter holds `sp-project`, and the two strings match. Name both after the project and there is nothing to remember. A shared name also survives what a URL does not. A vault rename, a move to a phone, an export and re-import, or replacing SP itself.

**What never goes in SP:** reasoning, tradeoffs, why you chose X over Y, anything you would want to find in three years for a reason different from why you wrote it.

**Why the boundary is shaped this way.** Retrieval in SP degrades sharply once work is finished. Completed tasks appear in the worklog by title, and getting back to a description means finding the right day and restoring the task. Nothing is lost, but it is a dig. Obsidian is the opposite: everything stays searchable forever at zero effort. So the rule follows from the tools' actual shapes. **Put things where retrieval is cheap at the time you will want them.** Operational text is needed now and never again, so friction later costs nothing. Reasoning is needed later by definition, so it goes where later is free.

### Worked example: buying a dishwasher

- **SP task description:** model numbers under consideration, cabinet opening measurements, a checklist (confirm depth, confirm panel kit availability, confirm delivery clears the stair turn)
- **SP project notes:** the store's return window, the appliance account number
- **Obsidian daily note:** "salesperson says panel kits are a 6-week lead time". Context, not a principle
- **Obsidian permanent note:** `Panel-ready appliances constrain cabinet depth`, in your words, linked to the `Kitchen Renovation` hub and to other notes about spatial constraints
- **Obsidian hub, under Decisions & reasoning:** one line, *"Chose the 24in panel-ready over the integrated model; integrated pushed the run 1.5in into the walkway."*

When the dishwasher arrives, the task is checked and the first two bullets evaporate. The last three are still there in five years, and they are the only parts you would have missed.

---

## 12. Sketches and attachments

1. Photograph it.
2. Drop it into `_attachments` as `sketch-YYYY-MM-DD-topic.jpg`.
3. Embed it: `![[sketch-2026-08-12-kitchen-island.jpg]]`.
4. **Write one sentence underneath saying what the sketch decided.** "Moved the island 8in toward the window so the dishwasher door clears."

Images are not searchable. That caption is the only thing that will ever surface the sketch again. An uncaptioned image is a candidate for deletion at the quarterly check.

---

## 13. Health check

Run this at the weekly review. Numbers, not impressions.

| Signal | Healthy | Fix if not |
|---|---|---|
| `00 Inbox` after review | 0 items | You are using it as a lazy destination. Route harder at capture. |
| Permanent notes this week | 3 to 15 | Above: transcribing. Below and falling for weeks: the nightly pass has stopped. Reference notes do not count toward this. |
| Orphan permanent notes from this week | 0 | Connect or cut, now. Unlinked reference is not an orphan (§7). |
| Areas | Under 10 | Something in there is a Resource or a finished responsibility. |
| Active hubs | One per SP project that is not an Area | Close the drift in either direction (§2). |
| SP projects | Your Areas, plus what is running | A project nobody has touched in a month is finished or was never a project. |
| Nightly checkbox ticked | 5+ nights | Three missed nights in a row is the failure pattern, not a bad week. |
| Days since last system change | 30+ | See §15. Does not apply before day 30. |

### Troubleshooting

| Symptom | Actual cause | Fix |
|---|---|---|
| Nightly pass keeps getting skipped | The pass is too long, meaning you are transferring unstarred items | Star less during the day, transfer only stars |
| Notes exist but you never find them | A permanent note carrying a topic title, or reference titled as something other than what you would type for it | Rename to what you searched for as you rediscover them (§9). Claims for your thinking, plain words for the rest (§7) |
| Resources fills with material you never reopen | Keeping copies the link would have covered | Apply the must-survive test (§7). Delete the rest; the source is still where it was |
| Vault feels like a pile | No MOCs, or MOCs with no commentary | Weekly step 5, then §8 |
| Everything lands in the daily note | Graduation test not being applied | Ask what decision the note would change (§7) |
| Capture scattered across apps | More than one digital fallback | Delete the others. The daily note is the only one |
| Fourth-slot tool feels like the project | Structure editing | Freeze structure for two weeks, batch updates weekly |
| Reasoning found in an SP task description | Survival test skipped | Move it to Resources, link it from the hub |
| Reluctance to open the vault | Usually accumulated small debt: an unroutable inbox, an unclosed project | Do the monthly sweep before doing anything else |

---

## 14. Durability

The vault is plain markdown, which is what makes it a long-term store. That guarantee only holds if the files exist somewhere else too.

- **The vault folder gets versioned or synced.** Either works. Git gives you history and a diff of what you changed. A sync service gives you less work. Pick one and never rely on it being both.
- **`_attachments` is the bulk of the size.** If a size limit ever forces a choice, the markdown is what must survive.
- **SP data is not plain text.** It needs a deliberate export. Find the export in SP's settings once, then repeat it quarterly to the same location (§6).
- **A fourth-slot tool holds your data hostage by default.** Confirm it can export before you commit to it, not when you are closing the project.
- **Test the restore quarterly.** Recover one note and one attachment to a scratch folder. A backup you have never restored from is a hypothesis.

---

## 15. Changing Iara

The common way a system like this fails is that maintaining it becomes the project. So changes to Iara are themselves governed.

### Setup is not change

None of this applies until the first monthly sweep (Appendix B). Until then the handbook is still being written, and it sits at 1.0.

A rule you cannot execute, a destination nothing defines, a section that contradicts a law: fix those on the spot. There is no month of use to argue from, so the rules below have nothing to weigh. Versioning a system while you are still building it records noise and calls it history.

If a fix taught you something worth keeping, write the permanent note, the same as for anything else. A typo does not need one.

At day 30 the rest of this section takes effect, and the version starts moving.

### Once it is running

- **One change per month, at the monthly window.** Not the day the idea arrives.
- **Write the change down** in a permanent note tagged `#iara`: what changed, what problem it solves, what you expect to be different in a month. The tag is what makes the change notes findable as a set, and it is the only tag the method requires.
- **The problem must have appeared in the health check or troubleshooting table.** A change motivated by an article you read is not a change, it is tinkering.
- **Revisit at the next monthly window**, which starts by collecting the tagged notes (§6). If nothing improved, revert. Reverting is cheap and almost never happens, which is why it must be written into the rule.
- **Plugins count as changes.** So do new templates, new folders, and new frontmatter fields.
- **Every change bumps this handbook.** Raise the version number and the date at the top. Minor version for a rule change, major for a change to the components themselves. The permanent note holds the reasoning, the version tells you which handbook you were following at the time.

The durable core is notebook → SP + Obsidian. Everything else is scaffolding for one project at a time, and scaffolding is supposed to come down.

---

## Appendix A: Setup

Do this once. Days 1 and 2, then stop.

### Vault

Create a new vault. Name it something boring and permanent, since you will type it for years.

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

Create them empty and do not add a ninth. §2 says what each one is for, and §7 covers the one with rules inside it.

### Settings to change immediately

- Files & Links → **Default location for new attachments**: `_attachments`
- Files & Links → **New link format**: shortest path (keeps links readable)
- Files & Links → **Automatically update internal links**: on
- Editor → **Readable line length**: on
- Appearance → a font size you can read at 11pm, because that is when you will use it

### Core plugins on

| Plugin | Why |
|---|---|
| **Daily notes** | Capture surface. Folder `Daily/`, format `YYYY-MM-DD`, assign the daily template |
| **Templates** | The three below. Folder `Templates/` |
| **Backlinks** | On by default. The engine of the whole method |
| **Outgoing links** | Shows what a note points to |
| **Tag pane** | Light use only |
| **Command palette** | `Cmd/Ctrl+P`, how you will do most things |
| **Quick switcher** | `Cmd/Ctrl+O`, how you will navigate. Not the file tree |

### Core plugins off

- **Graph view.** Pretty, not a working tool. Nobody navigates by it, and turning it off removes a procrastination surface.
- **Canvas, Audio recorder, Slides.** Off until a specific need appears.

### Community plugins

**Frozen for three months.** This is a real recommendation, not caution for its own sake. You cannot tell what you need until you have a few hundred notes, and plugin-tinkering is the most common way vaults die.

At month three, verify current names and maintenance status in the in-app browser before installing anything.

- **If daily notes feel manual** → *Calendar* or *Periodic Notes*
- **If templates need dates or prompts filled in automatically** → *Templater*
- **If you want auto-generated indexes and cannot stand maintaining MOCs by hand** → *Dataview* (highest time-sink risk of the three)
- **If mobile capture friction is real** → look at quick-capture options then, not now

After month three, plugins are governed by §15 like any other change.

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

**Claim** is one paragraph in your own words. **Links** holds full sentences connecting this note to existing ones, with the reason.

This template is for permanent notes and nothing else. Reference gets no template and no frontmatter: a paint list is a paint list, and a form around it would only be a form (§7).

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

`sp-project:` holds the Super Productivity project name. `external:` holds a URL if the project has a dedicated tool, otherwise blank. This frontmatter is the entire integration. You do not need automation, you need one place to click through from.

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

**Current state** is a short paragraph you rewrite at the monthly audit, not a log. **Standing facts** holds what §7 routes here: the numbers, the specifications, the people, each on one line, with the contractor verdicts that outlive the projects that found them (§10). A fact that no longer fits on one line becomes a reference note in Resources, and this section links to it. **Open threads** holds the questions this responsibility keeps raising and has not settled. Questions only. The moment you know what to do about one, it is actionable and SP takes it. **Related notes** links the active hubs and the MOCs (§8).

An Area note is the one place in the vault where old text gets overwritten, and it never grows a change log. Overwrite, do not append. The roof was resealed, so the line about the old sealant goes.

Nothing is lost, because the event is already dated somewhere else. It went into that day's note as one line under *Log*, linked to whatever it belongs to: `Painted the house yellow [[House Painting]]`. Read the daily notes back and you have the history. Read the Area note and you have the present, which is the only reason to open it.

The event and the state are two items, not one, so law 1 holds. Same split as a decision line and the reasoning behind it (§11).

`status: complete` and a move to Archive retires an Area, the same way a project closes.

### Naming conventions

- Permanent notes: claims, not topics (§7)
- Reference: the words you would type to find it, `Kitchen paint colors` (§7)
- Literature notes: the source, `Fine Homebuilding — subfloor prep, Mar 2024` (§7)
- Explainers: the topic, `How radiant floor heating works` (§7)
- Kept sources: `src - The 9 Delights` (§7)
- MOCs: `Home Renovation MOC`, `Cooking MOC`
- Project hubs: plain project name, `Kitchen Renovation`
- Area notes: plain responsibility name, `Home`
- Sketches: `sketch-YYYY-MM-DD-topic.jpg`
- Dates always `YYYY-MM-DD`

---

## Appendix B: The first two weeks

- **Days 1–2:** folders, templates, settings, and one SP project per Area (§2). Stop. Do not install anything, and do not add an SP project for a project you have not started.
- **Days 3–14:** notebook all day, nightly pass every night. Write permanent notes only when a claim is obvious.
- **Deliberately under-graduate.** The predictable failure is fifteen permanent notes a day for two weeks, then none forever. If you are producing that many, you are transcribing.
- **Do not build MOCs.** They come from clusters that already exist, not from a plan (§8).
- **First weekly review at day 7**, even if it feels thin.
- **First monthly sweep at day 30.** That is also the first time you are allowed to want anything changed, and where §15 takes effect. Until then the handbook is a draft you fix in place at 1.0.

---

## Appendix C: Quick reference

**Routing:** actionable → SP. Logistics → project tool or hub. Reusable idea → Resources, claim-titled and linked. Something to look up later → Resources, plain title, unlinked is fine. Context → daily note. Nothing → cross it out.

**SP shape:** one project per Area, one per active project, names identical to the notes. No inbox, no tags until a list needs one.

**Nightly (5–10 min):** starred pages → route → write and link → cross out → tick the box.

**Weekly (30 min):** re-read the week's notes → link orphan claims → empty Inbox → batch tool updates → MOC if a cluster exists → reconcile SP → health numbers.

**Monthly (20 min):** archive sweep → Areas audit → orphan sweep → the one allowed system change.

**Quarterly (45 min):** restore test → SP export → MOC health → attachment captions.

**Tests.** Survival test: does it outlive the task? Graduation test: does it change a decision? Ownership test: is the thinking yours? If so it is claim-titled and linked before you close it, and if not it is titled for lookup and owes nothing. Cluster test: ten notes on a theme, then the MOC. Index test: delete a MOC's prose, and if nothing is lost it was an index. Five-second rule: stop deliberating, take the cheaper option.

**After a gap:** 48 hours of starred pages. Nothing older. Ever.
