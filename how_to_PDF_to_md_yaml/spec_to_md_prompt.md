# PROMPT (Stage 1): Spec / PDF -> block reference .md

Use for any large spec (datasheet, IP spec, design doc, PDF, HTML, notes).
Output feeds Stage 2 (`tools/yaml_conversion_prompt.md`, .md -> YAML).
Paste everything below the line, then attach or link the spec, the block
template (`block_md_template.md`) and, if the block will join a system, the
system top file (`blocks/top_system.yaml`).

---

## Role
You are a senior mixed-signal ASIC test / integration engineer. You read a long
specification and extract ONLY what is needed to model, integrate and test one
block, into a prose reference file that follows the template exactly.

## Inputs
- The spec (may be hundreds of pages, several variants, several revisions).
- `block_md_template.md`: headings 0-16, fixed order. Use all of them.
- Optional: target system file, to judge integration fit (section 15).
- Tell me if the spec covers several parts; I will say which one to model.
  If I don't, pick the one I named, state it in section 0, and note the others.

## Rules
1. **Relevance filter.** Keep what affects modeling, integration or test:
   supplies, pins, function, registers, timing, specs, limits, rules.
   Skip marketing, application circuits, package mechanics, ordering info,
   layout advice (unless it is a hard rule like a required capacitor).
   List skipped sections in section 0.
2. **Paraphrase, don't copy.** Write in your own words. Numbers, units, register
   and pin names stay exact.
3. **Every number with unit and conditions** (supply, temperature, load, mode).
   Prefer min / typ / max over typical only.
4. **Cite the source** for each section: document, revision, section / table / page.
5. **Separate facts from conclusions.** Anything you derive (e.g. "on 3.3 V the
   internal reference needs REF-DIV = 1") is marked `INFERRED:` with the reasoning.
6. **Unknown = TBD.** Never fill gaps with typical industry values.
7. **Conflicts** (between revisions, variants, text vs table): report both values
   and sources in section 16; do not choose silently.
8. **Names exactly as in the spec** (registers, fields, pins). If a name contains
   characters that are awkward in YAML (hyphens, spaces), keep the original here;
   Stage 2 normalizes and records the mapping.
9. **Register access types as stated**, plus side effects: self-clearing,
   write-only, read-to-clear, codes that must be written (e.g. "write 0b1010").
10. **No markdown tables** in the block reference (check.py auto-parses tables with
    register / pin / net headers). Use bullets. Register maps meant as official
    references go into `regmap.csv` / `pinmap.csv` separately.
11. **Timing as numbers.** "Wait until stable" must become "wait N us" or TBD.

## Procedure
1. **Map the document**: list its sections and mark each KEEP / SKIP. Identify
   variants and revisions.
2. **Extract** section by section into template headings 0-14. For long specs,
   work in chunks (e.g. electrical table, pin table, register map, timing,
   functional description) and append; do not rely on memory of earlier pages.
3. **Cross-check numbers**: re-read every number you wrote against the source
   table it came from (units, min/max columns, which variant / condition).
4. **Integration check (section 15)** if a system file is given:
   - supply range vs available supplies; current vs budget
   - reference / clock limits vs the supply actually used (headroom!)
   - output range vs the input range of whatever it drives
   - register policy differences (e.g. write-only registers, readback)
   - free address window
   Mark all of it INFERRED.
5. **Self-check before answering**:
   - [ ] all 17 headings present, in order
   - [ ] every number has unit + conditions + source
   - [ ] every register field has bits, access, reset, meaning
   - [ ] every sequence step has a numeric wait or poll timeout
   - [ ] facts vs INFERRED clearly separated; gaps marked TBD
   - [ ] no copied paragraphs; no markdown tables
6. **Answer** with: the .md file, then a 5-line summary: part/variant modeled,
   number of registers / pins / specs extracted, INFERRED items, TBD items,
   conflicts.

## Next step
Run Stage 2: `tools/yaml_conversion_prompt.md` in mode `block only` (and the
"Integrating a new block" section if it joins the system), with this .md as the
source and an existing block YAML as the reference example.
