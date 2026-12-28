## ADDED Requirements

### Requirement: Offline decision replay

Foundry SHALL evaluate a candidate.1 input in isolation and return a
schema-valid report with one ordered observation per event.

#### Scenario: Retry under contention

- **WHEN** the C05 examples replay competing attempts and a lost reply
- **THEN** only one contender wins per ordering and retry incurs no second charge

#### Scenario: Invalid input

- **WHEN** duplicate keys, an unsupported version or an invalid initial state is supplied
- **THEN** the command fails without emitting evidence or disclosing input values

### Requirement: Independent verification

The installed package SHALL support comparison of both readers against the
included examples without a parent checkout or network access.

#### Scenario: Complete comparison

- **WHEN** the operator requests all examples and comparison
- **THEN** every observation matches its expectation in both readers across 40 families, 90 variants and 144 events

#### Scenario: Reader cannot confirm a result

- **WHEN** comparison is requested and the second reader is missing or disagrees
- **THEN** verification fails and no successful report is emitted
