## ADDED Requirements

### Requirement: AI correction as rule fallback
The system SHALL query a configured LLM provider when no built-in rule matches a failed command. The AI provider SHALL receive the failed command string and its stderr/stdout output, and SHALL return a corrected command string.

#### Scenario: No rule matches, AI suggests fix
- **WHEN** a user runs `fuck` after a command fails, AND no built-in rule matches the command
- **THEN** the system queries the configured AI provider with the command and output, and presents the AI-suggested correction to the user

#### Scenario: Rule matches before AI is consulted
- **WHEN** a user runs `fuck` after a command fails, AND at least one built-in rule matches
- **THEN** the system presents rule-based corrections only, without querying the AI provider

### Requirement: Configurable AI providers
The system SHALL support multiple AI providers: OpenAI (GPT), Anthropic (Claude), and Ollama (local). The provider SHALL be configurable via `THEFUCK_AI_PROVIDER` environment variable or `ai_provider` setting.

#### Scenario: User configures OpenAI provider
- **WHEN** user sets `ai_provider = 'openai'` and provides `THEFUCK_OPENAI_API_KEY`
- **THEN** the system uses OpenAI API for AI corrections

#### Scenario: User configures local Ollama provider
- **WHEN** user sets `ai_provider = 'ollama'`
- **THEN** the system uses a local Ollama instance for AI corrections, no API key required

#### Scenario: No AI provider configured
- **WHEN** no `ai_provider` is set in settings or environment
- **THEN** the system skips AI correction entirely and behaves as before

### Requirement: AI corrections require confirmation
AI-suggested corrections SHALL always require user confirmation, regardless of the `require_confirmation` global setting.

#### Scenario: AI correction shown with mandatory confirmation
- **WHEN** the AI provider returns a correction
- **THEN** the system presents it with a confirmation prompt, even if `require_confirmation = False`

### Requirement: AI correction caching
The system SHALL cache AI correction results for identical command+output pairs to avoid redundant API calls.

#### Scenario: Repeated identical mistake
- **WHEN** a user makes the same mistake with identical command and output within a session
- **THEN** the system returns the cached AI correction without making another API call

### Requirement: AI correction timeout
The system SHALL enforce a configurable timeout (default 5 seconds) for AI API calls. If the timeout expires, the system SHALL proceed as if no correction was found.

#### Scenario: AI provider is slow
- **WHEN** the AI provider does not respond within the timeout period
- **THEN** the system displays "AI correction timed out" and exits gracefully
