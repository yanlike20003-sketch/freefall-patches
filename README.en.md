<p align="center"><a href="README.en.md">English</a> · <a href="README.md">中文</a></p>

# freefall-patches

Local patch repository for Freefall (the app bundle ships the brain Python source inside). Created 2026-12-27 by a DSH session.

> All later patches and the full source live in [freefall-src](https://github.com/yanlike20003-sketch/freefall-src) (branch `transcript-log`; macOS summary in its [MAC-PATCHES.md](https://github.com/yanlike20003-sketch/freefall-src/blob/transcript-log/MAC-PATCHES.md)). This repo keeps the earliest confirm_closes patch and its replay notes.

## Why

Freefall's `rule_check` always classifies close combos like `cmd+q` / `cmd+w` as confirm: `confirmations = false` only exempts the other confirmations, while quit/close still pops the Now card; nobody clicks, it times out and denies.

Measured: 20 runs in a row died on the confirmation card (`steps=[]` or a single open + `Task stopped: command failed or denied`).

## The patch (confirm_closes)

| File | Change |
|---|---|
| `freefall/safety/gate.py` | `SafetyGate.__init__` gains `confirm_closes: bool = True`; the confirmations-off branch of `ordered_verdict` changes `if closes:` → `if closes and self.confirm_closes:`; a downgrade is added before the final `return v` for the confirmations=True path (allow, reason `(confirm_closes off)`) |
| `freefall/config.py` | `Config` dataclass gains a `confirm_closes: bool = True` field |
| `freefall/server/dispatch.py` | `WireGate.__init__` passes `confirm_closes=getattr(cfg, "confirm_closes", True)` to `super().__init__` |
| `config.toml` | `confirm_closes = false` (flipping it back to `true` restores the old behavior; no code rollback needed) |
| `freefall-confirm-closes.patch` | Replay record of the changes above (line anchors) |

## Replay steps (after a Freefall upgrade overwrites the bundle)

1. Re-apply the three-file patch to the new bundle's `Contents/Resources/brain/python/lib/python3.13/site-packages/freefall/`;
2. **Clear `__pycache__`**:

   ```bash
   find <SP> -name __pycache__ -type d -exec rm -rf {} +
   ```

   The bundle ships precompiled pyc; without clearing it the source changes are ignored (hit this once: stale pyc made the patch a no-op);
3. Restart Freefall; the app supervisor process starts the new brain;
4. The switch line in `config.toml` must sit **before** table sections like `[base_urls]`, or the key falls into the table and brain fails to start with `config 'base_urls' must be a table of strings`.

## Verification (2026-12-27)

- "Quit Quark Cloud Drive" in drive mode: steps contain `press cmd+q ok=True` (hid-events) executed directly, no Now card anywhere; the Quark process exits.
- Residue: in that run the model looped open/quit for all 10 turns without sending done (`Stopped after 10 turns without finishing`) — a model-quality issue (Qwen4 ngram local model), unrelated to the gate patch; non-quit tasks finish normally.

## Contents

- `freefall/` — the fully patched brain source tree (diff it against a new bundle tree to see drift)
- `freefall-confirm-closes.patch` — patch replay record
- `config.toml` — reference copy of `~/.config/freefall/config.toml`
