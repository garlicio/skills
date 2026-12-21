# Garlic's Agent Skills

公开可复用的 Agent Skills，适用于 Grok Bot、Codex、Claude Code 等支持 `SKILL.md` 规范的 AI 助手。

## 包含的 Skills

| 目录 | 名称 | 说明 |
| --- | --- | --- |
| `grilling/` | Grilling 追问规划 | 通过分轮、结构化追问把想法、产品方向、业务决策或项目规划问透、查漏补缺，直到双方达成一致。 |
| `ffmpeg-skill/` | ffmpeg-skill (v4.39.0) | 本地 FFmpeg 音视频处理完整技能包（含 `SKILL.md`、`scripts/`、`references/`、`templates/`、`docs/` 与 MIT `LICENSE`），支持剪辑、拼接、重构画面、字幕、响度标准化与多平台导出。 |

## 使用方式

### 直接下载 / 克隆

```bash
git clone https://github.com/garlicio/skills.git
```

将对应目录复制到你的 AI 助手的 skills 目录即可使用。

### `ffmpeg-skill` 环境要求

- 本地需安装 **FFmpeg 6.1+**（推荐 7.1+）和 **Python 3.10+**（仅依赖标准库，无需云端服务）。
- 本仓库已内置完整脚本与文档（来自 MIT 开源项目 `ffmpeg-skill`）；也可以随时在本地运行以下命令安装或更新官方最新版：

```bash
npx ffmpeg-skill
```
