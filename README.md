![Sa'luk Arud MCP](assets/banner.png)

# Sa'luk Arud MCP

**Deterministic classical Arabic prosody for AI agents — as a tool, not as a prompt.**

A zero-dependency [Model Context Protocol](https://modelcontextprotocol.io/) server, agent skill, and slash-command bundle that gives an LLM verifiable command of **Al-Khalil prosody (ʿarūḍ), qafiya, nahw, sarf, and diacritics** across all **16 classical meters**.

[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue)](https://www.python.org/)
[![Zero dependencies](https://img.shields.io/badge/dependencies-zero-brightgreen)](#install)
[![License: AGPL-3.0-or-later](https://img.shields.io/badge/license-AGPL--3.0--or--later-orange)](LICENSE)

> **Requirements:** Python 3.10+ only. No PyTorch, no GPU, no third-party packages.

## Why a tool instead of a bigger prompt?

Language models are poor at counting syllables in their heads. Ask one to compose in a classical meter and it typically burns its reasoning budget on manual scansion, loops, and still ships broken verses — or survives by cloning one safe template across the whole poem.

Sa'luk Arud MCP moves the rules **outside the context window**. The model does what it is good at — drafting vivid, diverse candidate verses — and a deterministic Python engine does what *it* is good at: scanning, scoring, rejecting, and harvesting, in milliseconds. The bundled skill and rules exist for one purpose: stop the model from doing mental scansion and make it call the tool immediately, with a whole batch at once.

## Field results

These are observations from iterative development testing with a Chinese LLM that was not specialized in Arabic poetry. They are **field results, not a controlled benchmark**: the model and prompt set are not published, and the numbers describe what changed across versions of this package, not a guarantee for every model.

| What changed | Before | After |
| :--- | :--- | :--- |
| Reasoning loops / response time | ~2 minutes of manual scansion loops | **~7 seconds**, by forcing immediate tool calls instead of in-head counting |
| Whole-poem meter integrity | A single verse was already a struggle | **Complete 8–10 bayt poems with zero prosodic breaks**, on both **al-Kāmil al-tāmm** and **al-Basīṭ al-tāmm** |
| Rhythm quality (iḍmār balance in al-Kāmil) | ~1 sound foot per bayt — the rhythm drifted toward al-Rajaz | A **majority of sound feet**, reaching 4–5 of 6 in some verses |
| Template cloning (reward hacking) | The model repeated the same weighted hemistich templates across the poem | Detected and **rejected by an originality gate** |
| Qafiya / īṭāʾ | The same verb recycled in the rhyme with only the present-tense prefix changed (`أحتكم / نحتكم / يحتكم`) | Closed: unified, independent rhymes across the poem |

The honest summary: with the meter, rhyme, and originality gates in place, the model's remaining escape routes narrowed to grammar and semantics — see the [roadmap](#roadmap) for exactly where it still cheats.

## Tools

| Tool | Purpose |
| :--- | :--- |
| **`evaluate_candidates`** *(primary)* | **Batch tournament + whole-poem harvesting.** Submit 4–6 drafts for one bayt, or 12–24 diverse bayts with `target_count: N` for a whole poem, in a single call. Scores prosody, qafiya, nahw/sarf, meter musicality (penalizing Rajaz-heavy Kāmil and over-ʿaṣb Wāfir), and cliché filler; rejects template cloning and īṭāʾ; returns `selected_poem`, `best_valid_sadrs`, `closest_failures`, and word-by-word syllable maps. |
| `verify_poem` | **11-gate** whole-poem audit: meter/variant unity, ḍarb unity, rawī unity, no iqwaʾ, no sinād al-ridf, no sinād al-taʾsīs, no īṭāʾ (including verb-prefix, hollow, doubled, stacked-clitic, and pronoun normalization), hāʾ al-waṣl unity, nahw/sarf/diacritic integrity, no template cloning, no sinād al-tawjīh. |
| `verify_bayt` | Single-verse audit across all 16 meters and the 5 Khalil circles, with strict `(ʿarūḍ, ḍarb)` rules, genuine taṣrīʿ, and `classical` vs `strict` zihāf modes. |
| `diagnose_and_guide_repair` | Surgical repair blueprint for a broken verse: word-by-word syllable map, `syllable_delta`, nahw/sarf and rakāka notes. |
| `scan_hemistich` | Scan one standalone hemistich. |
| `audit_nahw_and_sarf` | Standalone nahw, sarf, and diacritic-integrity auditor. In internal testing it produced no false positives on a 128-verse classical test set. |
| `list_meters_and_rules` | Reference for all 16 meters: feet, variants, and examples. |

## How a poem gets written with it

1. The model drafts a **large, diverse batch** of fully vocalized candidate bayts in one turn — no scansion, no counting, no one-bayt-at-a-time loops.
2. One `evaluate_candidates` call with `target_count: N` scores the batch and **harvests** the strongest mutually compatible, non-cloned verses.
3. If the result is `PARTIAL_POEM`, the model sends one follow-up batch sized to the remainder, passing `previous_bayts` so īṭāʾ and cloning checks span the whole poem.
4. A final `verify_poem` call confirms all **11 gates** before the poem is shown.

## Install

```bash
git clone https://github.com/Abdulrahman-khyry/saaluk-arud-mcp.git
```

Then point any MCP client at the bundled server, replacing the path with the absolute path on your machine:

```json
{
  "mcpServers": {
    "saaluk-arud-mcp": {
      "command": "python",
      "args": ["/ABSOLUTE/PATH/TO/saaluk-arud-mcp/server/saaluk_arud_mcp.py"],
      "env": {
        "PYTHONUTF8": "1"
      }
    }
  }
}
```

Ready-to-copy templates for **OpenCode, Claude Desktop, Cursor, Gemini CLI, and VS Code** are in [`configs/`](configs/).

### OpenCode (with `/poem` and `/arud` slash commands)

1. Copy this repository to `~/.config/opencode/saaluk-arud-mcp/`.
2. Copy `commands/poem.md` and `commands/arud.md` to `~/.config/opencode/commands/`.
3. Copy `configs/opencode.json` to `~/.config/opencode/opencode.json` and fix the absolute paths inside it.
4. Start **every** poetry request message with `/poem` followed by your request — repeat the prefix on each new message, not just the first one, so the anti-loop batch workflow is loaded every time.

### Antigravity plugin

Copy this repository into `~/.gemini/config/plugins/saaluk-arud/` (Windows: `%USERPROFILE%\.gemini\config\plugins\saaluk-arud\`), fix the absolute path in `mcp_config.json`, then enable **Sa'luk Al-Khalil Arud & Nahw** under **Customizations → Plugins**.

### Agent skill and rules

- [`skills/arabic-prosody-arud/SKILL.md`](skills/arabic-prosody-arud/SKILL.md) — the anti-loop skill: zero mental scansion, whole-poem batches, no template cloning.
- [`rules/AGENTS.md`](rules/AGENTS.md) — the same discipline as standing agent rules.

An Arabic install and showcase guide is in [`SHOWCASE_AND_INSTALL_AR.md`](SHOWCASE_AND_INSTALL_AR.md).

## Example

In OpenCode, prefix **each** poetry request message with `/poem`:

```text
/poem اكتب قصيدة من 4 أبيات عن الشجاعة بأسلوب عنترة بن شداد على بحر الكامل وروي الميم، وتأكد من صحتها عروضياً ونحوياً
```

Repeat `/poem` at the start of every new request message — a follow-up poem, a repair, or a new meter — rather than assuming the previous message's command still applies. In MCP clients without slash commands, send the same request as plain text and let the skill/rules route it to the tools.

*"Write a 4-bayt poem about courage in the style of ʿAntara ibn Shaddād, in al-Kāmil meter with mīm as the rawī, and verify it prosodically and grammatically."*

## Roadmap

The prosody, qafiya, and originality gates are closed. The model's remaining workarounds, and the next release's targets:

1. **Rhyme-word case auditing** — stop the model from breaking iʿrāb on the final word (forcing a genitive on an object, circumstantial accusative, or deputy subject) just to match a kasra rawī.
2. **Strict lexical/morphological auditing** — catch forced vocalization: shadda added to bend a foot (`أَجَمَّلَ` for `أَجْمَلَ`), or a quiescent letter vowelled (`عَزَمْ` for `عَزْم`).
3. **Semantic-coherence gate** *(future)* — reduce rhyme-slot filler and subtle meaning errors, such as likening a thing to its own synonym or gender-agreement slips.

## Repository layout

```text
server/     MCP server (saaluk_arud_mcp.py) + verifier.py + fluency.py — pure Python, stdlib only
skills/     arabic-prosody-arud agent skill
commands/   OpenCode slash commands: /poem, /arud
rules/      standing agent rules (AGENTS.md)
configs/    MCP client config templates
assets/     banner
```

## Part of Sa'luk

This engine is the deterministic prosody core of [**Sa'luk**](https://github.com/Abdulrahman-khyry/saaluk), a 127M-parameter Arabic classical-poetry language model built from scratch. The model and this MCP server are separate packages: you do not need the model to use the tool, and any LLM can call it.

## License

[AGPL-3.0-or-later](LICENSE) — free for people to use, study, and build on; network use of a modified version must offer its source.
