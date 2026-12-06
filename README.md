# Commonplace

Commonplace is PARA in an Obsidian vault, with a pocket notebook for capture and [Super Productivity](https://github.com/johannesjo/super-productivity) for recurring chores.

This repository is the empty vault: the folders, four templates, and [Commonplace Handbook.md](Commonplace%20Handbook.md). Read the handbook. It is short.

[AGENTS.md](AGENTS.md) restates the handbook for AI agents, such as Claude Code run in the vault folder: the schema, safety rules, and procedures for project spin-up, closing, inbox processing, and periodic audits. `CLAUDE.md` points Claude Code at it.

## Getting started with iCloud

1. In Obsidian on the Mac, create a new vault and choose **Store in iCloud**. It lands in `~/Library/Mobile Documents/iCloud~md~obsidian/Documents/<VaultName>`.
2. Download this repository as a ZIP (**Code → Download ZIP**), and copy its folders, `Templates/`, `Commonplace Handbook.md`, `AGENTS.md` and `CLAUDE.md` into the vault.
3. In Finder, right-click the vault folder and choose **Keep Downloaded**.
4. Apply the settings in the handbook's Appendix, and set up a backup as it describes. iCloud syncs, but it does not back up.
5. Open the vault on the phone from Obsidian's iCloud vault list.

**Updates:** when the handbook changes, download `Commonplace Handbook.md`, `AGENTS.md`, and anything changed in `Templates/` from GitHub, and copy them over your vault's copies. Nothing else in the vault is touched.

## Getting started with git

For a vault versioned in git instead of iCloud: use one working directory with two remotes, this repository as a read-only source of updates and your own private repository for notes.

```bash
git clone https://github.com/ajsentis/commonplace.git commonplace-vault
```

```bash
cd commonplace-vault
```

```bash
git remote rename origin template
```

```bash
git remote set-url --push template no-push-the-template-is-read-only
```

```bash
gh repo create commonplace-vault --private --source=. --remote=origin --push
```

Your `.obsidian/` folder is not versioned. To pull in updates:

```bash
git fetch template && git merge template/main
```

## Moving a 2.0 or 2.1 vault to 2.2

Version 2.2 moves MOC membership from a body line to a `related:` property, allows `aliases:`, and limits `area:` to one Area per note.

1. Make a dated copy of the vault folder.
2. Bring in the new handbook and templates.
3. In each note with a `Related: [[_<Topic> MOC]]` line, move the links into a `related:` list property and delete the line. Search for `Related:` to find them.
4. In the Properties view, set `area` to Text and `related` to List.
5. In any note whose `area:` lists more than one Area, keep the one you would look in first and link the others from the body.
6. Rename any notes that share a title, prefixing project working notes with the project name.

## Moving an Iara 1.x vault to Commonplace 2.x

Version 2.0 renamed the system from Iara to Commonplace, renumbered the folders, dropped daily notes, and removed `iara-template/`.

1. Make a dated copy of the whole vault folder, outside iCloud.
2. Close Obsidian on every other device until the move is done, so iCloud does not sync half-moved files into conflicts.
3. Bring in the new handbook and templates: copy them in for an iCloud vault, or for a git vault run `git remote set-url template https://github.com/ajsentis/commonplace.git`, then fetch and merge.
4. Move notes, preferably inside Obsidian so links update:
   1. `Projects/<Name>.md` to `10 Projects/<Name>/<Name>.md`, for active projects.
   2. Everything in `10 Areas/` to `20 Areas/`.
   3. Everything in `20 Resources/` to `30 Resources/`.
   4. Everything in `30 Archive/` to `40 Archive/`.
   5. `Daily/`: move anything worth keeping to `00 Inbox`, delete the rest, then delete the folder.
5. Delete `Iara Handbook.md` and the old templates `Daily`, `Permanent Note`, `Project Hub`, and `Area Dashboard`.
6. Delete the empty old folders, and change the settings listed in the handbook's Appendix.

Moves made outside Obsidian, by a script or Claude Code, do not rewrite links. With the shortest-path link format, a `[[Note]]` link resolves by name wherever the file sits, so the only links at risk are ones that spell out a folder path or point to a name two notes share.

The old frontmatter fields (`status`, `sp-project`, `external`, `created`) are harmless. Delete them when you next edit a note.
