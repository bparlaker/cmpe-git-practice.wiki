# Welcome to the cmpe-git-practice Wiki 👋

This wiki collects my notes on **Git version management** and on how this repository organises its work with **issues** and **labels**.

## About me
I'm **Berker Parlaker** — see the [README](https://github.com/bparlaker/cmpe-git-practice#readme) for a short introduction. What I like most about Git: every change is recorded, attributed, explained and reversible.

## 🎨 Term project: Local Art Archive
A website for sharing and discovering **local and traditional art** (ebru, çini, kilim, miniature, local artists…).

| Page | Contents |
|---|---|
| [[Project Overview]] | The idea, users, a sample scenario, scope |
| [[Requirements]] | Functional & non-functional requirements (MoSCoW) and first data model |
| [[Resources and Plan]] | People, time, tools, milestones, risks |

## Git notes

| Page | What you'll learn |
|---|---|
| [[Git Internals]] | What a commit *really* is — blobs, trees, SHA-1 hashes and the commit graph |
| [[Branching and Merging]] | Branches as cheap pointers, fast-forward vs. merge commits, resolving conflicts |
| [[Undoing Changes]] | `restore`, `reset`, `revert`, `reflog` — which one, when |
| [[Rebase and Clean History]] | `rebase`, interactive rebase, `cherry-pick`, `bisect` |
| [[Issue Labels]] | The label taxonomy used here and the research behind it |
| [[Writing Good Issues]] | Template and checklist for well-formed issues |

## Quick start

```bash
git clone https://github.com/bparlaker/cmpe-git-practice.git
cd cmpe-git-practice
git log --oneline --graph --all
```

> The wiki itself is a Git repository! Clone it with
> `git clone https://github.com/bparlaker/cmpe-git-practice.wiki.git`
