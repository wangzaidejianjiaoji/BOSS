# Boss Coach

[简体中文](README.md) | English

Practice a work briefing in Chinese before you meet your manager. Boss Coach asks one question at a time to find out what problem you’re solving, why your proposal fits, what trade-offs you’ve considered, and how you’ll measure success. At the end, it reviews your answers and suggests what to improve.

## Codex

Paste this request into Codex if it can run terminal commands and reach GitHub. You don’t need to share any previous conversations.

> Please check whether Boss Coach is installed. If it’s missing, run `codex plugin marketplace add wangzaidejianjiaoji/BOSS` and then `codex plugin add boss-coach@boss-plugins`. Skip the first command if the same source is already configured. If the marketplace name points to a different source, ask me before proceeding. Verify the installation and show me how to start a session.

For manual installation, use Git and a version of the Codex CLI that supports `codex plugin`. Run these commands in order.

```sh
codex plugin marketplace add wangzaidejianjiaoji/BOSS
codex plugin add boss-coach@boss-plugins
```

Open a new conversation, select `boss-coach`, and try the [sample briefing](#practice-a-briefing).

If GitHub is unavailable, copy the full repository, including the hidden `.agents` directory. Replace `wangzaidejianjiaoji/BOSS` in the first command with the absolute path to that copy. Keep the directory for future updates.

## ChatGPT

For uploads, [build the ZIP files](#build-the-zip-files) first.

- **Install the plugin.** Workspace admins with upload permission can open Plugins → Add → Upload plugin, select `dist/boss-coach-plugin.zip`, and make it available to workspace members. [ChatGPT plugins](https://help.openai.com/en/articles/20001256-plugins-in-chatgpt)
- **Update an upload.** Open the Boss Coach (老板陪练) details, choose Upload new version, and select the rebuilt plugin ZIP.
- **Install the skill alone.** If your plan and workspace allow uploads, open Plugins → Skills → Add → Upload from computer and select `dist/boss-coach-skill.zip`. [ChatGPT skills](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)
- **Sync from GitHub.** Workspace admins can open Plugins → Add → Import marketplace, enter the [BOSS repository URL](https://github.com/wangzaidejianjiaoji/BOSS), and leave Path blank. The marketplace manifest at the repository root points to the plugin. Updates arrive through marketplace sync. [GitHub marketplace imports](https://help.openai.com/en/articles/20001504-importing-and-syncing-plugin-marketplaces-from-github)

## TRAE

[Build the skill ZIP](#build-the-zip-files). In Settings → Skills & Commands → Skills → Create, choose global or project scope and import `dist/boss-coach-skill.zip`. Global skills are available across projects. For manual installation, copy the entire `plugins/boss-coach/skills/boss-coach` directory to include the handbook and source notes. Type `/` in chat and select `boss-coach`. [TRAE skills documentation in Chinese](https://docs.trae.cn/ide_skills)

## Practice a briefing

Copy this Chinese prompt to propose an alert dashboard for the customer support team.

> 开启老板陪练。我想给客服组做一个告警看板。

Expect a question like “客服组现在遇到了什么问题？” (“What problem is the support team facing right now?”). Answer one question at a time.

- Say **汇报完了，帮我复盘** (“I’m finished. Please review my briefing.”) to get feedback. The review also starts automatically when the manager makes a final decision.
- Say **结束，不用复盘** (“End without a review.”) to exit.

The review highlights which answers support a decision, the biggest gap in the evidence, and how to check it. It names the frameworks used and explains why. The Chinese [handbook](plugins/boss-coach/skills/boss-coach/references/frameworks.md) links to both source documents. Browse the [catalog of 100 frameworks](plugins/boss-coach/skills/boss-coach/references/frameworks-catalog.md) by name or number, or ask “老板陪练有哪些思维模型？” to see available models.

## Build the ZIP files

Run these PowerShell commands at the repository root. Both archives use the latest commit, so commit any plugin or skill changes before rebuilding.

```powershell
New-Item -ItemType Directory -Force dist | Out-Null
git archive --format=zip --output=dist/boss-coach-plugin.zip HEAD:plugins/boss-coach
git archive --format=zip --output=dist/boss-coach-skill.zip HEAD:plugins/boss-coach/skills boss-coach
```
