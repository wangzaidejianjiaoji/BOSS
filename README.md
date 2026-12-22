# 老板陪练

简体中文 | [English](README.en.md)

`boss-coach` 是一个中文工作汇报陪练技能。老板按轮追问问题界定、方案对应、取舍和验证，每轮只问一个问题。陪练结束后，技能根据本次对话给出复盘和可执行建议。

## Codex

把下面这句话发给能运行终端命令、能访问 GitHub 的 Codex 即可。无需提供聊天记录。

> 请检查是否已安装老板陪练。若未安装，请用 Codex CLI 执行 `codex plugin marketplace add wangzaidejianjiaoji/BOSS` 添加插件市场（已有同源市场则跳过），再执行 `codex plugin add boss-coach@boss-plugins`。请核对安装结果并告诉我如何开始陪练。若同名市场来源不同，请先提醒我。

也可以在装有 Git 和支持 `codex plugin` 的 Codex CLI 的电脑上，首次安装时依次运行以下命令。

```sh
codex plugin marketplace add wangzaidejianjiaoji/BOSS
codex plugin add boss-coach@boss-plugins
```

安装后新开对话，选择 `boss-coach`，发送“开启老板陪练。我想给客服组做一个告警看板。”如果无法访问 GitHub，可从其他电脑复制完整仓库（含隐藏目录 `.agents`），将第一条命令中的仓库名换成本地仓库的绝对路径。保留该目录供后续更新。

## ChatGPT

如需上传 ZIP，请先按[从仓库打包](#从仓库打包)生成插件包或技能包。

- **安装完整插件。** 在有上传权限的工作区管理员控制台打开「插件 → 添加 → 上传插件」，选择 `dist/boss-coach-plugin.zip`。上传后按工作区设置开放安装。[ChatGPT 插件文档](https://help.openai.com/en/articles/20001256-plugins-in-chatgpt)
- **更新已上传的插件。** 打开工作区里的「老板陪练」详情，选择「上传新版本」，提交新版 `dist/boss-coach-plugin.zip`。通过 GitHub 管理的插件随市场同步更新。[ChatGPT 插件文档](https://help.openai.com/en/articles/20001256-plugins-in-chatgpt)
- **导入独立技能。** 如果工作区开放技能上传，在「插件 → 技能 → 添加 → 从电脑上传」选择 `dist/boss-coach-skill.zip`。技能的可用性取决于套餐和工作区设置。[ChatGPT 技能文档](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)
- **通过 GitHub 同步。** 插件提交推送到 GitHub 后，工作区管理员可以从「插件 → 添加 → 导入市场」填入 [BOSS 仓库](https://github.com/wangzaidejianjiaoji/BOSS)，Path 留空。仓库根目录的市场清单会指向插件。[GitHub 市场导入文档](https://help.openai.com/en/articles/20001504-importing-and-syncing-plugin-marketplaces-from-github)

## TRAE

先按[从仓库打包](#从仓库打包)生成技能包。在「设置 → 技能与命令 → 技能 → 创建」选择全局或项目技能，导入 `dist/boss-coach-skill.zip`，然后确认。ZIP 包含技能、框架手册和原文。如果手动安装，复制整个 `boss-coach` 技能目录。选择全局即可跨项目使用。在聊天输入 `/` 并选中 `boss-coach`，也可以用下面的提示触发。[TRAE 技能文档](https://docs.trae.cn/ide_skills)

## 开始一次陪练

> 开启老板陪练。我想给客服组做一个告警看板。

预期首轮回复是“客服组现在遇到了什么问题？”接下来每次回答一个问题，由老板继续追问。

说“汇报完了，帮我复盘”即可结束质询并获得反馈。老板作出最终表态时也会自动复盘。复盘会指出哪些回答足以支撑判断、哪项最需要补证，以及下一步怎么验证。只想退出时，可以说“结束，不用复盘”。

[汇报与复盘框架手册](plugins/boss-coach/skills/boss-coach/references/frameworks.md)提供模型选择和使用方法。[100 项思维框架目录](plugins/boss-coach/skills/boss-coach/references/frameworks-catalog.md)可按名称和序号查构成要素。两份附件原文也随技能打包，可从手册打开。每次复盘会注明所用模型和用途，也可以直接问“老板陪练有哪些思维模型？”或“看一下框架原文”。

## 从仓库打包

在已提交源码的仓库根目录运行。修改技能或插件后先提交，再重新生成 ZIP。

```powershell
New-Item -ItemType Directory -Force dist | Out-Null
git archive --format=zip --output=dist/boss-coach-plugin.zip HEAD:plugins/boss-coach
git archive --format=zip --output=dist/boss-coach-skill.zip HEAD:plugins/boss-coach/skills boss-coach
```
