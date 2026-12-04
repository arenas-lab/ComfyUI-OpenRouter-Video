# ADR-033 — Canonical OpenRouter application Referer

Status: Proposed for architecture and release review (ENG-ATTR-001).
Date: 2026-12-04.

## Context

The repository moved to the ARENAS®lab namespace. Its published package URL and
the static OpenRouter application identity are separate surfaces. Existing Public
Beta 1 and historical observations must remain bound to their original identity.

## Proposed decision

For a future authorized release, replace only the source-level Referer:

- Previous: `https://github.com/consumerexperience/ComfyUI-OpenRouter-Video`
- Proposed: `https://github.com/arenas-lab/ComfyUI-OpenRouter-Video`

Keep `X-OpenRouter-Title` as `OpenRouter Video for ComfyUI` and categories as
`video-gen`. The centralized identity remains immutable at runtime. No extra
identity fields or overrides are introduced. Canonical-origin, no-redirect,
credential, Generate/Resume, persistence and billing invariants remain in force.

A provider may attribute traffic from the old and new Referer separately. The
project makes no claim about provider-side continuity or migration of historical
statistics. This proposal supersedes only the literal URL on future acceptance;
the historical architecture and attribution ADRs remain unchanged. Before
canonical adoption, reconcile the repository and workspace identity instructions
through their normal governance review. No live attribution, publication, or
release is authorized by this review candidate.
