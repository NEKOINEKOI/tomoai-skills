<div align="center">

# TOMOAI Skills

<!-- TOMOAI:LANG:BEGIN -->
[中文](README.md) · **English**
<!-- TOMOAI:LANG:END -->

#### A collection of AI skills I use every day for content creation

[![License](https://img.shields.io/badge/License-CC%20BY--NC%204.0-16A34A.svg?style=flat-square)](./LICENSE)
[![Skills](https://img.shields.io/badge/Skills-2-10B981?style=for-the-badge)](#skills)

![Claude Code](https://img.shields.io/badge/Claude_Code-Skill-D97706?style=flat-square&logo=anthropic&logoColor=white)
![Codex](https://img.shields.io/badge/Codex-Skill-10B981?style=flat-square&logo=openai&logoColor=white)
![WorkBuddy](https://img.shields.io/badge/WorkBuddy-Skill-3B82F6?style=flat-square)
![Cursor](https://img.shields.io/badge/Cursor-Skill-9B59B6?style=flat-square)

</div>

Every skill here was built, run and iterated on by me — not a prompt dashed off after reading an article. Each one was validated in real work before being open-sourced.

Each Skill in this repo is a structured instruction set an agent can load directly, following an open standard. 40+ agents that support the standard can install them, including Claude Code, Codex, WorkBuddy and Cursor.

If your agent does not support Skills, download the full `SKILL.md` from the relevant directory and use it as a project rules file (or paste it into the conversation) — the result is the same.

---

## Skills

| Name | In one line | Link |
|---|---|---|
| [**tomoai-aiheadline**](./skills/tomoai-aiheadline) | Viral title generator for WeChat Official Accounts: a strict 10-step pipeline and a two-school model distilled from 9000+ real viral titles | [View](./skills/tomoai-aiheadline/SKILL.md) |
| [**tomoai-subtitle-extract**](./skills/tomoai-subtitle-extract) | Video subtitle extraction plus Chinese "localized rewriting" (not translation): faster-whisper transcription + nine rewriting rules + single-line subtitle layout | [View](./skills/tomoai-subtitle-extract/SKILL.md) |

> More directions will be added: video directing, product videos, AIGC detection, removing AI phrasing from Chinese, and others.

---

## Installation

### Option 1: Ask a Skill-capable agent

```text
Install this skill for me: https://github.com/NEKOINEKOI/tomoai-skills/tree/main/skills/tomoai-aiheadline
```

```text
Install this skill for me: https://github.com/NEKOINEKOI/tomoai-skills/tree/main/skills/tomoai-subtitle-extract
```

The agent clones it into the right directory; you do not need to handle paths.

### Option 2: Copy manually

Download `SKILL.md` from the skill directory (plus the `references/` and `examples/` it uses) and place it in your agent's skills directory.

---

## About

I'm TOMOAI, an AI content creator writing the WeChat Official Account "智井AI", focused on hands-on AI tool reviews and practical workflows.

These skills are part of my daily work. If they help you, a Star is enough, and you are welcome to talk in the Official Account.

<!-- TOMOAI:FOOTER:BEGIN -->
---

## About the Author & License

I'm Zhijing (TOMOAI), an AI content creator behind the WeChat Official Account and WeChat Channels account "智井AI", covering hands-on AI tool reviews and practical workflows.

This project and all other TOMOAI open projects are **for personal learning and self-use only. No commercial use** (including but not limited to selling, renting, integrating into paid products, offering paid services, or using in a commercial environment). Third-party dependencies, tools and assets keep their own licenses. See [LICENSE](LICENSE) for details.

<div align="center">

| WeChat Official Account · 智井AI | WeChat Channels · 智井AI |
| :---: | :---: |
| <img src="assets/brand/wechat-public-account.png" alt="智井AI WeChat Official Account" width="220" /> | <img src="assets/brand/video-channel.png" alt="智井AI WeChat Channels" width="220" /> |

Scan to follow for AI tool reviews and practical updates. Star the repo if it helps.

[@NEKOINEKOI](https://github.com/NEKOINEKOI) · 智井AI · TOMOAI

</div>
<!-- TOMOAI:FOOTER:END -->
