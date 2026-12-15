# AI GameDev Tools — Remote MCP Server & Benchmark Directory

[![Live Directory](https://img.shields.io/badge/Live_Directory-ai--gamedev--tools.vercel.app-e24b2c?style=flat-square)](https://ai-gamedev-tools.vercel.app)
[![MCP Endpoint](https://img.shields.io/badge/MCP-Streamable_HTTP_(Read--Only)-1f6feb?style=flat-square)](https://ai-gamedev-tools.vercel.app/api/mcp)
[![llms.txt](https://img.shields.io/badge/AX-llms.txt_Ready-0f766e?style=flat-square)](https://ai-gamedev-tools.vercel.app/llms.txt)
[![Content Signal](https://img.shields.io/badge/Content--Signal-search%3Dyes%2C_ai--input%3Dyes%2C_ai--train%3Dno-475569?style=flat-square)](https://ai-gamedev-tools.vercel.app/robots.txt)

**AI GameDev Tools** (`https://ai-gamedev-tools.vercel.app`) is an independent, daily-synced directory and engineering-control benchmark tracking **170+ AI game-development tools** across **18 studio craft tags**, **8 curated loadouts**, and a **daily discovery radar** (GitHub, arXiv, Hacker News).

This public repository serves as the **MCP server & agent-integration companion** for the hosted read-only remote MCP endpoint (`https://ai-gamedev-tools.vercel.app/api/mcp`) — zero installation, zero API key, anonymous read-only access.

> 中文简介：面向游戏开发者与编程智能体（Claude Code / Cursor / Codex）的开源免费只读远程 MCP 与工具检索入口，覆盖 170+ 款 AI 游戏开发工具（含 60+ 款 Unity / Unreal / Godot / Blender MCP 插件与技能包）、18 项游戏研发细分职能与每日雷达。

---

## Quick Connect (Remote Streamable HTTP MCP)

**Endpoint:** `https://ai-gamedev-tools.vercel.app/api/mcp`  
**Transport:** Streamable HTTP (`2025-03-26`) · **Auth:** None (read-only)

### Claude Code
```bash
claude mcp add --transport http ai-gamedev-tools https://ai-gamedev-tools.vercel.app/api/mcp
```

### Cursor / VS Code / Windsurf (`mcp.json`)
```json
{
  "mcpServers": {
    "ai-gamedev-tools": {
      "type": "http",
      "url": "https://ai-gamedev-tools.vercel.app/api/mcp"
    }
  }
}
```

### Discovery & Machine-Readable Endpoints
- **Interactive Web Directory (ZH / EN):** https://ai-gamedev-tools.vercel.app
- **Remote MCP Server:** https://ai-gamedev-tools.vercel.app/api/mcp
- **MCP Discovery Manifest:** https://ai-gamedev-tools.vercel.app/.well-known/mcp.json
- **Agent Markdown Index (`llms.txt`):** https://ai-gamedev-tools.vercel.app/llms.txt (also served automatically on `GET /` with `Accept: text/markdown`)
- **OpenAPI 3.1 Spec:** https://ai-gamedev-tools.vercel.app/openapi.json
- **Read-Only REST API:**
  - `GET https://ai-gamedev-tools.vercel.app/api/v1/tools?tag=editor-mcp&engine=Godot&limit=5`
  - `GET https://ai-gamedev-tools.vercel.app/api/v1/recommend?loadout=godot-indie`
  - `GET https://ai-gamedev-tools.vercel.app/api/v1/recommend?compare=meshy,comfyui`
  - `GET https://ai-gamedev-tools.vercel.app/api/v1/recommend?radar=1&limit=10`

---

## Exposed MCP Tools (5 Read-Only Tools)

| Tool | Description | Key Parameters |
| --- | --- | --- |
| `search_gamedev_tools` | Search & filter 170+ curated AI game-dev tools, engine MCPs, coding-agent skills, 3D/pixel generators, and world models. | `query`, `craft_tag`, `engine`, `open_source`, `open_only`, `deployment`, `sort`, `limit` (1–25) |
| `get_tool_detail` | Fetch complete factual benchmark record for one tool by ID or name (links, openness, deployment, export, GitHub stars/recency, scoring caveats). | `tool` |
| `recommend_loadout` | Retrieve one of 8 curated end-to-end game-dev AI stacks (`godot-indie`, `unity-studio`, `unreal-aaa`, `pixel-2d-forge`, `rapid-proto`, `zero-cost-local`, `worlds-3d-gen`, `audio-npc-ops`) or list all loadouts. | `loadout_id` (optional) |
| `compare_tools` | Compare 2–4 tools side by side across openness, exportability, deployment, engine support, GitHub activity, and engineering control. | `tool_ids` (2–4 IDs) |
| `get_daily_radar` | Fetch newly discovered AI game-dev repositories, arXiv papers, and Hacker News signals from the daily automated radar. | `craft_tag`, `source`, `limit` (1–20) |

### Exposed MCP Resources (3 Read-Only Resources)
- `atlas://taxonomy` — Full schema of 18 craft tags and 8 studio loadouts
- `atlas://loadouts` — Summary of curated studio loadouts
- `atlas://radar-top20` — Top 20 daily radar signals

---

## 18 Fine-Grained Craft Tags (Direct Markdown Slices)

| Studio Group | Craft Tag | Markdown Slice |
| --- | --- | --- |
| Art & Audio | `art-2d` · 2D Art & Textures | [/llms/tags/art-2d.md](https://ai-gamedev-tools.vercel.app/llms/tags/art-2d.md) |
| Art & Audio | `pixel-sprite` · Pixel & Sprites | [/llms/tags/pixel-sprite.md](https://ai-gamedev-tools.vercel.app/llms/tags/pixel-sprite.md) |
| Art & Audio | `mesh-3d` · 3D Mesh & Modeling | [/llms/tags/mesh-3d.md](https://ai-gamedev-tools.vercel.app/llms/tags/mesh-3d.md) |
| Art & Audio | `rig-anim` · Rigging & Animation | [/llms/tags/rig-anim.md](https://ai-gamedev-tools.vercel.app/llms/tags/rig-anim.md) |
| Art & Audio | `vfx-shader` · VFX & Shaders | [/llms/tags/vfx-shader.md](https://ai-gamedev-tools.vercel.app/llms/tags/vfx-shader.md) |
| Art & Audio | `audio-music` · Voice, SFX & Music | [/llms/tags/audio-music.md](https://ai-gamedev-tools.vercel.app/llms/tags/audio-music.md) |
| Levels & Worlds | `level-scene` · Levels & Scenes | [/llms/tags/level-scene.md](https://ai-gamedev-tools.vercel.app/llms/tags/level-scene.md) |
| Levels & Worlds | `interactive-world` · Interactive Worlds | [/llms/tags/interactive-world.md](https://ai-gamedev-tools.vercel.app/llms/tags/interactive-world.md) |
| Levels & Worlds | `narrative-quest` · Narrative & Quests | [/llms/tags/narrative-quest.md](https://ai-gamedev-tools.vercel.app/llms/tags/narrative-quest.md) |
| Economy & Sim | `economy-balance` · Economy & Balance | [/llms/tags/economy-balance.md](https://ai-gamedev-tools.vercel.app/llms/tags/economy-balance.md) |
| Economy & Sim | `rl-simulation` · Simulation & RL | [/llms/tags/rl-simulation.md](https://ai-gamedev-tools.vercel.app/llms/tags/rl-simulation.md) |
| Code & Engines | `editor-mcp` · Editor Plugins & MCP | [/llms/tags/editor-mcp.md](https://ai-gamedev-tools.vercel.app/llms/tags/editor-mcp.md) |
| Code & Engines | `coding-agent` · Coding Agents & Skills | [/llms/tags/coding-agent.md](https://ai-gamedev-tools.vercel.app/llms/tags/coding-agent.md) |
| Code & Engines | `multiplayer-ops` · Multiplayer & Runtime | [/llms/tags/multiplayer-ops.md](https://ai-gamedev-tools.vercel.app/llms/tags/multiplayer-ops.md) |
| Characters & Proto | `npc-ai` · NPCs & Dialogue | [/llms/tags/npc-ai.md](https://ai-gamedev-tools.vercel.app/llms/tags/npc-ai.md) |
| Characters & Proto | `play-proto` · Playable Prototypes | [/llms/tags/play-proto.md](https://ai-gamedev-tools.vercel.app/llms/tags/play-proto.md) |
| QA & LiveOps | `qa-playtest` · AI QA & Playtesting | [/llms/tags/qa-playtest.md](https://ai-gamedev-tools.vercel.app/llms/tags/qa-playtest.md) |
| QA & LiveOps | `moderation-analytics` · Moderation & Analytics | [/llms/tags/moderation-analytics.md](https://ai-gamedev-tools.vercel.app/llms/tags/moderation-analytics.md) |

---

## Methodology & Content Policy

- **Factual Scoring Scope:** Computed scores measure verifiable **engineering control** (openness, exportability, local/editor deployment) and **GitHub maintenance signals** (stars, 1-day delta, push recency) — **not** subjective asset generation quality. Closed commercial platforms (e.g., Meshy, Rodin, ElevenLabs, Scenario) have no public GitHub repository and should be evaluated by factual capabilities and export formats alongside engineering-control scores.
- **Content-Signal Policy:** `search=yes, ai-input=yes, ai-train=no`. Live search indexing, RAG grounding, and developer agent tool discovery are explicitly welcome; bulk model pre-training scraping is disallowed.

## License

MIT
