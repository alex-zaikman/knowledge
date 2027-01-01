---
id: DECISION-20270101-baefa0
title: Guards own MicroVM teardown
status: active
project: tachles
repository: alex-zaikman/tachles
issue: "100"
source: https://github.com/alex-zaikman/tachles/issues/100
approved_by: alex-zaikman
approved_at: 2027-01-01
approved_hash: baefa00f300d66e036903bb5d252145a04bd75ef36ed44a2160dddbb31b5cef8
created: 2027-01-01
tags: []
supersedes: []
superseded_by: []
related: []
---
# Guards own MicroVM teardown

## Context

Accepted work must progress independently of the submitting client.

## Decision

Each trusted guard owns bounded teardown of its local guest attempts,
including deadline expiry and verified resource release.

## Alternatives considered

Client-owned teardown was rejected because clients can disconnect.
Shorter task budgets cannot guarantee resource cleanup.

## Constraints

- Client departure does not cancel accepted remote work.
- Teardown must preserve unrelated agents and the shared bus.
- Unverified cleanup remains unresolved.
- Ctrl-C is a local regression test only.

## Consequences

Remote nodes can reuse the same teardown guarantees without
depending on a central application owner.
