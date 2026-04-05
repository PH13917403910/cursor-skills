# Cursor Skills Collection

A set of composable [Cursor](https://cursor.sh) Agent Skills for building interactive web applications.

## Skills

| Skill | Description |
|-------|-------------|
| **[auto-webdev](https://github.com/PH13917403910/auto-webdev)** | Autonomous website development protocol inspired by [Karpathy's Autoresearch](https://github.com/karpathy/autoresearch) — agent builds entire projects from a single `requirements.md` |
| **nextjs-app-scaffold** | Next.js App Router + TypeScript + Tailwind v4 project scaffolding with optional custom server |
| **realtime-state-sync** | Socket.io three-layer architecture for multi-client real-time state synchronization |
| **dark-glass-ui** | Dark glassmorphism design system with design tokens, frosted glass cards, and accessibility |
| **railway-docker-deploy** | Multi-stage Docker builds and Railway CLI deployment for Next.js apps |
| **video-subtitle-pipeline** | Video transcription (mlx-whisper) and subtitle burning (ffmpeg) pipeline |
| **interactive-workshop-site** | Orchestration skill that combines the above for building facilitator-controlled workshop platforms |

## Install

### Option A: Install all skills

```bash
git clone https://github.com/PH13917403910/cursor-skills.git /tmp/cursor-skills
cp -r /tmp/cursor-skills/*/ ~/.cursor/skills/
rm -rf /tmp/cursor-skills
```

### Option B: Install individual skills

```bash
git clone https://github.com/PH13917403910/cursor-skills.git /tmp/cursor-skills
cp -r /tmp/cursor-skills/dark-glass-ui ~/.cursor/skills/
rm -rf /tmp/cursor-skills
```

### Option C: Project-level (shared via git)

Copy skills into your project's `.cursor/skills/` directory:

```bash
cp -r /tmp/cursor-skills/nextjs-app-scaffold your-project/.cursor/skills/
```

## Usage

Once installed to `~/.cursor/skills/`, Cursor automatically discovers and applies skills when your prompts match their descriptions.

**Automatic trigger examples:**

- "Build this project from requirements.md" → triggers `auto-webdev`
- "Create a new Next.js project" → triggers `nextjs-app-scaffold`
- "Add real-time sync" → triggers `realtime-state-sync`
- "Make it look like frosted glass" → triggers `dark-glass-ui`
- "Deploy to Railway" → triggers `railway-docker-deploy`
- "Add subtitles to this video" → triggers `video-subtitle-pipeline`
- "Build an interactive workshop site" → triggers `interactive-workshop-site`

**Explicit invocation:**

Reference a skill directly in your prompt: `@~/.cursor/skills/nextjs-app-scaffold`

## Customization

Each skill is a standalone directory with a `SKILL.md` file. Fork this repo and modify the skills to match your team's conventions, preferred tools, and deployment targets.

## License

MIT
