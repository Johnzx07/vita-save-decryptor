# Vita Save Decryptor v0.3.1-native

A full code audit turned up five real bugs. Each one was reproduced first —
watched failing against the shipped code — then fixed, then turned into a
regression test so it can never come back quietly. None of them corrupt a
healthy save, but two of them could make you *think* something bad happened
to one. Breaking scores in each section.

---

## Bug 1 — a wrong CMA key blamed your backup instead of the key
### Breaking score: 8/10

**What it did.** Paste the wrong key (or a key from a different Vita) and
the app said:

```
No PFS save set found in the extracted CMA data.
```

That sentence points at your backup being weird. The actual problem was the
key. People re-export saves, redo the whole CMA dance, and the key is still
the wrong one.

**Why it happened.** The stage-1 tool, `psvimg-extract`, exits with code 0
even when the key is wrong — it just prints "hash mismatch" to stderr and
extracts nothing. The app only checked the exit code, decided extraction
succeeded, then couldn't find a save set in an empty folder. The message you
got was true but misleading, and the one line that named the real cause (the
tool's own "hash mismatch") was thrown away.

**How it was fixed.** After stage 1 the app checks that any files came out
at all. If nothing did, you now see the tool's own stderr plus the standard
wrong-key hint — hash mismatch and "most common cause: wrong CMA key"
together, both pointing at the thing you can actually fix. Your full key is
never printed anywhere, so screenshots stay safe.

**Proof.** Regression R11 packs a real save with `psvimg-create`, decrypts
it with a *different* 64-hex key, and asserts the error names the extraction
failure. On the old code the same run said "No PFS save set found".

## Bug 2 — clearing the Output field silently wrote your saves somewhere else
### Breaking score: 7/10

**What it did.** Delete the text in the OUTPUT box and press Decrypt.
Instead of the default "Decrypted Saves" folder (what an empty box should
mean), the `decrypted_save` folder landed wherever the program happened to
be launched from — sometimes the app's own folder, sometimes
`C:\Windows\System32` when started from a shortcut. The run said SUCCESS and
showed six files. Your files were just not where you went looking.

**Why it happened.** An empty box became `Path("")`, which Python normalizes
to `Path(".")` — a valid, truthy path meaning "here". The guard written to
catch the empty case tested `if not str(out_dir)`, and `str(Path("."))` is
never empty, so that guard was dead code.

**How it was fixed.** The raw field text is checked *before* it ever becomes
a path. Empty or whitespace-only gets the default "Decrypted Saves" folder
next to the save — the behavior the UI implies.

**Proof.** Regression R10 drives the real GUI offscreen, clears the field,
runs a full pack-and-decrypt, and asserts the output appeared in the default
folder and *not* in the working directory. Before the fix it appeared in the
working directory.

## Bug 3 — the game title shown in the app was the wrong string
### Breaking score: 4/10

**What it did.** On some saves the title line showed the name of the *next*
metadata field instead of the game's title — the test save displayed `ZZZ`,
which is the key that follows TITLE in that file, not the title. Display
only, it never touched your decrypted data, but it made people question
whether the app understood their save at all.

**Why it happened.** The old code never parsed PARAM.SFO. It searched the
bytes for the text `TITLE`, then grabbed whatever printable run came right
after it — which in the SFO key table is the next key's name, not its value.

**How it was fixed.** A real SFO value-table parser: header checks, per-key
offset lookups, length-bounded reads. If anything doesn't add up it returns
nothing and the app shows the Title ID instead of guessing. UTF-8 titles
(Japanese game names) come through intact, and truncated or junk files are
refused without a traceback.

**Proof.** Regression R8 builds SFO files with the TITLE key present,
absent, and empty, and checks each. Extra review probes covered a Japanese
title, an unknown SFO header version, and nine different truncation offsets
— nothing raises.

## Bug 4 — a damaged icv.db record crashed with a raw Python traceback
### Breaking score: 6/10

**What it did.** A partially-copied or interrupted backup can contain a
half-written `icv.db` record. You got a wall of Python internals ending in
`struct.error` or `ValueError` — technically accurate, silently useless
about what to *do*.

**Why it happened.** The metadata parser trusted record length and file-name
format without checking either: it unpacked past the end of a short record,
and called `int(name, 16)` on anything it found.

**How it was fixed.** Same treatment the `files.db` parser got in v0.3.0:
bounds-check first, then raise the clear message — the extracted set looks
corrupt, re-export the CMA backup. The legitimate placeholder records
(`INULL` entries) are skipped before the checks, and a byte-identical
decrypt with a short placeholder was verified so the guard never fires on
healthy data.

**Proof.** Regression R9 feeds the parser a truncated record and a non-hex
name and asserts both raise the clean error instead of the raw one.

## Bug 5 — `--help` opened the GUI
### Breaking score: 3/10

**What it did.** Running `VitaSaveDecryptor.exe --help` from a terminal
launched the window instead of printing usage, because `-h`/`--help` weren't
in the list of flags that route to command-line mode.

**How it was fixed.** They are now. `--help` prints the usage and
`--version` prints the version — both verified against this packaged exe,
not just the source.

---

## Testing

40 checks, all green, no network involved:
- `tests/test_pfs_native.py` — byte-exact decrypt of the vendored PCSG90096
  fixture against reference ground truth (9 checks).
- `tests/test_regressions.py` — R1–R11: one regression per bug fixed in this
  and previous releases, offscreen GUI checks, brand-button checks, help
  routing, plus full end-to-end pipeline runs (pack a save with
  `psvimg-create`, decrypt with this app, byte-compare every file): 31
  checks.

## Requirements
- Windows 10/11 (x64)
- A PS Vita CMA save backup (`savedata.psvimg`) and its 64-hex CMA key

## Download
`VitaSaveDecryptor.exe` below — one self-contained file, no install, the
VitaSaveDecryptor icon baked in. The app is unsigned, so SmartScreen may
warn on a fresh download ("More info -> Run anyway"); the SHA-256 below lets
you verify the bytes you got.

---
Made by [The New Game+](https://www.youtube.com/@TheNewGamePluss) · Support on [Ko-fi](https://ko-fi.com/thenewgameplus) · Join the [Discord](https://discord.gg/nwXq8wZzEA)

**SHA-256:** `c26feed1a103059fc4e23f044628c83d743bf1123ef2f26796360cfd52fe7595`
