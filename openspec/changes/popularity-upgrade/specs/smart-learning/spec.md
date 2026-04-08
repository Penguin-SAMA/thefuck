## ADDED Requirements

### Requirement: Correction acceptance tracking
The system SHALL record whether each suggested correction was accepted or dismissed by the user. This data SHALL be stored in the analytics database alongside the correction event.

#### Scenario: User accepts correction
- **WHEN** a user selects and executes a suggested correction
- **THEN** the system records `accepted = True` for that correction in the database

#### Scenario: User dismisses all corrections
- **WHEN** a user presses Ctrl+C or Escape without accepting any correction
- **THEN** the system records `accepted = False` for all presented corrections

### Requirement: Priority adjustment based on acceptance history
The system SHALL adjust rule priority ordering based on historical acceptance rates. Rules with higher acceptance rates for the current user SHALL be promoted in the suggestion list.

#### Scenario: Frequently accepted rule promoted
- **WHEN** a user has accepted corrections from rule A 90% of the time and rule B 30% of the time, and both rules match a new command
- **THEN** rule A's corrections appear before rule B's corrections in the suggestion list

#### Scenario: No history available
- **WHEN** no acceptance history exists for a rule
- **THEN** the rule uses its default priority without adjustment

### Requirement: Learning opt-in
Smart learning SHALL be disabled by default and enabled via `THEFUCK_LEARNING=true` or `learning = True` in settings. When disabled, the system SHALL use static rule priorities as before.

#### Scenario: Learning disabled by default
- **WHEN** the user has not configured learning
- **THEN** rules are ordered by their static `priority` attribute only

#### Scenario: Learning enabled
- **WHEN** user sets `learning = True`
- **THEN** rule ordering incorporates acceptance rate data from the analytics database

### Requirement: Learning data reset
The system SHALL provide a way to reset learning data via `fuck --reset-learning`. This clears all acceptance tracking data and reverts to default priorities.

#### Scenario: User resets learning
- **WHEN** user runs `fuck --reset-learning`
- **THEN** all acceptance history is deleted and the system confirms "Learning data reset. Starting fresh!"
