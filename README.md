<p align="center">
  <img src="assets/hero-banner.png" alt="AppKit Liquid Glass Implementation Hero Banner" width="100%" />
</p>

<h1 align="center">AppKit Liquid Glass Implementation</h1>

<p align="center">
  <strong>Apple macOS AppKit Liquid Glass Agent Skill &amp; slash command (<code>/liquid-glass</code>) compatible with Antigravity, Claude Code, Codex, Gemini CLI &amp; Cursor.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-macOS%20AppKit-0A84FF?style=for-the-badge&logo=apple&logoColor=white" alt="macOS AppKit" />
  <img src="https://img.shields.io/badge/Swift-NSGlassEffectView-F05138?style=for-the-badge&logo=swift&logoColor=white" alt="Swift NSGlassEffectView" />
  <img src="https://img.shields.io/badge/Trigger-%22liquid%20glass%20implementation%22-5FE3C0?style=for-the-badge" alt="Auto-Trigger" />
  <img src="https://img.shields.io/badge/Agents-Antigravity%20%7C%20Claude%20%7C%20Codex%20%7C%20Gemini%20%7C%20Cursor-8AD4FF?style=for-the-badge" alt="Multi-Agent Ready" />
</p>

---

Package Apple's AppKit **Liquid Glass** engineering specification (`NSGlassEffectView`, `NSGlassEffectContainerView`, fluid effect merging, hover-reactive tinting, `NSToolbar` chrome, and GPU performance guidelines) directly into your AI coding assistant.

- **Auto-Activates Naturally:** Saying **`"liquid glass implementation"`** in chat automatically triggers the skill via its frontmatter description.
- **Instant Slash Command:** Invoke **`/liquid-glass`** (compact shortcut) or **`/liquid-glass-implementation`** directly.

---

## Core Architecture & Best Practices

<p align="center">
  <img src="assets/patterns.png" alt="AppKit Liquid Glass Core Classes, Merging, and Performance Rules" width="100%" />
</p>

- **`NSGlassEffectView`:** Embed UI inside `glassView.contentView`, set `cornerRadius` and low-alpha `tintColor`, and drive interactive hover states via `NSTrackingArea` + `NSAnimationContext` `.animator()`.
- **`NSGlassEffectContainerView`:** Batch multiple `NSGlassEffectView` surfaces into shared GPU passes (`spacing = 0`) or set a positive proximity `spacing` (e.g., `40.0`) to trigger smooth shape merging during animated frame updates.
- **View Hierarchy & Budgeting:** Only `contentView` children are guaranteed consistent glass z-ordering; apply Liquid Glass selectively to focal controls and toolbars to preserve GPU headroom.

---

## Included Skills & Commands

| Entry | Role | Location |
| :--- | :--- | :--- |
| `/liquid-glass` *(Shortcut)* | Compact alias activating the full AppKit guide | `skills/liquid-glass/SKILL.md` |
| `/liquid-glass-implementation` | Primary skill + full verbatim AppKit reference | `skills/liquid-glass-implementation/` |
| `liquid-glass.md` / `.toml` | Standalone Markdown & Gemini CLI commands | `commands/` & `commands/gemini/` |
| `.mdc` Project Rule | Scoped `**/*.swift` Cursor rule | `adapters/cursor/liquid-glass-implementation.mdc` |

---

## Install Across Coding Agents

### Google Antigravity (Desktop, CLI & Android)

```bash
agy plugin install https://github.com/shreyansh-deb/liquid-glass-implementation
```
Or copy manually into your skills folder:
```bash
git clone https://github.com/shreyansh-deb/liquid-glass-implementation.git /tmp/liquid-glass-skill
cp -r /tmp/liquid-glass-skill/skills/* ~/.gemini/config/skills/                              # Desktop global
# cp -r /tmp/liquid-glass-skill/skills/* /data/user/0/com.agy/files/.gemini/config/skills/  # Android global
# mkdir -p .agents/skills && cp -r /tmp/liquid-glass-skill/skills/* .agents/skills/         # Workspace
```
Trigger by typing **`liquid glass implementation`** or calling **`/liquid-glass`**.

### Claude Code

```bash
git clone https://github.com/shreyansh-deb/liquid-glass-implementation.git /tmp/liquid-glass-skill
mkdir -p ~/.claude/skills && cp -r /tmp/liquid-glass-skill/skills/* ~/.claude/skills/
# Optional legacy format:
mkdir -p ~/.claude/commands && cp /tmp/liquid-glass-skill/commands/*.md ~/.claude/commands/
```

### OpenAI Codex CLI

```bash
git clone https://github.com/shreyansh-deb/liquid-glass-implementation.git /tmp/liquid-glass-skill
mkdir -p .agents/skills && cp -r /tmp/liquid-glass-skill/skills/* .agents/skills/
# Or globally:
mkdir -p ~/.codex/skills && cp -r /tmp/liquid-glass-skill/skills/* ~/.codex/skills/
mkdir -p ~/.codex/prompts && cp /tmp/liquid-glass-skill/commands/*.md ~/.codex/prompts/
```

### Gemini CLI

```bash
git clone https://github.com/shreyansh-deb/liquid-glass-implementation.git /tmp/liquid-glass-skill
mkdir -p ~/.gemini/commands && cp /tmp/liquid-glass-skill/commands/gemini/*.toml ~/.gemini/commands/
```

### Cursor

```bash
git clone https://github.com/shreyansh-deb/liquid-glass-implementation.git /tmp/liquid-glass-skill
mkdir -p .cursor/skills && cp -r /tmp/liquid-glass-skill/skills/* .cursor/skills/
mkdir -p .cursor/rules && cp /tmp/liquid-glass-skill/adapters/cursor/liquid-glass-implementation.mdc .cursor/rules/
```

---

## Attribution & Upstream Source

- Upstream guide sourced from [`artemnovichkov/xcode-26-system-prompts`](https://github.com/artemnovichkov/xcode-26-system-prompts/blob/main/AdditionalDocumentation/AppKit-Implementing-Liquid-Glass-Design.md) (`AdditionalDocumentation/AppKit-Implementing-Liquid-Glass-Design.md`), included verbatim in [`references/appkit-liquid-glass.md`](skills/liquid-glass-implementation/references/appkit-liquid-glass.md).
- Apple Documentation: [`NSGlassEffectView`](https://developer.apple.com/documentation/AppKit/NSGlassEffectView), [`NSGlassEffectContainerView`](https://developer.apple.com/documentation/AppKit/NSGlassEffectContainerView).
