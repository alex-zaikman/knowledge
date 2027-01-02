---
id: DECISION-20270102-6efd3f
title: Coordinate distributed work through retained task messages
status: active
project: tachles
repository: alex-zaikman/tachles
issue: "106"
source: https://github.com/alex-zaikman/tachles/issues/106
approved_by: alex-zaikman
approved_at: 2027-01-02
approved_hash: 6efd3f9b20832e79a4c34f6d17ac954531aeb9d188f2fbf4518d174c59ac9f50
created: 2027-01-02
tags: []
supersedes: []
superseded_by: []
related: []
---
# Coordinate distributed work through retained task messages

## Context

With multiple guards, one could act on a decision that another later withdraws.

## Decision

Use one retained JetStream history per mesh. Guards claim each exclusive right before acting and record the outcome separately. Members may delegate within a declared team.

## Alternatives considered

A local journal requires a single owner. A bounded key-value history can lose evidence needed to resolve retries. A hard turn limit can prevent workers from reporting results.

## Constraints

Enforce permissions, deadlines and single-use rights. Keep retries under the same operation ID. Never repeat an uncertain protected action. At the turn target, stop new work and allow authorized results from admitted workers. Count every distinct delivery.

## Consequences

Usage can exceed the target. Operators must add capacity as history grows. After cluster qualification, drain existing work and switch once without migration or fallback. Remove each obsolete path when its replacement takes over.
