# 老板陪练

`boss-coach` 是一个中文工作汇报陪练技能。老板按轮追问问题界定、方案对应、取舍和验证，每轮只问一个问题。陪练结束后，技能根据本次对话给出复盘和可执行建议。

## ChatGPT

- **安装完整插件。** 在有上传权限的工作区管理员控制台打开「插件 → 添加 → 上传插件」，选择 `dist/boss-coach-plugin.zip`。上传后按工作区设置开放安装。[ChatGPT 插件文档](https://help.openai.com/en/articles/20001256-plugins-in-chatgpt)
- **更新已上传的插件。** 打开工作区里的「老板陪练」详情，选择「上传新版本」，提交新版 `dist/boss-coach-plugin.zip`。通过 GitHub 管理的插件随市场同步更新。[ChatGPT 插件文档](https://help.openai.com/en/articles/20001256-plugins-in-chatgpt)
- **导入独立技能。** 如果工作区开放技能上传，在「插件 → 技能 → 添加 → 从电脑上传」选择 `dist/boss-coach-skill.zip`。技能的可用性取决于套餐和工作区设置。[ChatGPT 技能文档](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)
- **通过 GitHub 同步。** 插件提交推送到 GitHub 后，工作区管理员可以从「插件 → 添加 → 导入市场」填入 [BOSS 仓库](https://github.com/wangzaidejianjiaoji/BOSS)，Path 留空。仓库根目录的市场清单会指向插件。[GitHub 市场导入文档](https://help.openai.com/en/articles/20001504-importing-and-syncing-plugin-marketplaces-from-github)

## TRAE

在「设置 → 技能与命令 → 技能 → 创建」选择全局或项目技能，导入 `dist/boss-coach-skill.zip`，然后确认。ZIP 包含技能、框架手册和原文。如果手动安装，复制整个 `boss-coach` 技能目录。选择全局即可跨项目使用。在聊天输入 `/` 并选中 `boss-coach`，也可以用下面的提示触发。[TRAE 技能文档](https://docs.trae.cn/ide_skills)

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
