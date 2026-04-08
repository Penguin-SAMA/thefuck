## 1. AI Correction Foundation

- [ ] 1.1 Create `thefuck/ai.py` with abstract `AIProvider` base class and `correct(command, output) -> Optional[str]` interface
- [ ] 1.2 Implement `OpenAIProvider` using `openai` SDK (optional dependency)
- [ ] 1.3 Implement `AnthropicProvider` using `anthropic` SDK (optional dependency)
- [ ] 1.4 Implement `OllamaProvider` using HTTP requests to local Ollama instance
- [ ] 1.5 Add `ai_provider`, `ai_api_key`, `ai_model`, `ai_timeout` settings to `thefuck/const.py` defaults
- [ ] 1.6 Implement AI correction caching in memory (memoize by command+output hash)
- [ ] 1.7 Extend `thefuck/corrector.py` to add AI fallback after rule matching fails
- [ ] 1.8 Add mandatory confirmation for AI-suggested corrections in `thefuck/entrypoints/fix_command.py`
- [ ] 1.9 Add tests for AI providers (mock-based) in `tests/test_ai.py`
- [ ] 1.10 Add tests for corrector AI fallback chain in `tests/test_corrector.py`

## 2. Personality System

- [ ] 2.1 Create `thefuck/personality.py` with personality registry and template rendering
- [ ] 2.2 Implement built-in personas: `default`, `gentle`, `snarky`, `chaos` with 15+ templates each
- [ ] 2.3 Add `personality` setting to `thefuck/const.py` defaults and `THEFUCK_PERSONALITY` env var
- [ ] 2.4 Integrate personality layer into `thefuck/entrypoints/fix_command.py` output formatting
- [ ] 2.5 Add custom personality loading from `~/.config/thefuck/personalities/<name>.py`
- [ ] 2.6 Add tests for personality system in `tests/test_personality.py`

## 3. Mistake Analytics & Gamification

- [ ] 3.1 Create `thefuck/analytics.py` with SQLite database initialization and schema
- [ ] 3.2 Implement `record_mistake()` function to log correction events
- [ ] 3.3 Implement `get_stats(period)` function to query statistics
- [ ] 3.4 Add `analytics` and `analytics_retention_days` settings to `thefuck/const.py`
- [ ] 3.5 Integrate analytics recording into correction flow (after user accepts/dismisses)
- [ ] 3.6 Implement data auto-pruning based on retention period
- [ ] 3.7 Define achievement badges with unlock conditions (sudo_amnesia, typo_master, git_guru, ai_believer, etc.)
- [ ] 3.8 Implement achievement checking and unlocking logic
- [ ] 3.9 Implement `fuck --stats` and `fuck --stats --all` CLI commands
- [ ] 3.10 Add tests for analytics module in `tests/test_analytics.py`

## 4. Command Explanation

- [ ] 4.1 Add optional `explain(command)` function support to `thefuck/types.py` Rule class
- [ ] 4.2 Add `explain` field to built-in rules (start with top 20 most-used rules)
- [ ] 4.3 Implement AI-generated explanations for AI corrections (extend AI provider prompt)
- [ ] 4.4 Add `fuck --explain` and `fuck --explain-brief` CLI flags
- [ ] 4.5 Integrate personality tone into explanations
- [ ] 4.6 Add tests for explain mode in `tests/test_explain.py`

## 5. Smart Learning

- [ ] 5.1 Add acceptance tracking columns to analytics database schema
- [ ] 5.2 Implement `record_acceptance(rule_name, accepted)` function
- [ ] 5.3 Implement `get_priority_boost(rule_name)` function to calculate adjusted priority
- [ ] 5.4 Add `learning` setting to `thefuck/const.py` defaults
- [ ] 5.5 Integrate priority adjustment into `thefuck/corrector.py` rule sorting
- [ ] 5.6 Implement `fuck --reset-learning` CLI command
- [ ] 5.7 Add tests for learning system in `tests/test_learning.py`

## 6. Configuration & Polish

- [ ] 6.1 Update `thefuck/conf.py` to load new settings (ai_provider, personality, analytics, learning)
- [ ] 6.2 Add `THEFUCK_*` environment variable support for all new settings
- [ ] 6.3 Update `setup.py` with optional dependency groups (`[ai-openai]`, `[ai-anthropic]`, `[ai]`, `[analytics]`)
- [ ] 6.4 Update README.md with new features documentation
- [ ] 6.5 Add integration tests for the full correction pipeline with new features
- [ ] 6.6 Ensure all new features are opt-in and default behavior is unchanged
