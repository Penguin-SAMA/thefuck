## ADDED Requirements

### Requirement: Configurable personality modes
The system SHALL support multiple personality modes that change the style of correction output messages. Available modes SHALL include: `default`, `gentle`, `snarky`, and `chaos`. The personality SHALL be configurable via `THEFUCK_PERSONALITY` env var or `personality` setting.

#### Scenario: User enables snarky personality
- **WHEN** user sets `personality = 'snarky'` in settings
- **THEN** correction messages include sarcastic or witty commentary alongside the corrected command

#### Scenario: User uses default personality
- **WHEN** `personality` is not set or set to `default`
- **THEN** the system outputs corrections in the current plain style with no personality text

#### Scenario: User enables chaos personality
- **WHEN** user sets `personality = 'chaos'`
- **THEN** the system randomly selects a personality mode for each correction, varying the response style

### Requirement: Personality message templates
Each personality mode SHALL have a pool of message templates that are randomly selected per correction to avoid repetition. Templates SHALL include the corrected command and a personality-styled prefix or suffix.

#### Scenario: Snarky personality with multiple templates
- **WHEN** snarky mode is active and a correction is shown
- **THEN** the system selects a random message from the snarky template pool, such as "Oh look, another typo. Here:" or "Your fingers seem broken today. Try this:"

#### Scenario: Gentle personality encouragement
- **WHEN** gentle mode is active and a correction is shown
- **THEN** the system selects an encouraging message such as "Almost got it! Try:" or "Close! Here's the right way:"

### Requirement: Personality does not alter command logic
The personality layer SHALL only affect display text. It SHALL NOT modify the corrected command string, change suggestion ordering, or affect rule matching logic.

#### Scenario: Personality only affects display
- **WHEN** any personality mode is active
- **THEN** the underlying corrected command is identical to what would be produced with `default` personality

### Requirement: Custom personality support
The system SHALL allow users to define custom personalities by placing a Python file in `~/.config/thefuck/personalities/` that exports a list of message templates.

#### Scenario: User creates custom personality
- **WHEN** user creates `~/.config/thefuck/personalities/pirate.py` with a list of pirate-themed templates and sets `personality = 'pirate'`
- **THEN** the system uses those templates for correction messages
