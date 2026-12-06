# Commonplace: Agent Guide

Operating instructions for AI agents working in a Commonplace vault. Matches **Commonplace Handbook 2.2**. `Commonplace Handbook.md` is authoritative: if this guide and the handbook disagree, follow the handbook and report the disagreement.

The vault is a folder of Markdown files read by Obsidian. The owner reads it on a Mac and a phone. Your changes appear on every device.

---

## 1. Safety rules

1. **Report first, change second.** For cleanups and audits, produce the report, then apply only the fixes the user approves.
2. **Never delete a note or attachment without explicit approval.** Propose it, with the reason.
3. **Make changes recoverable.** Before any change that touches more than a few files: in a git vault, confirm the working tree is clean and commit; otherwise ask the user to make a copy of the vault folder, and wait. iCloud sync copies a bad edit to every device.
4. **Moves and renames do not update links when you make them.** Obsidian rewrites links only for moves made inside Obsidian. After any rename, rewrite every link to the old name yourself (§4.3).
5. **Do not touch** `.obsidian/`, `Templates/` (unless asked), `Commonplace Handbook.md` (unless asked), or the ```` ```base ```` code blocks inside notes. Those blocks are queries; editing them breaks the lists the user relies on.
6. **Preserve the user's text.** Change only what the task requires. Do not reformat, reorder, or rewrite prose.
7. **Stop on sync artifacts.** If you find `*.icloud` placeholder files, notes are not downloaded: stop and tell the user to set the vault folder to Keep Downloaded. Files named like `Note 2.md` beside `Note.md` may be sync conflicts: report them, do not merge them yourself.

---

## 2. Vault layout

| Path | Holds |
|---|---|
| `00 Inbox/` | Unprocessed captures. Should be empty after each weekly review |
| `10 Projects/<Name>/` | One folder per active project; main note `<Name>.md` |
| `20 Areas/<Area>.md` | One note per ongoing responsibility |
| `30 Resources/` | Everything else worth keeping. **Flat: no subfolders** |
| `40 Archive/` | Finished project folders and retired Area notes |
| `Templates/` | `Area.md`, `Project.md`, `Note.md`, `MOC.md` |
| `_attachments/` | Images, PDFs, scans |

The vault root holds only the folders above, `Commonplace Handbook.md`, `README.md`, `AGENTS.md`, and `CLAUDE.md`.

**Classification:** has an end → project. Maintained indefinitely → Area. Otherwise → Resources.

---

## 3. Schema

### 3.1 Properties

Only these properties exist. Links inside properties must be quoted (Obsidian Help, "Properties").

| Property | On | Type | Value |
|---|---|---|---|
| `area` | Resources notes, project main notes | Text | Exactly one link to a note in `20 Areas/`, e.g. `area: "[[Home]]"`, or empty |
| `related` | Any note | List | Links to MOCs, any number |
| `aliases` | Any note | List | Other names the user searches for. Only when needed |
| `started` | Project main notes | Date | `YYYY-MM-DD` |

```yaml
---
area: "[[Homelab]]"
related:
  - "[[_Networking MOC]]"
  - "[[_Backups MOC]]"
aliases:
  - NAS
---
```

No tags. Obsolete fields from older versions: `status`, `sp-project`, `external`, `created`, `tags`. Remove them when editing a note for another reason; report them in audits.

### 3.2 Titles

1. A title is the words the user would search for.
2. Every filename is unique across the vault, `Templates/` excepted. Links resolve by filename (shortest-path format), so two notes with one name make links ambiguous.
3. Working notes inside a project folder are prefixed with the project name: `New Shower Tile - Options.md`.
4. MOCs are named `_<Topic> MOC.md` and live in `30 Resources/`.

### 3.3 How notes appear on lists

All lists are Obsidian Bases queries built on links. A link in a property counts the same as a link in the body.

| List | A note appears when |
|---|---|
| Area → Notes | It links to the Area note (normally via `area:`) and is not an active project main note |
| Area → Active projects | It is `10 Projects/<Name>/<Name>.md` and links to the Area note |
| Project → Notes | It is in the project folder |
| MOC → Not yet grouped | It links to the MOC (normally via `related:`) and the MOC body does not link to it |

### 3.4 Note structures

1. **Area note** (`Templates/Area.md`). Sections, in order: `## Overview` (current facts; dated maintenance lines such as `Furnace filter: 16x25x1, every 90 days, last done 2026-11-02`), `## Processes` (how-tos; any longer than a screen become their own Resources note with `area:` set), `## Open Items` (checkboxes, then the Active projects base), `## Notes` (base). Holds the present: overwrite lines, do not append history.
2. **Project main note** (`Templates/Project.md`). Properties `area`, `started`. Sections: `## Overview` (goal and a `Done when:` line), `## To-dos`, `## Decisions` (each with one line of why), `## Notes` (base).
3. **Resources note** (`Templates/Note.md`). Properties `area`, `related`. Free-form body.
4. **MOC** (`Templates/MOC.md`). No `area`. Intro sentence, `## Groups` with `### <Group>` headings, each with one sentence on why the notes belong together and a list of links, then `## Not yet grouped` (base).

---

## 4. Procedures

### 4.1 Spin up a project

Inputs: project name, Area, goal, done-when condition, initial to-dos. Ask for any that are missing; propose a name that follows §3.2 if the user gave only a description.

1. Check the name is unused: no file `<Name>.md` and no folder `<Name>` anywhere in the vault.
2. Check the Area exists as `20 Areas/<Area>.md`. If not, ask; do not create Areas unprompted.
3. Create `10 Projects/<Name>/<Name>.md` from `Templates/Project.md`, unchanged except:
   1. `area: "[[<Area>]]"`
   2. `started: <today, YYYY-MM-DD>`
   3. Goal under `## Overview`, and the `Done when:` line completed.
   4. To-dos under `## To-dos` as `- [ ] ` lines.
4. If the project answers a question in the Area's `## Open Items`, delete that checkbox line.
5. Move any related notes from `00 Inbox/` into the folder, prefixing their names (§3.2) and fixing links (§4.3).
6. Working notes in the folder get no `area:`. Reference that will outlive the project goes in `30 Resources/` with `area:` set instead.

### 4.2 Close a project

Only when the user says the project is done, or approves your proposal to close it.

1. List unticked to-dos in the main note and working notes. Ask whether to drop them or move them to the Area's `## Open Items`.
2. Propose what to keep outside the archive:
   1. Facts that stay true (model numbers, settings, contacts, dates) → a line in the Area's `## Overview`.
   2. Notes useful beyond the project → `30 Resources/`, with `area:` set, renamed without the project prefix if the prefix no longer helps (fix links, §4.3).
3. After approval, apply those moves, then move `10 Projects/<Name>/` to `40 Archive/<Name>/`. If that path exists, ask.

### 4.3 Rename or move a note

1. Moving a note between folders does not break `[[Name]]` links, provided the filename stays unique.
2. After a rename, replace every link to the old name across the vault, including: `[[Old]]`, `[[Old|…]]`, `[[Old#…]]`, `![[Old]]`, and quoted links in properties. Match the filename exactly; do not touch partial matches.
3. Report the number of files changed.

### 4.4 Process the inbox

The user's paper notebook is not visible to you; process only `00 Inbox/`.

For each note, propose exactly one destination:

1. a to-do in a project or Area note,
2. a line in an Area note's `## Overview` or `## Processes`,
3. a note in `30 Resources/` (with `area:` and `related:` as appropriate) or a project folder,
4. deletion.

Present the proposals as a table. Apply after approval. Retitle notes per §3.2.

### 4.5 Periodic audit

Read-only. Produce a report grouped by check, with file paths, and a proposed fix for each finding. Skip a check with no findings.

**Structure**
1. Files or folders in the vault root not listed in §2.
2. Subfolders inside `30 Resources/`.
3. Project folders without a main note `<Name>/<Name>.md`.
4. Notes in `00 Inbox/` (with age, from git history or file dates).

**Schema**
5. Duplicate filenames (§3.2).
6. `area` values that are not exactly one quoted link, or that point to a note outside `20 Areas/`. Links into `40 Archive/` mean the Area was retired: list these separately, as information.
7. `related` values pointing to anything other than an existing `_<Topic> MOC`.
8. Body lines of the form `Related: [[…]]` (pre-2.2 format). Fix: move the links into `related:` and delete the line.
9. Obsolete properties (§3.1) and any property not in §3.1.
10. Working notes in project folders without the project-name prefix.
11. Project main notes without `area` or `started`.

**Links**
12. Links whose target file does not exist.
13. Attachments in `_attachments/` that no note embeds or links to. Report only.

**Maintenance**
14. Dated lines in Area `## Overview` sections whose interval has elapsed (for example `every 90 days, last done 2026-08-01`). List them as due.
15. Projects whose to-dos are all ticked: candidates to close (§4.2).
16. Projects with no change in 60 days, if file history is available.
17. MOCs and their count of Not yet grouped notes (§3.3). Propose a group for each.
18. Topics in `30 Resources/` with about ten or more notes sharing a theme and no MOC: candidates for a MOC.
19. Empty notes.
20. Orphaned notes (§4.7).

A note without `area` or `related` is not an error by itself. It is an orphan only when it meets the definition in §4.7.

### 4.6 Draft a MOC

1. Create `30 Resources/_<Topic> MOC.md` from `Templates/MOC.md`.
2. Write the intro sentence. Group the notes under `### <Group>` headings, each with one sentence saying something the titles alone do not.
3. Add `"[[_<Topic> MOC]]"` to each member note's `related:` list.
4. Leave `area` empty.

### 4.7 Weekly review

The handbook's weekly review (§5 and rule 6) is the user's. An agent can prepare it. Produce one report, then apply approved changes:

1. **Inbox:** proposals for every note in `00 Inbox/` (§4.4). Notebook pages are the user's to transcribe.
2. **Orphaned notes:** notes outside `00 Inbox/`, `20 Areas/`, `40 Archive/` and `Templates/` that are on no list and nothing links to: no `area`, no `related`, not in a project folder, not a MOC, and no incoming links. For each, propose `area`, `related`, a link from a related note, a move to a project folder, or deletion.
3. **Projects:** unticked to-dos per project, and projects that look finished (§4.5, checks 15 and 16).
4. **Areas:** `## Open Items` checkboxes per Area, flagging questions that now look like projects (§4.1), and maintenance lines that are due (§4.5, check 14).
5. **MOCs:** Not yet grouped notes per MOC, with a proposed group for each.

---

## 5. Editing conventions

1. Dates: `YYYY-MM-DD`.
2. To-dos: `- [ ] ` and `- [x] `.
3. Links: `[[Filename]]` without path or extension.
4. Keep a link to a web source, not a copy. Copy only what must survive (manuals, warranties) as a PDF in `_attachments/`, embedded with `![[file.pdf]]`.
5. When a fact already exists in a note, link to that note instead of restating the fact. One fact, one note.

---

## 6. Keeping this guide current

When the handbook changes, update this guide to match and change the version in its opening line.
