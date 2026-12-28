# Extract offline managed attempts

## Why

The [component decision](https://github.com/opensoft/openXfactory/pull/1395)
assigns the first offline managed-attempt examples to Foundry. Testing a
change currently requires the entire reference stack. Consumers need a
reproducible selection independent of the next factory release.

## What Changes

- Provide an installable evaluator, JSON replay and a second reader for the
  public candidate. Ship self-test data with the wheel.
- Test parity before selecting the assembly in openXmuscle. Preserve the
  upstream paths and the existing contract bundle.

## Capabilities

### New Capabilities

- `managed-attempts` covers offline admission and evidence replay.

## Impact

Changes openXfoundry-spec and openXfoundry-code first. Assembly and consumer
pins follow in dependency order. No operational migration or delegated authority.
