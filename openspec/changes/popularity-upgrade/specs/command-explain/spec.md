## ADDED Requirements

### Requirement: Explanation for rule-based corrections
The system SHALL display an explanation of why a command failed when the user runs `fuck --explain`. Rules MAY define an `explain(command)` function that returns an explanation string. If a rule does not define `explain`, the system SHALL use a generic template.

#### Scenario: Rule with custom explanation
- **WHEN** a rule that defines `explain()` matches and the user runs `fuck --explain`
- **THEN** the system displays the rule's custom explanation alongside the corrected command

#### Scenario: Rule without custom explanation
- **WHEN** a rule that does not define `explain()` matches and the user runs `fuck --explain`
- **THEN** the system displays a generic explanation: "Rule <rule_name> detected an error in your command"

### Requirement: AI-generated explanations
For AI-suggested corrections, the system SHALL request an explanation from the LLM alongside the corrected command. The explanation SHALL describe what was wrong and why the fix works.

#### Scenario: AI correction with explanation
- **WHEN** AI provides a correction and the user runs `fuck --explain`
- **THEN** the system displays the AI-generated explanation of the error and fix

### Requirement: Brief explanation mode
The system SHALL support `fuck --explain-brief` that shows a one-line explanation without the full corrected command output, suitable for quick learning.

#### Scenario: Brief explanation display
- **WHEN** user runs `fuck --explain-brief`
- **THEN** the system displays a single line explanation (e.g., "Missing -r flag needed for recursive directory removal") without the full correction UI

### Requirement: Explain respects personality mode
When a personality mode is active and explain mode is used, the explanation SHALL be delivered in the personality's tone while maintaining factual accuracy.

#### Scenario: Snarky explanation
- **WHEN** `personality = 'snarky'` and `fuck --explain` is run
- **THEN** the explanation includes snarky commentary but still accurately explains the error (e.g., "You forgot -r. Again. Directories don't delete themselves, you know.")
