# eggy-skills

个人 Agent 技能库。按需安装单个技能，保留目录内的脚本、参考资料和模板。Minis 的默认安装位置为 `/var/minis/skills/<name>/`。运行脚本前请核对依赖、路径和权限。

## 技能索引

### 机器人与嵌入式

- [firefly-board](skills/firefly-board/SKILL.md) — Firefly主板运维与调试
- [ros](skills/ros/SKILL.md) — ROS开发与故障排查
- [stm32-embedded](skills/stm32-embedded/SKILL.md) — STM32驱动与调试

### 界面设计

- [orion-design](skills/orion-design/SKILL.md) — 跨平台界面设计
- [generative-ui-minis](skills/generative-ui-minis/SKILL.md) — 生成交互界面

### 知识与发布

- [obsidian-knowledge-manager](skills/obsidian-knowledge-manager/SKILL.md) — Obsidian知识库管理
- [csdn-publisher-helper](skills/csdn-publisher-helper/SKILL.md) — CSDN文章与发布辅助
- [zhihu-draft-helper](skills/zhihu-draft-helper/SKILL.md) — 知乎草稿（需另装工具）

### 开发与自动化

- [github-sync-helper](skills/github-sync-helper/SKILL.md) — Git与GitHub操作
- [production-agent-public](skills/production-agent-public/SKILL.md) — 生产环境开发流程
- [self-improving-agent](skills/self-improving-agent/SKILL.md) — 错误与经验记录

### 技能管理

- [find-skills](skills/find-skills/SKILL.md) — 检索技能
- [skill-creator](skills/skill-creator/SKILL.md) — 编写技能
- [example-skill](skills/example-skill/SKILL.md) — 示例模板

## 来源与依赖

- `firefly-board`、`orion-design` 来自本仓库，其余 12 项整理自 [my_mini_skills 固定版本](https://github.com/liueggy/my_mini_skills/tree/15c82fafd27f5a9cae66c4e2f789fc1ea6ec9f4e)。未迁入旧分析报告、备份或个人运行记录。各项保留原作者权利。
- `zhihu-draft-helper` 需另备 `zhihu_draft_tool.py` 和 `zhihu_draft_tool_wrapper.sh`，并设置 `ZHIHU_TOOL_DIR` 指向所在目录；源仓库不含这两个工具。
- DOCX 与 PDF 技能受专有许可限制，不在此分发。请在 [Anthropic 官方仓库](https://github.com/anthropics/skills) 查看使用条件。

## 新增技能约定

1. 在 `skills/` 下创建新目录，例如：`skills/my-skill/`。
2. 在目录内创建 `SKILL.md`。
3. `SKILL.md` 必须包含 YAML frontmatter，至少包括：

```yaml
---
name: my-skill
description: 这个技能适用于什么场景、什么时候应该触发。
---
```

4. 如果技能需要脚本、参考资料或资源文件，按需添加：

```text
skills/my-skill/scripts/
skills/my-skill/references/
skills/my-skill/assets/
```

5. 提交前检查不要包含敏感信息。

## 安全约定

不要提交任何敏感信息，包括但不限于：

- API Key / Token
- SSH 私钥
- 明文密码
- 机场/代理订阅 URL
- 代理节点配置和凭据
- Cookie / Session / OAuth 凭据

`firefly-board` 技能只记录板子的连接方式、环境信息和开发流程；不会提交明文密码、订阅链接、代理凭据或私钥内容。
