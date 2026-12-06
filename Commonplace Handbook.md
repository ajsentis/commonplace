# The Commonplace Handbook

**Version 2.2, 2026-12-06**

Commonplace is PARA in an Obsidian vault, with a pocket notebook for capture and Super Productivity (SP) for recurring chores. The name comes from the commonplace book: a personal record of facts, recipes, and how-tos kept for looking up later.

Version 2.0 is a rewrite, and the first under this name. Version 1.0, called Iara, is in git history.

---

## 1. Rules

1. **Capture goes to the notebook or `00 Inbox`.** Nowhere else.
2. **Every fact lives in one note.** Everywhere else links to it. Two copies of an IP address will eventually disagree.
3. **Title a note with the words you will search for.** Titles are unique across the vault. Prefix a project's working notes with the project name: `Powder Room - Options`.
4. **To-dos live in the note they belong to.** Recurring chores live in SP.
5. **Resources stays flat.** Grouping comes from the `area:` and `related:` properties and links, not folders.
6. **Weekly review, Sunday evening.** SP reminds you.
7. **Sync is not backup.** Keep a copy that a deletion cannot reach: Time Machine, or a dated copy of the vault folder (Appendix).

---

## 2. Components

| Component | Holds |
|---|---|
| **Pocket notebook** | Anything, captured away from a screen |
| **Obsidian** | Everything kept: projects, areas, reference, to-dos |
| **Super Productivity** | Recurring chores, including the weekly review |

When the notebook is not on you, create a note in Obsidian. It lands in `00 Inbox`.

---

## 3. Folders

| Folder | Holds |
|---|---|
| `00 Inbox` | Unprocessed captures. The default location for new notes. Emptied weekly |
| `10 Projects` | One folder per active project |
| `20 Areas` | One note per ongoing responsibility: `Home`, `Homelab`, `Finances`, `Kids` |
| `30 Resources` | Everything else worth keeping. Flat |
| `40 Archive` | Finished projects. Never Areas |
| `Templates` | `Area`, `Project`, `Note`, `MOC` |
| `_attachments` | Images, PDFs, scans |

**Where does it go?** If it has an end, it is a project. If you maintain it indefinitely, it is an Area. Otherwise it goes in Resources.

---

## 4. Notes

### Area notes

One note per responsibility, from the `Area` template. It holds the present, not a history, so overwrite lines when they change. An Area is never retired or archived: when a responsibility ends, say so in its Overview and leave it in `20 Areas`, so every `area:` link keeps working.

| Section | Holds |
|---|---|
| **Overview** | Facts and current state: inventory tables, people, numbers, specs. Put a date next to anything you need to know when it was last done: `Furnace filter: 16x25x1, every 90 days, last done 2026-11-02` |
| **Processes** | Maintenance steps, recipes, how-tos. A short one goes inline. One longer than a screen becomes its own note in Resources, with `area:` set to this Area |
| **Open Items** | Checkboxes for questions to investigate and one-off to-dos, then a built-in **Active projects** list of every project whose main note has `area:` set to this Area. When a question turns out to have an end, start a project and delete the question; the project appears in the list by itself |
| **Notes** | A built-in list of every note that links to this Area, except active projects, which are listed under Open Items. Nothing to maintain |

### Projects

A project is a folder: `10 Projects/Powder Room/`, with a main note `Powder Room.md` from the `Project` template. Other notes for the project go in the same folder.

| Section | Holds |
|---|---|
| **Overview** | The goal, and what "done" means |
| **To-dos** | Checkboxes |
| **Decisions** | Each decision with one line of why |
| **Notes** | A built-in list of every other note in the project folder |

Set `area:` on the main note to the one Area it serves, for example `[[Home]]`, so the project appears in that Area's Active projects list.

**Closing a project:** move the folder to `40 Archive`, and it drops off the Area's Active projects list. Before that, move anything still useful out of it: a fact into the Area note, or a note into Resources.

### Resources

Everything else worth keeping: reference, research, recipes, explainers, lists, manuals. There are no note types.

1. Title it with the words you will search for.
2. Set `area:` if it belongs to an Area. It holds one Area, and it is what makes the note appear on that Area's page. When a note seems to serve two Areas, pick the one you would look in first and link the other from the body, or send the note to a MOC.
3. Set `related:` to each MOC the note belongs to. It holds as many MOCs as needed.
4. Add `aliases:` only when the thing has a second name you also search for, such as `NAS` for `Synology DS920`. The quick switcher and link suggestions match aliases.
5. There are no tags and no other properties: grouping comes from `area:`, `related:` and folders, and finding comes from titles, aliases and search.
6. Link to another note when the connection is obvious. Links are encouraged, not required.
7. Keep a link to a web source, not a copy. Copy only what must survive, such as a manual or a warranty, as a PDF in `_attachments` embedded in a note.

### Where a note shows up

| To put a note on… | Do this |
|---|---|
| An Area's Notes list | Set `area:` to that Area. One Area per note. Any link to the Area note also puts it on the list |
| An Area's Active projects list | Make it a project's main note, in `10 Projects/<Name>/`, with `area:` set |
| A project's Notes list | Put it in the project folder. No `area:` needed |
| A MOC's Not yet grouped list | Add `[[_<Topic> MOC]]` to its `related:` property. It leaves the list once the MOC links to it |
| Nowhere but backlinks | Link to it. A plain link puts the note on no list |

A project's working notes, such as option tables and comparisons, go in its folder without `area:`, so the Area page shows the project and not its clutter. Reference that will outlive the project goes in Resources with `area:` set, linking to the project if that helps.

### MOCs (optional)

A Map of Content groups related notes and says in one sentence why each group belongs together. Write one when a topic in Resources reaches about ten notes and the Area's Notes list is no longer enough. Title it `_<Topic> MOC` (the underscore keeps MOCs at the top of Resources in the file tree), make it in Resources from the `MOC` template, and leave `area:` empty, since a topic can cut across Areas. An AI assistant can draft one from the notes. Check that each group's sentence says something the list of titles does not.

To send a note to a MOC, add `[[_<Topic> MOC]]` to its `related:` property. A note can list as many MOCs as it needs. It appears in the MOC's built-in **Not yet grouped** list until you link it under a group, and then drops off.

---

## 5. Weekly review: 10 minutes, Sunday evening

A recurring SP task, `Commonplace weekly review`, is the trigger. Process the inbox at any other time too. Sunday is only the minimum.

1. **Empty the inbox.** That means every notebook page since the last review, plus `00 Inbox`. Each item becomes one of these:
   1. a to-do in a project or Area note,
   2. a line in an Area note,
   3. a note in Resources or a project folder, with `area:` set,
   4. or nothing. Cross it out or delete it.
2. **Walk the projects.** Tick or delete to-dos. Move finished project folders to `40 Archive`.
3. **Scan each Area's Open Items.** Tick what is done, delete what is dead, and start a project for any question that now has an end.
4. **File each MOC's Not yet grouped notes** into a group.

---

## 6. Finding things

1. **Quick switcher** (`Cmd/Ctrl+O`): type the title.
2. **Search** (`Cmd/Ctrl+Shift+F`): type a phrase. The `task-todo:` operator searches only unticked checkboxes, for example `task-todo:furnace`.
3. **The Area note:** its Notes list shows everything attached to it.

When a search fails for a note you know exists, rename the note if the words you searched for are better. If both names are in use, add the new words to its `aliases:` instead.

---

## 7. Super Productivity

SP holds recurring chores and nothing else. Organize it however works. No name in SP needs to match the vault.

When you tick a chore whose last-done date is tracked in an Area note, update the date there.

---

## 8. Changing Commonplace

Change this handbook whenever something causes friction, and bump the version: minor for a tweak, major for a restructure. Keep it short. When a change adds a rule, look for one to remove.

---

## Appendix: Setup

### Folders

```
00 Inbox/
10 Projects/
20 Areas/
30 Resources/
40 Archive/
Templates/
_attachments/
```

### Where the vault lives

The vault syncs through iCloud. On a Mac it sits at `~/Library/Mobile Documents/iCloud~md~obsidian/Documents/<VaultName>`, and Obsidian on the phone opens the same folder. In Finder, set the vault folder to **Keep Downloaded**, so no note becomes a cloud-only placeholder that search and other tools cannot read.

### Backup

iCloud copies a deletion or a corrupted file to every device, so it does not protect the vault (rule 7). Use one of these:

1. **Time Machine.** It backs up only files stored on the Mac, so keep the folder downloaded. Once, open a backup and confirm the vault folder is in it.
2. **A dated copy** of the vault folder, made at the first weekly review of each month and kept outside iCloud.

Before any bulk change, such as a migration or a script run across the vault, make a dated copy first.

### Settings

1. Files & Links, **Default location for new notes**: `00 Inbox`
2. Files & Links, **Default location for new attachments**: `_attachments`
3. Files & Links, **New link format**: shortest path
4. Files & Links, **Automatically update internal links**: on
5. Core plugin **Templates**, template folder: `Templates`
6. Properties view, property types: `area` as Text, `related` as List. `aliases` is a List already

### Core plugins

1. **On:** Templates, Bases, Properties view, Backlinks, Quick switcher, Search, Command palette.
2. **Off:** Daily notes.

No community plugins are needed. Bases needs a current Obsidian version, on the phone too.

### Templates

1. **`Area`**: the four sections in §4, with the Active projects and Notes lists built in.
2. **`Project`**: the `area:` property, the four sections in §4, with the Notes list built in.
3. **`Note`**: the `area:` and `related:` properties. Use it for anything in Resources.
4. **`MOC`**: an intro line, a Groups section, and the Not yet grouped list built in.
