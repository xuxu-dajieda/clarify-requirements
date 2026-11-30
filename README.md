# 帮我问清楚需求

想做个网页、课件或工作台，却说不清要什么？让 AI 一次问一个关键问题，问到能做第一版，就整理成可以交给制作方的需求。

答不上来可以说“不知道”，选项都不喜欢可以说“都不合适”。具体风格可以等看到样稿再决定。

## 安装

仓库地址：https://github.com/xuxu-dajieda/clarify-requirements

在支持从 GitHub 安装 Skill 的 Agent 中，复制发送：

> 请从 https://github.com/xuxu-dajieda/clarify-requirements 安装 clarify-requirements Skill。先阅读仓库的 INSTALL.md，按当前工具支持的方式安装，完成后确认能识别该 Skill。

如果当前工具不能通过仓库链接安装，请下载 [技能安装包](clarify-requirements-v1.zip)，在工具的技能管理中导入。不要把整个仓库的源码 ZIP 当成技能导入包。

- **WorkBuddy**：可在“专家·技能·连接器 → 技能 → 添加技能 → 上传技能”导入安装包。官方文档的对话安装指的是技能市场，不保证任意 GitHub 地址都能直接安装。
- **豆包工作**：使用当前版本提供的自定义技能导入入口；安装包的根目录就是 SKILL.md。还没有完成该客户端的实际导入验证，暂不承诺链接自动安装。
- **Codex**：支持项目 Skill 安装；临时项目安装和独立会话调用已验证。
- **其他支持 SKILL.md 的 Agent**：按该工具的技能安装方式导入；尚未逐个实测。

## 使用

安装后，新开聊天，发送：

> 用“追问需求”帮我问清楚：我想做个班级活动网页，让家长看完能报名，但我不知道要哪些功能，也说不清想要什么风格。

Codex 中也可以使用 `$clarify-requirements` 调用。

## 不安装也能用

打开 [纯文字版](clarify-requirements-prompt.txt)，复制全文到一个新聊天，再写一句自己想做什么。它适用于可以遵循文字指令的聊天工具；这不等于安装了 Skill。

## 已验证范围

原版在独立 Codex 会话成功识别及调用；纯文字版完成四轮真实对话，覆盖“不知道”和“都不合适”，并将最终需求原样交给另一个干净 AI 会话，成功做出本地网页第一版。尚未完成豆包工作、WorkBuddy 的客户端导入及实际调用验证。

本技能只有文字规则，没有脚本、账号登录或外部接口要求。

## 安装依据

- [WorkBuddy 官方技能说明](https://www.codebuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Skills-Market)
- [豆包官方技能接入指南](https://open.doubao.com/document/doubao-developer-guide/skill-integration-guide)
