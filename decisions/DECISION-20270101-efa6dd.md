---
id: DECISION-20270101-efa6dd
title: Admit trusted machines to an independent bus
status: active
project: tachles
repository: alex-zaikman/tachles
issue: "105"
source: https://github.com/alex-zaikman/tachles/issues/105
approved_by: alex-zaikman
approved_at: 2027-01-01
approved_hash: efa6dd8cce444cad60b71b625c8b9ac139d8604e12d9505f348f0f91a36f5780
created: 2027-01-01
tags: []
supersedes: []
superseded_by: []
related: []
---
# Admit trusted machines to an independent bus

## Context

Independent machines need to communicate without relying
on the application that launched a team.

## Decision

Use an independently operated NATS bus with verified TLS,
distinct machine credentials and scoped permissions.

## Alternatives considered

A launcher-owned broker couples infrastructure lifetime
to the client. A dedicated enrollment service adds
unnecessary operational complexity.

## Constraints

Hosts connect outbound. Credentials remain on trusted hosts.
Machine admission requires no active peer.
Revocation must preserve other authorized connections.
Offline localhost operation remains available.

## Consequences

Machine admission can be qualified independently of VM
placement, shared task storage and team coordination.
