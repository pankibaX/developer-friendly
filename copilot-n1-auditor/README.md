# N-1 Compliance Auditor: GitHub Copilot Custom Agent

## Contents
```
copilot-n1-auditor/
├── agents/
│   └── n1-compliance-auditor.agent.md          # The custom agent (workflow, checks, report format)
└── skills/
    └── n1-upgrade-breakers/
        ├── SKILL.md                            # Tells Copilot when and how to apply the catalogue
        └── references/
            └── upgrade-breaker-catalogue.md    # 104 upgrade-breaker rules (Java, Spring, Angular)
```

The rule catalogue is kept in a skill because GitHub Copilot limits a custom agent's prompt to 30,000 characters. The agent loads the skill before every Upgrade Breaker Scan.

## Install

This agent audits **other** repositories (it clones them or opens a local clone), so install it at **user level**. That way it is available in every VS Code workspace.

| What | Copy to (user level, recommended) | Or (repository level) |
|---|---|---|
| Agent | `~/.copilot/agents/n1-compliance-auditor.agent.md` | `<repo>/.github/agents/` |
| Skill | `~/.copilot/skills/n1-upgrade-breakers/` (whole folder) | `<repo>/.github/skills/n1-upgrade-breakers/` |

For org-wide sharing, put the agent in the organization's `.github` or `.github-private` repository under `agents/`. The skill still has to be installed where Copilot discovers skills: user or repo level.

## Prerequisites
- VS Code with GitHub Copilot Chat, in **Agent** mode.
- **Agent Skills enabled** in VS Code, so the `n1-upgrade-breakers` skill can be loaded.
- **Tools the agent uses:**
  - the terminal: `git`, `mvn`, `npm`, `npx`
  - file read, edit and search
  - web fetch (live baseline lookup and release notes)
  - your **TWG** skill / Jira tool
- **Network access** to:
  - `repo1.maven.org` (or your internal Maven mirror)
  - `endoflife.date`, `spring.io`, `start.spring.io`
  - `nodejs.org`, `registry.npmjs.org`, `angular.dev`
  - `docs.oracle.com`, `github.com`
  - your Git host and your Jira instance
- **Git credentials** for cloning the repos to be audited.

## Use
1. Open Copilot Chat in VS Code and select **N-1 Compliance Auditor** from the agent picker.
2. Say, for example: *"Audit this service"* or *"Audit JIRA-1234"*.
3. The agent will:
   - ask for the input: remote repo + milestone branch, Jira ticket, or local clone
   - ask for the working branch name
   - ask whether you have the N-1 baseline or it should search, then ask you to confirm the baseline
   - produce the audit report
   - ask for approval before changing anything on the working branch

## Maintaining it
- **Workflow or policy changes:** edit `n1-compliance-auditor.agent.md`, keeping its body under 30,000 characters.
- **New upgrade-breaker rules** (for example, from `NEW-n` findings): add them to `references/upgrade-breaker-catalogue.md` in the same table format, with a new ID. Keep this folder under version control and review changes through PRs.
- **TWG:** the agent refers to the Jira skill as **TWG**. If your skill or tool has a different name, update the *Option 2: Jira Ticket* section.
