<img src="docs/corevia/cover.svg" width="100%" alt="Corevia Agents: a wall of specialist roles with one being picked">

Ask a general assistant to review your code and it will be polite. Ask a code reviewer and it will find the bug. This is the library of 147 specialists I choose from.

<sub>Built on [agency-agents](https://github.com/msitarzewski/agency-agents) by its contributors · MIT · part of the [Corevia toolkit](https://github.com/Berkedrms)</sub>

## Pick the right one

| Your situation | Who to ask |
|---|---|
| The system is getting hard to change | [Software Architect](engineering/engineering-software-architect.md) |
| I need a second look at this diff | [Code Reviewer](engineering/engineering-code-reviewer.md) |
| This query takes nine seconds | [Database Optimizer](engineering/engineering-database-optimizer.md) |
| Is this really finished? | [Reality Checker](testing/testing-reality-checker.md) |
| Can everyone use this page? | [Accessibility Auditor](testing/testing-accessibility-auditor.md) |
| There are forty ideas and two weeks | [Sprint Prioritizer](product/product-sprint-prioritizer.md) |
| Management wants one page | [Executive Summary Generator](support/support-executive-summary-generator.md) |
| The numbers need a story | [Analytics Reporter](support/support-analytics-reporter.md) |
| This has to be compliant | [Compliance Auditor](specialized/compliance-auditor.md) |

## Better together

Put them in a row. Let an architect shape the feature, a developer build it and a reviewer who did not write it look for problems. Finish with the Reality Checker, who asks for evidence instead of taking anyone's word for it.

The [strategy](strategy) folder has playbooks for larger teams, and [examples](examples) shows complete runs.

## Install

For Claude Code:

```bash
git clone https://github.com/Berkedrms/corevia-agents.git
cd corevia-agents
bash scripts/install.sh --tool claude-code
```

Then ask by name: *"Use the Reality Checker to test the sign-up flow."*

The same script supports Copilot, Cursor, Gemini CLI, Windsurf, Aider, OpenCode, OpenClaw, Antigravity and Qwen. Some of them need `bash scripts/convert.sh` first. [integrations](integrations) has the steps for each tool.

## The departments

| Department | Agents | Department | Agents |
|---|---|---|---|
| [Marketing](marketing) | 26 | [Testing](testing) | 8 |
| [Specialized](specialized) | 24 | [Paid media](paid-media) | 7 |
| [Engineering](engineering) | 23 | [Project management](project-management) | 6 |
| [Game development](game-development) | 20 | [Spatial computing](spatial-computing) | 6 |
| [Design](design) | 8 | [Support](support) | 6 |
| [Sales](sales) | 8 | [Product](product) | 5 |

## Write your own

An agent is one Markdown file: a name, a description, and how the person works. Copy the closest one, change what does not fit, and keep it next to the others. [CONTRIBUTING.md](CONTRIBUTING.md) shows the structure.

## Credits

Corevia Agents stands on [agency-agents](https://github.com/msitarzewski/agency-agents) by its contributors. The core work is theirs and their license applies: see [LICENSE](LICENSE).

I maintain this edition, including the cover, the guide on this page and its place in the Corevia toolkit.

## Türkçe

Tek bir asistandan her şeyi beklemek yerine işi uzmanına vermek için kullandığım kütüphane: 12 bölümde 147 ajan. En iyi sonuç için sıraya koy: mimar tasarlasın, geliştirici yazsın, başka biri incelesin, "Reality Checker" kanıt istesin.

---

**Corevia toolkit:** [Studio](https://github.com/Berkedrms/corevia-studio) · **Agents** · [Skills](https://github.com/Berkedrms/corevia-skills) · [Library](https://github.com/Berkedrms/corevia-library) · [Dev Team](https://github.com/Berkedrms/corevia-dev-team) · [Code Kit](https://github.com/Berkedrms/corevia-code-kit) · [Game Studio](https://github.com/Berkedrms/corevia-game-studio) · [Godot](https://github.com/Berkedrms/corevia-godot) · [Image Lab](https://github.com/Berkedrms/corevia-image-lab) · [Office 3D](https://github.com/Berkedrms/corevia-office-3d) · [Screen](https://github.com/Berkedrms/corevia-screen)

Made by [Berke Durmuş](https://github.com/Berkedrms) in İstanbul · [LinkedIn](https://www.linkedin.com/in/berke-durmus)
