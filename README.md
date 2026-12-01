# Iara

Iara (Inbox, Areas, Resources, Archive) is PARA in an Obsidian vault, with a pocket notebook for capture and [Super Productivity](https://github.com/johannesjo/super-productivity) for recurring chores.

This repository is the empty vault: the folders, three templates, and [Iara Handbook.md](Iara%20Handbook.md). Read the handbook. It is short.

## Getting started

One working directory with two remotes: this repository as a read-only source of updates, and your own private repository for your notes.

```bash
git clone https://github.com/ajsentis/iara.git iara-vault
```

```bash
cd iara-vault
```

```bash
git remote rename origin template
```

```bash
git remote set-url --push template no-push-the-template-is-read-only
```

```bash
gh repo create iara-vault --private --source=. --remote=origin --push
```

Open the folder as a vault in Obsidian and apply the settings in the handbook's Appendix. Your `.obsidian/` folder is not versioned.

To pull in handbook updates:

```bash
git fetch template && git merge template/main
```

## Moving a 1.x vault to 2.0

Version 2.0 renumbers the folders, drops daily notes, and removes `iara-template/`. Merge first, then move notes inside Obsidian so links update:

1. `Projects/<Name>.md` to `10 Projects/<Name>/<Name>.md`, for active projects.
2. Everything in `10 Areas/` to `20 Areas/`.
3. Everything in `20 Resources/` to `30 Resources/`.
4. Everything in `30 Archive/` to `40 Archive/`.
5. `Daily/`: move anything worth keeping to `00 Inbox`, delete the rest, then delete the folder.
6. `Templates/`: delete `Daily`, `Permanent Note`, `Project Hub`, and `Area Dashboard`.
7. Delete the empty old folders. Change the settings listed in the handbook's Appendix.

The old frontmatter fields (`status`, `sp-project`, `external`, `created`) are harmless. Delete them when you next edit a note.
