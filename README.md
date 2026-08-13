# Iara

Iara (Inbox, Areas, Resources, Archive) is an organizational scheme based on PARA, with the Projects folder hollowed out: projects live in the task manager, and the vault keeps one hub note for each.

Iara has three components:

- A pocket notebook for capture.
- [Super Productivity](https://github.com/johannesjo/super-productivity) for anything actionable.
- [Obsidian.md](https://obsidian.md/) for reasoning and reference.

And nine rules:

1. One destination per captured item.
2. Links point outward. This vault references SP projects and external URLs, and what travels back is a name, never content.
3. Reasoning lives in the vault.
4. If the text dies with the task, it is not a permanent note.
5. A permanent note gets at least one link to an existing note before you close it. Reference notes are exempt.
6. Never transcribe a backlog.
7. Resources stays flat. Structure comes from links rather than folders.
8. The weekly review happens even when the week was thin.
9. Change Iara at most once a month, and write down why.

Everything else is procedure, and it is in [Iara Handbook.md](Iara%20Handbook.md). The process takes five to ten minutes at the end of the day and thirty minutes once a week.

## Getting started

Version the vault. Section 14 of the handbook recommends it and git gives you history and backups.

The setup is one working directory with two remotes: this repository as a read-only source of method updates, and your own private repository for your notes.

```bash
git clone git@github.com:ajsentis/iara.git iara-vault
cd iara-vault

git remote rename origin template
git remote set-url --push template no-push-the-template-is-read-only
```

This repository is public, so `https://github.com/ajsentis/iara.git` also works if you have no SSH key on this machine.

The clone is your vault. Your notes go in the eight folders at the root, and the worked example stays in `iara-template/`, the one folder you never write to. Copy the settings and the four note templates out of it once:

```bash
cp -r iara-template/.obsidian .
cp iara-template/Templates/*.md Templates/
```

Those are the only two things you take out of it. What you copy becomes yours, and nothing upstream shares a path with it again. Your root `.obsidian/` is deliberately not versioned, because it is machine-specific and because an untracked file cannot collide with anything. Appendix A is the record of what is in it.

Now make your own repository and push to it. With the GitHub CLI that is one command, and it creates the repository, adds it as `origin`, and pushes:

```bash
gh repo create iara-vault --private --source=. --remote=origin --push
```

Without the CLI, create an empty private repository on GitHub first. Then run these with your own account name in place of `YOUR-NAME`:

```bash
git remote add origin git@github.com:YOUR-NAME/iara-vault.git
git push -u origin main
```

Keep that repository private. It holds everything you think about.

When the method changes, pull it in:

```bash
git fetch template
git merge template/main
```

Three things can move: the handbook, this README, and `iara-template/`. Your notes share no path with the template, so a method update cannot collide with an Area or a project you wrote. A conflict in `Iara Handbook.md` means you edited your copy of a rule that also moved upstream. That is what the merge is for: you see the change before you accept it.

### Moving an existing vault to this layout

Skip this if your vault is new.

If you cloned before the example moved into `iara-template/`, the first merge needs care. Git reads the move as a rename and follows it. A note of yours at a path the example also used, most often `10 Areas/Home.md`, gets carried into `iara-template/` and vanishes from your Areas. It does this silently. No conflict warns you, and the folder it lands in is the one this README tells you to delete.

Your root `.obsidian/` moves too, and it was tracked under the old layout. Copy it somewhere outside the vault before you start:

```bash
cp -r .obsidian ../obsidian-backup
```

Then merge in stages:

```bash
git fetch template
git merge template/main --no-commit --no-ff
git checkout HEAD -- "00 Inbox" "10 Areas" "20 Resources" "30 Archive" Daily Projects Templates _attachments
git checkout template/main -- iara-template
git commit
cp -r ../obsidian-backup/. .obsidian/
```

The first checkout keeps every note you wrote. The second puts the example back as it ships. The last line restores your settings, untracked this time. Drop any folder your vault does not have, because `git checkout` fails on a path it cannot find. Do this once and the collision is gone, and every update after it is the two-line merge above.

Then configure Obsidian. Appendix A has the settings, the core plugins, and the folders. Once you have read the example, add `iara-template` to Settings → Files & Links → Excluded files. Deleting it instead works until the day an update touches it, which lands as a conflict on a folder you thought you were rid of.

`iara-template` is a ninth folder at the root, which Appendix A tells you not to add. Excluding it settles that: what Obsidian does not index is not part of the vault.

## What ships with it

`iara-template/` is a worked example, and none of it is yours. `10 Areas` has two dashboards, `Home.md` and `Finances.md`. `Projects/Powder Room.md` is a hub for a project still running, and `30 Archive` holds two that closed, `Kitchen Renovation.md` and `Budget System.md`. `20 Resources` holds what they produced: seven claim-titled permanent notes, the MOC that groups six of them, and the five kinds of reference named in section 7 — an explainer, a literature note, two kept sources, a raw list, and two collections.

Read them for the shapes, then work at the root and leave the example where it is. The paths the handbook names, `Projects/Powder Room.md` and the rest, describe the vault you build. Inside this repository the example copies of them sit under `iara-template/`.
