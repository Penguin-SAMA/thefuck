## Why

The Fuck has been a beloved CLI tool for years with its 350+ rule-based correction system, but it relies entirely on static pattern matching with no ability to handle novel errors. Meanwhile, the tool's inherently entertaining name and concept are underutilized - it corrects commands but does so in a boring, clinical way. By combining AI-powered intelligent correction with a sassy, memorable personality and gamification elements, we can transform The Fuck from a useful utility into a must-have CLI companion that people actively share and talk about.

## What Changes

- **AI-Powered Correction Fallback**: When no built-in rule matches, query an LLM (local or cloud) to analyze the failed command and output, then suggest a fix. Covers the long tail of errors that rules can't handle.
- **Sassy Personality System**: Replace bland correction output with witty, snarky, encouraging, or sarcastic responses. Multiple personality modes (gentle, snarky, chaos). Makes the tool genuinely entertaining and shareable.
- **Mistake Analytics & Gamification**: Track command mistakes over time, show weekly stats, award "achievement badges" for patterns (e.g., "sudo amnesia" for forgetting sudo 10 times). Adds a fun, addictive feedback loop.
- **Explain Mode**: When fixing a command, optionally explain *why* it failed and *how* the fix works. Turns mistakes into learning moments.
- **Smart Learning from History**: Remember which corrections the user accepts/rejects to improve suggestion ranking over time. Personalized and gets better with use.

## Capabilities

### New Capabilities
- `ai-correction`: LLM-based command correction as a fallback when no rule matches, with configurable provider (OpenAI, Anthropic, local Ollama, etc.)
- `personality-system`: Configurable response personality with witty, snarky, or encouraging correction messages. Multiple built-in personas.
- `mistake-analytics`: Persistent mistake tracking, statistics dashboard, and gamification with achievement badges
- `command-explain`: Explanation system that describes why a command failed and how the fix works, powered by AI for novel cases and templates for known rules
- `smart-learning`: User behavior tracking that adjusts suggestion priority based on accepted/rejected corrections

### Modified Capabilities
<!-- No existing spec-level behavior changes -->

## Impact

- **New dependencies**: Requires `openai` or `anthropic` SDK (optional, for AI features), `rich` (for analytics display)
- **Core flow changes**: `thefuck/corrector.py` needs fallback chain (rules -> AI -> give up); `thefuck/entrypoints/fix_command.py` needs personality formatting layer
- **New modules**: `thefuck/ai.py`, `thefuck/personality.py`, `thefuck/analytics.py`, `thefuck/learning.py`
- **Configuration**: New settings for AI provider, personality mode, analytics toggle, learning toggle
- **Data storage**: `~/.config/thefuck/` will store analytics DB and learning model (SQLite)
- **Backwards compatible**: All new features are opt-in; existing behavior unchanged with default settings
