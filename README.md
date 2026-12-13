<div align="center">
  <h1>Rendu Vérif</h1>
  <p><strong>Evidence-led reviews before you submit.</strong></p>
  <p>Two complementary skills for reviewing code, reports, diagrams, presentations, spreadsheets, and mixed submissions against the evidence.</p>
  <p><code>Codex</code> &nbsp;·&nbsp; <code>ChatGPT</code> &nbsp;·&nbsp; <code>2 skills</code> &nbsp;·&nbsp; <code>no MCP server</code></p>
</div>

![Editorial illustration of a programming assignment review workflow](assets/readme/rendu-verif-workflow.jpg)

---

## What it checks

Rendu Vérif reviews school and university submissions against the instructions, rubric, and sources that are actually available. It separates confirmed defects, verified results, and checks that could not be completed.

| Skill | What it does |
| --- | --- |
| **rendu-verif** | Entry point for any submission. For code, retains official tests, independent checks, execution environments, and verification of the submitted copy. |
| **strict-submission-review** | Checks the rubric, slides, transcript, and final artifact together, including cross-model notation and consistency in diagrams. |

The workflow is simple:

```text
requirements + sources + submission
               ↓
observable criteria → checks → evidence → verdict
```

**Version 1.1.0.** The [evidence grid](skills/strict-submission-review/references/preuves-et-contradictions.md) connects each requirement to its source and its location in the submitted work. It distinguishes mandatory omissions from optional advice. If a required course source cannot be reviewed, the skill blocks a “ready to submit” verdict. The plugin does not send files to an external service, edit the submission, or submit it for you.

## Install in Codex

In a terminal with Codex CLI installed:

```bash
codex plugin marketplace add Gorark/RenduVerif
codex plugin add rendu-verif@rendu-verif
```

The first command adds this repository as a marketplace. The second installs the plugin and both skills. In Codex CLI, you can also open `/plugins`, select the `rendu-verif` marketplace, and install the plugin from the browser.

To update the marketplace later:

```bash
codex plugin marketplace upgrade rendu-verif
```

## Install in ChatGPT

This repository includes a GitHub marketplace catalog that ChatGPT workspaces can import ([official guide](https://help.openai.com/en/articles/20001504-importing-and-syncing-plugin-marketplaces-from-github)). **A workspace administrator must perform this setup.**

1. Open **Admin Console → Plugins → Add → Import marketplace**.
2. Under **Source**, enter `https://github.com/Gorark/RenduVerif`.
3. Leave **Path** blank. Select the `main` branch if a branch field is shown.
4. Import the marketplace and review the result. **Rendu Vérif** will appear in the workspace plugin directory.
5. Members can open its page and select **Install**, subject to their workspace policy.

Importing the repository makes the plugin available in the workspace directory. It does not override administrator settings, account eligibility, or installation policy. ChatGPT syncs updates from the default branch daily.

## What this plugin does not install

Rendu Vérif is a **skills-only plugin**. It adds no MCP server, connected app, API key, or repository access. The files and services available during a review still depend on the permissions already granted to the conversation and platform.

## Repository layout

```text
.agents/plugins/marketplace.json   Marketplace catalog for Codex and ChatGPT
.codex-plugin/plugin.json          Native plugin manifest
plugin.json                        Compatibility metadata
skills/
├── rendu-verif/SKILL.md
└── strict-submission-review/
    ├── SKILL.md
    └── references/preuves-et-contradictions.md
```

## Provenance and privacy

This is a standalone copy of the package. Names and details tied to the private installation have been generalized while preserving the review instructions. The repository contains no course materials, student submissions, conversation history, or local logs.

## License

No license is included yet. A public repository can be viewed and cloned, but that does not automatically grant permission to redistribute or modify its contents.
