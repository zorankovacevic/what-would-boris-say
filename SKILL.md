---
name: what-would-boris-say
description: Use when sweeping a pre-launch or early-stage codebase for accumulated drift that no single PR review would catch — silent error-swallowing, unjustified backward-compatibility, copy-paste duplication, OWASP hygiene gaps, and missing mechanical enforcement. Produces findings-only audit docs. Good fit before a production release tag, before a major refactor, or at sprint boundaries.
user-invocable: true
argument-hint: "[scope: full | errors | backcompat | duplication | security | gates]"
---

# What Would Boris Say

Systematic code-quality sweep in the style of the 2026-04-18 pre-launch audit series. Produces findings docs, **never** applies fixes. Each finding names a file + line, explains the drift risk, and is ranked so the reader can pick the highest-leverage cleanups.

This is not a lint pass or a security scan. The distinctive move is **counting anti-pattern instances as a drift signal** and tying each one back to a missing mechanical gate. Drift accumulates across PRs; single reviews don't see it.

## Core Principle

**Product stage is a license to cut.** Pre-launch → no customers, no pinned device payloads, no external API contract → code that exists only to "not break old callers" is dead weight. Use the stage explicitly in every audit: if you can't justify the backcompat in terms of a real caller that exists today, delete it.

## When to Run

- Before creating a production release tag (`scripts/create-release-tag.sh`).
- Before a major refactor or architectural change.
- At sprint boundaries when accumulated PR count is high.
- When the user asks for a "pre-launch sweep" / "codebase audit" / "tech debt review".

## When NOT to Run

- Mid-PR review (too broad — use normal review instead).
- Projects with live paying customers where backcompat *is* load-bearing (different calculus).
- As a substitute for lint — it complements lint, it doesn't replace it.

## The Five Lenses

Each lens produces one findings doc. Run the lens asked for; default is all five.

### 1. Error swallowing

Find every `except Exception:` / `except:` / `try...except...pass` and rank HIGH/MEDIUM/LOW by the consequence of silent failure. HIGH = data loss, silent corruption, failed payment/ingest. MEDIUM = degraded UX with no log signal. LOW = cosmetic. Count total instances — the count itself is the drift metric.

### 2. Backward-compatibility

Find code that exists to support shapes, tokens, or callers that **don't exist in production yet**. Categories: schema-migration shims for phantom deployments, dual-field request/response models (legacy slug + new id), format fallbacks (numeric token vs opaque), single-vs-list API parameter fallbacks, frontend alias reads. Separately flag **legitimate** backcompat (platform-level like old iOS Safari quirks) so it's not deleted by accident.

### 3. Duplication

Rank by (drift risk) × (lines affected), not by raw line count. Top targets: auth cookie setters, JWT encode/decode sites, repeated multi-join SQL blocks, HTML email template shells, frontend async-action/error-state boilerplate. For each, name every call site and propose the single module that should own the abstraction.

### 4. OWASP hygiene

OWASP Top 10 (latest edition) walk-through. Top 5 priorities for this codebase, not theoretical. Examples: scraper SSRF, single-axis rate limiting, JWT lifetime, unsigned inbound webhooks, `DEBUG` / `dev=1` bypasses. Each finding: specific file + line, realistic attack, concrete fix.

### 5. Mechanical enforcement

Tie the above four together. For each repeated anti-pattern, identify the **missing gate** that would catch it automatically: disabled lint rule, non-blocking CI step, absent directory-boundary check, missing ratchet script. Output: ranked list of gates to add, each scored by (ease of adding) × (audit findings prevented).

## Output Shape

One file per lens: `docs/ops/YYYY-MM-DD-<lens>-audit.md`.

Every file:
- Header: Date, Scope, Context (one line on product stage — e.g., "pre-launch, single EC2 host, no production customers"), Status: `findings only, no code changes applied`.
- Top table ranking findings with estimated LOC removable or risk.
- Detailed findings with file + line citations. Use `file.py:NN` format.
- "Legitimate patterns (not flagged)" section — what you *considered* and decided to leave alone. Prevents over-zealous cleanup in follow-up PRs.
- "Recommended deletion/remediation order" — ranked list.
- "Open questions for the reviewer" — things you need confirmed before the fix PR can land. Always present. Deleting code without operator confirmation is not allowed.

## The Non-Negotiables

- **Findings only.** This skill does not edit code. Fix PRs are separate and human-gated.
- **Name file + line for every finding.** No vague "lots of places" — list them.
- **Count, don't just find.** "Five set_cookie sites" has more signal than "cookie handling is duplicated."
- **Every finding either has a fix or a gate.** If fixing it doesn't prevent recurrence, the output is incomplete — name the gate.
- **Respect the reviewer's time.** Rank ruthlessly. A 40-finding list with no ranking is worse than 10 ranked findings.
- **Open questions section is mandatory.** The operator may have context you don't (QR cards printed, external links in the wild, device payloads pinned). Ask before suggesting deletion.

## Quick Reference — Lens Signatures

| Lens | Grep signature | Count-metric |
|---|---|---|
| Error swallowing | `except Exception:`, `except:`, `try:.*pass` | Total sites, HIGH-risk subset |
| Backcompat | `# legacy`, `# backward compat`, `# backcompat`, `# TODO remove`, dual-field Pydantic models | Lines removable |
| Duplication | `set_cookie(`, `jwt.encode(`, `jwt.decode(`, raw `text("...")` in routers, repeated SELECT JOIN blocks | Sites per pattern |
| OWASP | `@app.*get/post` without auth dep, `ENV` vs `ENVIRONMENT`, `dev=1`, `DEBUG`, unsigned webhooks | Top-5 attack surfaces |
| Mechanical enforcement | `continue-on-error: true`, disabled Ruff rules, narrow ESLint scope, `--no-verify` paths | Gates absent / gates present |

## Connection to the Prod-Tag Drift Gate

Findings from this skill should feed `scripts/check-drift.py` (a mechanical ratchet script at prod-tag time). Every "this pattern recurs" finding is a candidate invariant:

- `jwt.encode(` → forbidden outside `app/jwt_helpers.py`.
- `response.set_cookie(` → forbidden outside `app/auth_cookies.py`.
- Raw `text("...")` → forbidden outside `app/services/queries/`.
- `except Exception:` → count must not increase vs previous tag.
- `# legacy` / `# backward compat` → count must not increase during pre-launch phase.
- Ruff with `B`, `BLE`, `S` added → must pass.

The skill produces the findings. The drift gate enforces them. Both need each other.

## Anti-Patterns

- **Fixing mid-audit.** The output is a findings doc, full stop. Fixes are a separate PR with its own review.
- **Fabricated line numbers.** If you don't have the line, say "function `_resolve_role_reference`" — don't guess.
- **Missing the stage frame.** "This is duplicated code" ≠ "This is duplicated code and the product is pre-launch so no one's depending on both paths." The stage is load-bearing context.
- **Symmetric output.** Not every lens will turn up the same volume. If backcompat is clean, say so in two lines and move on — don't pad.
- **Omitting the "legitimate patterns" section.** Without it, the next agent doing cleanup deletes things that should stay (e.g. iOS Safari quirks, firmware forward-compat).

## Naming

Audit docs live at `docs/ops/YYYY-MM-DD-<lens>-audit.md`. Use the date the audit was run, not the commit date. One date per series — all five docs share the prefix.
