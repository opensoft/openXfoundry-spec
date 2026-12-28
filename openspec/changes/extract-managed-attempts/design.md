## Context

The [public candidate](https://github.com/opensoft/openXfactory/tree/d253f975eff0051904fdbc9b010bcc3cc2af126d/scripts/omnigate_rings)
has two readers and recorded expectations. Its candidate.1 records are
outside contract-v4.9. The release inventory remains owned by openXfactory.
This extraction requires no released contracts or reverse dependency.

## Goals / Non-Goals

Replay synthetic events in a fresh process. Preserve the initial state and
transitions needed to test admission. Leave enrollment, clearance, permits,
credentials, dispatch, launches, runtimes and operational state with their owners.

## Decisions

Install a Python wheel with the schema registry, corpus and JavaScript
reader. Instantiate one engine per request. Compare observations by type,
field and list position before emitting evidence. Keep the second reader
independent of Python and the recorded expectations. Preserve upstream
reference tests and record source revision and paths in code provenance.

## Risks / Trade-offs

A snapshot can drift. Compare every observation against the parent at
integration and hold a divergent selection. Synthetic acceptance confers
no authority to run a job.

## Migration Plan

Qualify the installed code leg, then its recursive assembly. Select the
assembly in openXmuscle after verification. Advance openXfactory last.
Revert a complete consuming selection and reinitialize its submodules to
restore. Verify both old and new graphs independently.
