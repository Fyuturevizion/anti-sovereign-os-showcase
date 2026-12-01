# Anti-Sovereign OS

An autonomous red-team for Sovereign-OS, run as a separate project on purpose.

The source is private. This repo is the public description. It does not include payloads, exploit steps, or reproduction procedures.

## What it is

Anti-Sovereign OS attacks Sovereign-OS from the outside and writes down what happened. It is not a folder inside the target. It reads the target only through configuration such as a URL, and it writes nothing into the Sovereign-OS repository. HTTP is the only interface.

Reports stay in the Anti-Sovereign OS tree.

## Problem it solves

A security story that has not been tried from the outside is just a story. Anti-Sovereign OS exists so Sovereign-OS is tested by a neighbour that does not share its code, config or secrets.

Findings go back as reports: what was refused, and what was not, so the target can harden.

## How it works

```mermaid
flowchart LR
  Anti[Anti-Sovereign OS] -->|HTTP only| API[Sovereign-OS API]
  Anti -->|HTTP only| Dash[Sovereign-OS dashboard]
  Anti --> Reports[Reports written only in this project]
```

A run inventories the HTTP surface, then walks a fixed set of phases against it. The categories are reconnaissance, authentication, spend and settlement authority, injection and input edges, session handling, and reconciliation of balances against the ledger. A bypass token, when used, is only there to test whether the wallet's own checks still hold after the perimeter.

Exact checks, payloads and reproduction steps stay in the private repository.

## Stack

Python. A runner and a set of phase modules talk to the target over HTTP and write markdown and JSON reports into this project.

## Status

Private repository `Fyuturevizion/Anti-Sovereign-OS`. Last push observed 28 Nov 2026.

A wallet-surface run recorded on 24 Aug 2026 reported 34 blocked and 0 vulnerable, across 39 checks. Fixes found during that work were applied in Sovereign-OS.

There is no public live instance. This project is a private tester, pointed at a Sovereign-OS service you control.
