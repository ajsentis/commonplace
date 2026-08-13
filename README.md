# Iara

A personal knowledge system. A pocket notebook captures, Super Productivity holds anything actionable, and this Obsidian vault holds reasoning and reference.

The whole rulebook:

1. One destination per captured item.
2. Links point outward. This vault references SP projects and external URLs.
3. Reasoning lives in the vault.
4. If the text dies with the task, it is not a permanent note.
5. A permanent note gets at least one link to an existing note before you close it.
6. Never transcribe a backlog.
7. Resources stays flat. Structure comes from links rather than folders.
8. The weekly review happens even when the week was thin.
9. Change Iara at most once a month, and write down why.

Everything else is procedure, and it is in [Iara Handbook.md](Iara%20Handbook.md), currently version 1.0.

## Getting started

Version the vault. Section 14 of the handbook asks for it, and git gives you the history and the backup.

The setup is one working directory with two remotes: this repository as a read-only source of method updates, and your own private repository for your notes.

```bash
git clone git@github.com:ajsentis/iara.git iara-vault
cd iara-vault

git remote rename origin template
git remote set-url --push template no-push-the-template-is-read-only
```

This repository is public, so `https://github.com/ajsentis/iara.git` also works if you have no SSH key on this machine.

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

The vault ships with a worked example, and none of it is yours. `10 Areas/Home.md` is an Area dashboard. `Projects/Powder Room.md` is a hub for a project still running, and `30 Archive/Kitchen Renovation.md` is the same thing after close-out. `20 Resources` holds what those projects produced: six claim-titled permanent notes, the MOC that groups them, and one of each kind of reference — an explainer, a literature note, kept sources, a raw list, and a collection. Read them for the shapes, then delete the lot and capture your own (section 7).

When the method changes, pull it in:

```bash
git fetch template
git merge template/main
```

A conflict in `Iara Handbook.md` means you edited your copy of a rule that also moved upstream. That is what the merge is for: you see the change before you accept it.

Then configure Obsidian. Appendix A has the settings, the core plugins, and the folders.
