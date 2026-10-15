# Quest Authoring Wiki

This wiki documents the ZQM quest-pack format — the JSON contract between quest authors and the ZQM Labs player.

## Quick links

- [Spec (SPEC.md)](https://github.com/ZQM-Labs/quest-authoring/blob/main/SPEC.md) — the authoritative format reference
- [Authoring guide](https://github.com/ZQM-Labs/quest-authoring/blob/main/guide/) — step-by-step pack creation
- [Validator](https://github.com/ZQM-Labs/quest-authoring/blob/main/validator/) — Python validator; run before shipping
- [Sample quest](https://github.com/ZQM-Labs/quest-packs) — *Wisp's Warm-Up*, a free 6-stop pack

## The format in 30 seconds

A quest pack is JSON. The player loads it, runs `validatePack()`, and **rejects the whole pack if validation fails** — falling back to its built-in demo. Always validate before shipping.

- **Exactly 6 stops** (`stops.length !== 6` → rejected)
- Each stop: `id`, `name`, `lat`/`lng` (30 m GPS radius), `code` (printed on the sign, e.g. `LANTERN-1`), `story`, `puzzle`, `fallback`, `hints` (exactly 3)
- **Dial levels** (4): `cozy` → `spooky` → `afterdark` → `overdrive`. Only `cozy` variants are required; missing levels degrade gracefully to `cozy`
- All `puzzle.cozy.a` answers must be **unique** across the 6 stops (case-insensitive)

## Authoring checklist

1. Write `cozy` story + puzzle for all 6 stops first (the only required variants)
2. Add `spooky`/`afterdark`/`overdrive` variants to taste
3. Ensure all 6 cozy answers are unique
4. Run the validator: `python validator/validate_pack.py your-pack.json`
5. Test in the player before printing signs

See SPEC.md for the full field reference.