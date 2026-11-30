# 给安装此 Skill 的 Agent

技能名为 `clarify-requirements`，本仓库根目录的 `SKILL.md` 是完整技能，不需要运行任何仓库脚本。`clarify-requirements-prompt.txt` 是供人直接粘贴的替代版本，不必安装两份。

1. 阅读当前客户端提供的 Skill 安装说明，优先使用它的原生导入能力。
2. 支持导入 ZIP 时，使用 `clarify-requirements-v1.zip`；解压后根目录为 `SKILL.md`。
3. 支持文件目录安装时，将根目录 `SKILL.md` 放入该客户端确认支持的 `clarify-requirements` 技能目录。Codex 项目安装可用 `.agents/skills/clarify-requirements/SKILL.md`；其他客户端不要猜安装目录。
4. 安装前检查已有同名技能，若内容不同保留原文件并报告冲突。仅在用户选定的当前客户端安装，不顺带改动其他软件。
5. 按客户端要求重新加载或新建会话，确认识别名称并调用一次。没有看到实际识别或回复，不要报告“安装成功”。

若当前客户端无法访问 GitHub、导入文件或写入技能目录，说明具体受阻步骤，并引导用户通过原生界面导入，或使用纯文字版。不要把暂时读取网页或只在当前对话采用规则说成永久安装。
