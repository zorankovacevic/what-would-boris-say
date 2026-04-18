# What Would Boris Say

A Claude Code skill for sweeping a pre-launch or early-stage codebase for accumulated drift that no single PR review would catch — silent error-swallowing, unjustified backward-compatibility, copy-paste duplication, OWASP hygiene gaps, and missing mechanical enforcement.

Produces findings-only audit docs, never applies fixes. Good fit before a production release tag, before a major refactor, or at sprint boundaries.

## Why "Boris"

Named after the human reviewer whose pre-launch audit series inspired the lens. The skill encodes the distinctive moves:

- **Product stage as license to cut.** Pre-launch → no customers → delete backcompat that exists to support shapes nobody's pinned.
- **Count anti-patterns, don't just find them.** "Five `set_cookie` sites" has more signal than "cookie handling is duplicated."
- **Every finding either has a fix or a gate.** If fixing the instance doesn't prevent recurrence, the output is incomplete.
- **Rank by (drift risk) × (impact), not raw severity.**
- **Open questions for the reviewer are mandatory.** The operator may have context you don't (printed QR cards, external links in the wild, device payloads pinned).

## Installation

### Claude Code (user-global)

```bash
mkdir -p ~/.claude/skills/what-would-boris-say
curl -fsSL https://raw.githubusercontent.com/zorankovacevic/what-would-boris-say/main/SKILL.md \
  -o ~/.claude/skills/what-would-boris-say/SKILL.md
```

Or clone:
```bash
git clone https://github.com/zorankovacevic/what-would-boris-say ~/.claude/skills/what-would-boris-say
```

The skill then appears as `/what-would-boris-say` in Claude Code.

### Project-local

```bash
mkdir -p .claude/skills/what-would-boris-say
curl -fsSL https://raw.githubusercontent.com/zorankovacevic/what-would-boris-say/main/SKILL.md \
  -o .claude/skills/what-would-boris-say/SKILL.md
```

## Usage

```
/what-would-boris-say            # run all five lenses
/what-would-boris-say errors     # only error-swallowing
/what-would-boris-say backcompat # only backward-compatibility
/what-would-boris-say duplication
/what-would-boris-say security
/what-would-boris-say gates
```

Output lands in `docs/ops/YYYY-MM-DD-<lens>-audit.md` (one file per lens).

## The Five Lenses

1. **Error swallowing** — `except Exception:` / `except:` / silent fallbacks, ranked HIGH/MEDIUM/LOW by consequence of silent failure.
2. **Backward-compatibility** — code that exists to support shapes, tokens, or callers that don't exist in production yet. Separates legitimate platform-level backcompat (e.g. old iOS Safari quirks) from product backcompat that's dead weight pre-launch.
3. **Duplication** — ranked by (drift risk) × (lines affected). Top targets: auth cookie setters, JWT encode/decode sites, repeated multi-join SQL blocks, email template shells, frontend async boilerplate.
4. **OWASP hygiene** — Top 10 walk-through with the five highest-priority findings for this codebase specifically.
5. **Mechanical enforcement** — for each repeated anti-pattern, identify the missing gate (disabled lint rule, non-blocking CI step, absent directory-boundary check) that would catch it automatically.

## Pairs Well With

A `scripts/check-drift.py` ratchet script at prod-tag time that enforces the findings as invariants:

- `jwt.encode(` forbidden outside `app/jwt_helpers.py`
- `response.set_cookie(` forbidden outside `app/auth_cookies.py`
- Raw `text("...")` forbidden outside `app/services/queries/`
- `except Exception:` count must not increase vs previous tag
- `# legacy` / `# backward compat` count must not increase during pre-launch

The skill produces the findings. The gate enforces them. Both need each other.

## When NOT to Use

- Mid-PR review (too broad — use normal review instead).
- Projects with live paying customers where backcompat *is* load-bearing.
- As a substitute for lint — it complements lint, it doesn't replace it.

## License

MIT — see [LICENSE](LICENSE).
