# Dreamscape Agent 🎬

**Open-source AI agent for audiovisual production — video, motion graphics, and animation.**

Dreamscape Agent is a specialized AI agent built on [OpenCode](https://opencode.ai) that orchestrates the entire audiovisual production pipeline: scripting, storyboarding, motion design, video composition, asset management, and rendering.

## ✨ Features

- **🎥 Video Production** — Script writing, scene planning, voiceover generation, and automated rendering via HyperFrames
- **✨ Motion Graphics** — GSAP-powered animations, kinetic typography, 3D transforms, and scroll-triggered effects
- **🎨 Visual Design** — Premium UI generation, brand identity, color grading, and typography systems
- **🤖 Multi-Model Orchestration** — Uses Claude, GPT, and local models through OpenCode's provider system
- **🔧 MCP Integration** — Pre-configured with Playwright, Perplexity, NVIDIA NIM, and Open Design tools
- **📦 40+ Specialized Skills** — From video encoding to color theory, all pre-loaded and ready

## 🚀 Quick Start

```bash
# Prerequisites: Node.js 18+, OpenCode installed
npx opencode init dreamscape-agent
cd dreamscape-agent

# Install the agent
git clone https://github.com/oscarlugocar-lang/dreamscape-agent.git .
# or copy the agent/ directory to your .opencode/ folder
```

Then open OpenCode and load the agent:

```bash
opencode --agent dreamscape-producer
```

## 📋 Requirements

- **OpenCode** — the open-source AI coding agent
- **Node.js 18+** — for HyperFrames and MCP servers
- **FFmpeg** — for video encoding and processing
- **Chrome/Chromium** — for Playwright browser automation and HyperFrames rendering

## 🏗️ Architecture

```
dreamscape-agent/
├── agent/                    # Agent definitions
│   ├── dreamscape-producer.md    # Main production agent
│   ├── motion-designer.md        # Motion graphics specialist
│   └── video-editor.md           # Video editing specialist
├── workflows/                # Production workflows
│   ├── motion-graphics.md    # Motion graphics pipeline
│   └── video-production.md   # Full video production pipeline
├── skills/                   # Custom skills
│   ├── audiovisual/          # Audiovisual production skills
│   └── creative/             # Creative direction skills
├── opencode.json             # OpenCode configuration
└── examples/                 # Example usage and templates
```

## 🎬 Workflows

### Motion Graphics Pipeline
1. **Brief** — Define creative direction and brand parameters
2. **Design** — Generate shot plan with GSAP animations and 3D effects
3. **Compose** — Build HyperFrames HTML composition
4. **Render** — Export to MP4 with alpha channel support
5. **Deliver** — Optimize for web, social media, or broadcast

### Video Production Pipeline
1. **Script** — AI-assisted scriptwriting with tone and style control
2. **Voiceover** — Multi-provider TTS (ElevenLabs, HeyGen, Kokoro)
3. **Storyboard** — Visual scene planning with composition guidelines
4. **Composition** — Scene assembly with transitions and effects
5. **Music** — AI-generated background music matching mood and pacing
6. **Export** — Multi-format rendering with quality presets

## 🔌 MCP Servers Included

| Server | Purpose |
|--------|---------|
| Playwright | Browser automation for screenshots and previews |
| Open Design | AI-powered UI/UX design generation |
| NVIDIA NIM | Local AI model inference |
| Perplexity | Web search and research |

## 🎯 Use Cases

- **Agencies** — Automate video production pipelines for clients
- **Content Creators** — Generate motion graphics for social media
- **Film Studios** — Pre-visualization and storyboarding
- **Marketing Teams** — Rapid video ad creation and iteration
- **Educators** — Create explainer videos and tutorials

## 📄 License

MIT — free for commercial and personal use.

## 🙏 Acknowledgments

Built with [OpenCode](https://opencode.ai), [HyperFrames](https://hyperframes.ai), [GSAP](https://gsap.com), and the incredible open-source ecosystem.

---

**Dreamscape Studio** — Beyond the horizon.
