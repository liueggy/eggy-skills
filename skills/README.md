# 技能索引

### 机器人与嵌入式

- [firefly-board](firefly-board/SKILL.md) — Firefly主板运维与调试
- [ros](ros/SKILL.md) — ROS开发与故障排查
- [stm32-embedded](stm32-embedded/SKILL.md) — STM32驱动与调试

### 界面设计

- [orion-design](orion-design/SKILL.md) — 跨平台界面设计
- [generative-ui-minis](generative-ui-minis/SKILL.md) — 生成交互界面

### 知识与发布

- [obsidian-knowledge-manager](obsidian-knowledge-manager/SKILL.md) — Obsidian知识库管理
- [csdn-publisher-helper](csdn-publisher-helper/SKILL.md) — CSDN文章与发布辅助
- [zhihu-draft-helper](zhihu-draft-helper/SKILL.md) — 知乎草稿（需另装工具）

### 开发与自动化

- [github-sync-helper](github-sync-helper/SKILL.md) — Git与GitHub操作
- [production-agent-public](production-agent-public/SKILL.md) — 生产环境开发流程
- [self-improving-agent](self-improving-agent/SKILL.md) — 错误与经验记录

### 技能管理

- [find-skills](find-skills/SKILL.md) — 检索技能
- [skill-creator](skill-creator/SKILL.md) — 编写技能
- [example-skill](example-skill/SKILL.md) — 示例模板

## 来源与依赖

- `firefly-board`、`orion-design` 来自本仓库，其余 12 项整理自 [my_mini_skills 固定版本](https://github.com/liueggy/my_mini_skills/tree/15c82fafd27f5a9cae66c4e2f789fc1ea6ec9f4e)。未迁入旧分析报告、备份或个人运行记录。各项保留原作者权利。
- `zhihu-draft-helper` 需另备 `zhihu_draft_tool.py` 和 `zhihu_draft_tool_wrapper.sh`，并设置 `ZHIHU_TOOL_DIR` 指向所在目录；源仓库不含这两个工具。
- DOCX 与 PDF 技能受专有许可限制，不在此分发。请在 [Anthropic 官方仓库](https://github.com/anthropics/skills) 查看使用条件。

## 新增技能约定

1. 在 `skills/<skill-name>/` 下创建新的技能目录。
2. 添加 `SKILL.md`，并在 YAML frontmatter 中至少写明 `name` 和 `description`。
3. 仅在确有需要时添加附加资源：
   - `scripts/`
   - `references/`
   - `assets/`
4. 提交前确认没有包含密码、Token、私钥、订阅链接、Cookie 等敏感信息。
