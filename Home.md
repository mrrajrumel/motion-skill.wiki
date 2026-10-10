# 🎬 Welcome to the Motion Skill Wiki!

Welcome to the official documentation and knowledge base for **[motion-skill](https://github.com/mrrajrumel/motion-skill)** — an AI agent skill that turns talking-head footage into **motion graphics B-roll**, generates **standalone 60fps explainer videos**, and performs **local AI object rotoscoping** with Meta's SAM 2.

> **Project Creator:** [Rumel Ahmed](https://github.com/mrrajrumel) · [GitHub Repository](https://github.com/mrrajrumel/motion-skill)

---

## 📑 Wiki Navigation

1. [⚡ Quick Start Guide](#-quick-start-guide)
2. [🎞️ Standalone Motion Graphic Videos](#-standalone-motion-graphic-videos)
3. [🎙️ Video B-Roll & Cutaways](#-video-b-roll--cutaways)
4. [✂️ Local SAM 2 Object Separation](#-local-sam-2-object-separation)
5. [🎛️ Motion Engine Architecture](#-motion-engine-architecture)
6. [💬 Command Cheat Sheet](#-command-cheat-sheet)
7. [🗺️ Project Roadmap](#-project-roadmap)
8. [🤝 Support & Contributing](#-support--contributing)

---

## ⚡ Quick Start Guide

### How it Works
Motion Skill is built according to the `SKILL.md` agent specification. It can be loaded into:
- **Claude.ai (Web Projects):** Upload the `motion-skill-claude.zip` bundle into your Project Knowledge and chat with Claude.
- **Claude Code (Terminal CLI):** Clone into `~/.claude/skills/motion` and execute via the `/motion` command.
- **Google Antigravity:** Place into your project's `.agent/skills/motion/` folder.

```mermaid
graph LR
    Prompt["Transcript or Script"] --> Claude["Claude Agent (SKILL.md)"]
    Claude --> HTML["Single-Shape HTML Fragment"]
    HTML --> Engine["Playwright + ffmpeg Engine"]
    Engine --> Render["60fps MP4 / ProRes MOV + Review Pages"]
