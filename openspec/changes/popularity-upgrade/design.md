## Context

The Fuck is a rule-based command correction tool with 350+ static rules. The correction pipeline is: parse failed command -> match against rules (sorted by priority) -> yield corrected commands -> present to user. There is no AI, no personality, no learning, and no analytics. All corrections are pattern-matched from predefined Python modules.

The tool's popularity stems from its hilarious name and genuinely useful concept, but the experience is purely functional. Users see a corrected command, pick one, and move on. There is no delight, no learning, and no feedback loop.

Current architecture constraints:
- Python 3.8+ compatibility required
- Correction flow is synchronous and blocking
- Rules are stateless Python modules with `match()` / `get_new_command()`
- Configuration is a Python file (`settings.py`) or env vars (`THEFUCK_*`)
- State lives in `~/.config/thefuck/`

## Goals / Non-Goals

**Goals:**
- Add LLM-based correction as a fallback when no rule matches, making the tool handle virtually any error
- Create a personality layer that makes corrections entertaining and shareable
- Build a persistent analytics system that tracks mistakes and gamifies the experience
- Add an explanation system that teaches users why their commands failed
- Implement a learning system that personalizes suggestion ranking over time
- All new features MUST be opt-in and backwards compatible

**Non-Goals:**
- Rewriting the existing rule system (it works great for known patterns)
- Replacing rules with AI (rules are faster, cheaper, and more deterministic)
- Building a custom LLM or training a model
- Adding a GUI or web dashboard (CLI only)
- Multi-user or cloud sync features

## Decisions

### D1: Correction Pipeline Extension - Fallback Chain

**Decision**: Extend `corrector.py` to support a fallback chain: rules (existing) -> AI correction (new) -> no match.

**Rationale**: Rules are fast, free, and deterministic. AI is slow, costs money, but handles novel cases. The fallback chain preserves the best of both worlds. Rules fire first (no latency), AI only kicks in when rules fail.

**Alternatives considered**:
- Run rules and AI in parallel, merge results: Adds latency to every correction, wastes API calls when rules match. Rejected.
- Replace rules entirely with AI: Too expensive, too slow, unreliable. Rejected.

### D2: AI Provider Abstraction

**Decision**: Create a provider abstraction layer (`thefuck/ai.py`) that supports multiple backends: OpenAI, Anthropic, and local Ollama.

**Rationale**: Users have different preferences for cost, privacy, and quality. Supporting multiple providers maximizes adoption. Ollama support enables fully offline usage.

**Interface**:
```python
class AIProvider(ABC):
    @abstractmethod
    def correct(self, command: str, output: str) -> Optional[str]:
        """Return corrected command or None."""
```

### D3: Personality as a Formatting Layer

**Decision**: Personality is a post-processing layer that wraps corrected command output with styled messages. It does NOT change the correction logic.

**Rationale**: Separating personality from correction keeps the system testable and predictable. The personality layer only affects display, not behavior.

**Built-in personas**:
- `default`: Current behavior (no personality)
- `gentle`: Encouraging and helpful ("Almost there! Try this:")
- `snarky`: Sarcastic wit ("Did you really think that would work? Here's the fix:")
- `chaos`: Random personality per correction (surprise element)

Personas are configurable via `settings.py` or `THEFUCK_PERSONALITY` env var.

### D4: Analytics Storage - SQLite

**Decision**: Use SQLite (`~/.config/thefuck/analytics.db`) for mistake tracking and learning data.

**Rationale**: SQLite is zero-config, comes with Python, handles concurrent reads well, and is perfect for local single-user tools. No external database dependency needed.

**Schema**:
```sql
CREATE TABLE mistakes (
    id INTEGER PRIMARY KEY,
    timestamp DATETIME DEFAULT CURRENT_TIMESTAMP,
    command TEXT NOT NULL,
    output TEXT,
    correction TEXT,
    source TEXT,  -- 'rule:<name>' or 'ai'
    accepted BOOLEAN
);

CREATE TABLE achievements (
    id INTEGER PRIMARY KEY,
    badge_key TEXT UNIQUE NOT NULL,
    unlocked_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

### D5: Learning via Acceptance Tracking

**Decision**: Track which corrections users accept/reject, use this data to adjust rule priority ordering.

**Rationale**: Simple, effective personalization. If a user always accepts `sudo` rule corrections and never accepts `switch_lang`, the system learns to show `sudo` first.

**Implementation**: After each correction session, record the accepted/rejected status. When loading rules, boost priority of rules with higher acceptance rates.

### D6: Explain Mode - Hybrid Approach

**Decision**: Rules provide template explanations; AI generates explanations for novel corrections.

**Rationale**: Rules can have static explanation strings (cheap, fast). AI explanations are only needed for AI-generated corrections. Best of both worlds.

**Implementation**: Add optional `explain(command)` function to rule modules. For AI corrections, use the same LLM call to generate an explanation alongside the correction.

## Risks / Trade-offs

- **AI API costs**: Users could rack up API bills if they type many wrong commands. **Mitigation**: Configurable daily/monthly budget limits; cache repeated identical corrections; local Ollama as free alternative.
- **Latency from AI calls**: LLM responses take 1-5 seconds, degrading UX. **Mitigation**: Only call AI when rules fail; show "thinking..." spinner; configurable timeout; async display.
- **Personality may annoy power users**: Not everyone wants sass in their terminal. **Mitigation**: `default` personality preserves original behavior; easy to toggle off.
- **Analytics storage grows unbounded**: Database could grow large over time. **Mitigation**: Auto-prune entries older than 90 days; configurable retention period.
- **AI hallucinations**: LLM could suggest dangerous or incorrect commands. **Mitigation**: Always require confirmation for AI-suggested commands (even if `require_confirmation` is off); add warning label for AI corrections.
