## ADDED Requirements

### Requirement: Mistake tracking persistence
The system SHALL persistently record each correction event to a local SQLite database at `~/.config/thefuck/analytics.db`. Each record SHALL include: timestamp, original command, command output, applied correction, correction source (rule name or `ai`), and whether the user accepted the correction.

#### Scenario: Successful correction recorded
- **WHEN** a user accepts a corrected command
- **THEN** the system records the event with `accepted = True`, the original command, the correction, and the source

#### Scenario: Rejected correction recorded
- **WHEN** a user is shown corrections but dismisses them without accepting
- **THEN** the system records the event with `accepted = False` for the top suggestion

### Requirement: Analytics display command
The system SHALL provide a `fuck --stats` command that displays mistake statistics in a formatted terminal output.

#### Scenario: User views weekly stats
- **WHEN** user runs `fuck --stats`
- **THEN** the system displays: total mistakes this week, most common mistake type, top 5 failed commands, correction acceptance rate, and any unlocked achievements

#### Scenario: User views all-time stats
- **WHEN** user runs `fuck --stats --all`
- **THEN** the system displays lifetime statistics including all-time mistake count and all unlocked achievements

### Requirement: Achievement badge system
The system SHALL award achievement badges based on mistake patterns. Badges SHALL be displayed when unlocked and viewable via `fuck --stats`.

#### Scenario: Unlock "sudo amnesia" badge
- **WHEN** a user has accepted the `sudo` rule correction 10 times
- **THEN** the system awards the "sudo amnesia" achievement badge and displays a congratulatory message

#### Scenario: Unlock "typo master" badge
- **WHEN** a user has made 100 total mistakes
- **THEN** the system awards the "typo master" achievement badge

#### Scenario: Unlock "git guru" badge
- **WHEN** a user has had 0 git-related mistakes in the past 30 days (after having at least 5 previously)
- **THEN** the system awards the "git guru" achievement badge

#### Scenario: Unlock "AI believer" badge
- **WHEN** a user accepts 50 AI-suggested corrections
- **THEN** the system awards the "AI believer" achievement badge

### Requirement: Analytics opt-in with data retention
Analytics SHALL be disabled by default. When enabled via `THEFUCK_ANALYTICS=true` or `analytics = True` in settings, the system SHALL store data. Old data SHALL be automatically pruned after a configurable retention period (default 90 days).

#### Scenario: Analytics disabled by default
- **WHEN** the user has not configured analytics
- **THEN** no data is recorded and `fuck --stats` displays "Analytics not enabled. Set `analytics = True` in settings."

#### Scenario: Data auto-pruning
- **WHEN** analytics is enabled and records exist older than the retention period
- **THEN** those records are automatically deleted during the next `fuck` invocation
