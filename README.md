<div align="center">

<img src="assets/icon.png" width="96" alt="OniScholar">

# OniScholar Skills

**Let AI agents work with your OniScholar library**

[**Get OniScholar**](https://onischolar.com/desktop) · [Install](#install) · [Share your workflow](#share-your-workflow)

**English** · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-Hant.md)

<br>

<img src="assets/banner.png" alt="Send your agent one line and it installs the onischolar Skill" width="100%">

</div>

<br>

Let AI agents work with your OniScholar library: search it, read full text, write notes back, organize collections, build bibliographies, and cite and typeset manuscripts. Works with Codex, Claude Code, WorkBuddy, Doubao, DeepSeek Harness and other agents that support Skills.

## Install

Send your agent this line and it installs the Skill itself:

```
Install the onischolar Skill from https://onischolar.com/skills/onischolar/install.md
```

Or run the `oni` command line that ships with OniScholar Desktop:

```bash
oni setup claude   # Claude Code
oni setup codex    # Codex
oni setup codex --target <agent skills folder>/onischolar   # any other agent
```

Keep OniScholar Desktop open while the agent works. New to OniScholar? [Download it first](https://onischolar.com/desktop).

## Things to ask

- "Find the papers in my library on attention and sustained reading, sorted by year"
- "Read these three papers in full and compare them in a table, with page numbers for every claim"
- "Add this DOI to my library and put it in the Thesis collection"
- "Build the reference list for this chapter in APA 7 and paste it into Word"
- "Check my manuscript for citations without a source, then typeset it to PDF"

## Contents

| Folder | Contents |
|---|---|
| [`onischolar`](onischolar) | The official onischolar Skill: [`SKILL.md`](onischolar/SKILL.md) and references |

References: [Setup](onischolar/references/setup.md) · [Command line](onischolar/references/cli.md) · [Workflows](onischolar/references/workflows.md) · [Citations](onischolar/references/citations.md) · [Manuscripts](onischolar/references/manuscripts.md) · [Account and limits](onischolar/references/account-and-limits.md) · [Troubleshooting](onischolar/references/troubleshooting.md)

## Share your workflow

Share a Skill of your own, such as "turn this week's new papers into a reading list" or "find sources for each reviewer comment":

1. Add a folder with a `SKILL.md`. Its `description` says when to use it; the body names the `oni` commands it relies on.
2. Open a pull request.
3. Once merged, list it in [`community-skills.json`](https://github.com/onischolar/onischolar/blob/main/community-skills.json) in [onischolar/onischolar](https://github.com/onischolar/onischolar).

Suggestions for the official Skill are welcome as an [issue](https://github.com/onischolar/onischolar/issues/new/choose) or pull request.

## Cite

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25514872.svg)](https://doi.org/10.5281/zenodo.25514872)

To cite the onischolar Skill in a paper or report:

> OniScholar. (2026). *OniScholar Skill: reference management, rebuilt for AI agents* [Computer software]. Zenodo. https://doi.org/10.5281/zenodo.25514872

Licensed under MIT.
