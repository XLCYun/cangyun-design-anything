# Cangyun Design Anything

Cangyun Design Anything 是面向 Codex 和 Claude Code 的设计 skill，适用于尚未确定具体方案的 PPT、网页 UI 和论文插图任务。它先梳理需求和页面内容，结合参考资料确定风格并生成设计图，再按目标格式重建交付物，最后用截图对照设计图检查效果。

## 示例图集

图集展示社区用这个 skill 做出的示例，分为 PPT、网页 UI 和论文插图三类。可以按类别浏览，也可以按关键词搜索。

[浏览示例图集](https://xlcyun.github.io/cangyun-design-anything-examples/) · [投稿示例](https://github.com/XLCYun/cangyun-design-anything-examples/issues/new?template=style-example.yml)

[![论文插图类别的前两行示例](docs/images/examples-gallery.webp)](https://xlcyun.github.io/cangyun-design-anything-examples/?category=paper)

## 从这里开始

使用这个 skill 需要图片生成能力。安装后，可以在 Codex 中用 `$cangyun-design-anything` 指定这个 skill，在 Claude Code 中用 `/cangyun-design-anything` 调用。说明任务用途、已有内容和交付格式，有参考图或示例链接也可以一起提供。

> 把下面这段方法说明画成论文插图，参考这张图的配色，交付可编辑的 SVG。

## 仓库结构

```text
cangyun-design-anything/
├── SKILL.md                  # 适用场景、设计流程和交付校验
├── agents/openai.yaml        # Codex 的展示名称和简介
├── references/               # 设计参考资料目录，目前为空
├── scripts/                  # 辅助脚本
│   └── search_examples.py    # 按类别和关键词检索线上风格示例
├── assets/                   # 模板和图片素材目录
├── README.md                 # 使用和安装说明
└── .gitignore                # Git 忽略规则
```

## 兼容方式

Codex 和 Claude Code 共用同一份 `SKILL.md`。文件使用两种工具都支持的 `name`、`description` 字段和 Markdown 正文。

安装位置参考 [Codex 官方文档](https://learn.chatgpt.com/docs/customization/overview#skills)和 [Claude Code 官方文档](https://code.claude.com/docs/en/skills)：

| 工具 | 个人安装目录 | 项目安装目录 |
| --- | --- | --- |
| Codex | `~/.agents/skills/cangyun-design-anything/` | `.agents/skills/cangyun-design-anything/` |
| Claude Code | `~/.claude/skills/cangyun-design-anything/` | `.claude/skills/cangyun-design-anything/` |

## 本地安装

在 macOS 或 Linux 上，可以把仓库链接到两个工具的个人 skill 目录。确认 `skill_repo` 指向你的仓库路径，再运行下面的命令。命令只在目标路径不存在时创建链接。

```sh
skill_repo="$HOME/projects/skill-repos/cangyun-design-anything"
for skill_root in "$HOME/.agents/skills" "$HOME/.claude/skills"; do
  mkdir -p "$skill_root"
  skill_target="$skill_root/cangyun-design-anything"
  if [ ! -e "$skill_target" ] && [ ! -L "$skill_target" ]; then
    ln -s "$skill_repo" "$skill_target"
  fi
done
```

也可以把整个 skill 目录复制到所选安装位置。安装后，在对应工具的新会话中确认该 skill 已被发现，并用真实任务验证流程与交付物。
