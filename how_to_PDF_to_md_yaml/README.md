> 🌐 **Graphical version:** [student45667.github.io/AI_in_the_TE_INDUSTRY/how_to_PDF_to_md_yaml](https://student45667.github.io/AI_in_the_TE_INDUSTRY/how_to_PDF_to_md_yaml/)



# From datasheet to a checked block model

A two-stage, AI-assisted process that turns a long specification (PDF, datasheet,
IP document) into a structured YAML block model, then checks it automatically.
Diagrams, readable specs and tests are generated from the model, so they never
drift from it.

![Spec to MD to YAML flow](flow.svg)

> A graphical version of this page is in [`index.html`](index.html)
> (open it locally or publish it with GitHub Pages).

---

## Why not just a Markdown file?

| | Prose + tables | Structured YAML model |
|---|---|---|
| Easy to write | ✅ | ⚠️ needs a schema |
| One fact in one place | ❌ repeated, drifts | ✅ |
| Checked by a script | ❌ | ✅ every value vs references |
| Read by AI without guessing | ❌ interprets | ✅ exact values |
| Diagrams / specs / tests generated | ❌ | ✅ |

Prose stays where it is best (intent, explanations, notes); the model carries
everything that can be checked.

---

## Stage 1 — Spec to prose

`spec_to_md_prompt.md` + `block_md_template.md` → `<block>_ref.md`

1. **Map the document**: mark sections KEEP / SKIP, note variants and revisions.
2. **Extract by category**: paraphrase; every number with unit, conditions, source.
3. **Separate facts from conclusions**: `INFERRED` for derived items, `TBD` for gaps,
   conflicts reported, never resolved silently.
4. **Integration check**: supply range, reference headroom, neighbour ranges, register policy.
5. **Self-check**: all headings present, numbers re-read against the source tables.

**The 17 categories**

`0 Source` · `1 Purpose` · `2 Supplies & power` · `3 Pins / ports` · `4 Reference / clock` ·
`5 Function & transfer` · `6 Signal path` · `7 Registers` · `8 Modes & states` ·
`9 Timing & sequences` · `10 Specifications` · `11 Load limits` · `12 Rules` ·
`13 Dependencies` · `14 Test hooks` · `15 Integration (INFERRED)` · `16 Open items`

## Stage 2 — Prose to YAML

`md_to_yaml_prompt.md` → `<block>.yaml` (standalone)

| Prose section | YAML section |
|---|---|
| 2 Supplies | `power.domains` |
| 3–4 Pins, reference | `ports` |
| 5–6 Function, path | `function.transfer`, `function.signal_path` |
| 7 Registers | `registers`, `control_signals` |
| 9 Timing | `sequences` |
| 10 Specs | `specs` |
| 12, 15 Rules | `constraints` (text + machine-readable `rule`) |

Rules: source only (`TBD` → `null` / `TODO`) · spec access types mapped to project
policy (self-clearing → `WSC`) · names normalized (`REF-DIV` → `REF_DIV`) · data
alignment kept · register resets computed and compared · `expr` / `when` / `rule`
next to human text · built-in self-check script.

## Stage 3 — Integrate and check

`yaml_conversion_prompt.md` (integration section) + `check.py`

- build and check on a copy first
- one file at a time, explicit **Y/N**, `.bak` before the first edit, nothing deleted
- `check.py` compares the model with every reference table

```
$ python3 tools/check.py blocks/top_system.yaml
model: 11 blocks, 42 registers, 70 fields
Errors: 0
Conflicts: 2   vdda loads lack the new block
Missing: 15    new fields / pins not yet in references
```

---

## Worked example: a 12-bit DAC

A public 12-bit voltage-output DAC datasheet (TI DAC60501) through all stages.

**Stage 1 — prose** (`dac60501_ref.md`)
```
## 15. Integration notes (INFERRED)
- On a 3.3 V supply the internal 2.5 V reference exceeds the REF-DIV = 0 limit
  (about 1.55 V), so REF-DIV must be 1. The default would raise REF-ALARM and
  hold VOUT at 0 V.
```

**Stage 2 — model** (`dac60501.yaml`)
```yaml
constraints:
  - text: "With VDD 2.7-3.3 V and the internal reference, REF_DIV must be 1 (INFERRED)."
    rule: "VDD <= 3.3 and REF_PWDWN == 0 -> REF_DIV == 1"
sequences:
  - name: init_3v3
    steps:
      - {op: wait,  us: 250}
      - {op: read,  reg: DEVID, expect: 0x2115}
      - {op: write, reg: GAIN,  value: 0x0101}
      - {op: read,  reg: STATUS, field: REF_ALARM, expect: 0}
```

The datasheet never states this rule in one sentence; it follows from two separate
facts plus the target supply. `INFERRED` keeps it reviewable, `rule` makes it checkable.

---

## Generated from the YAML only

| Output | Contents |
|---|---|
| Functional diagram (SVG) | signal path, pins, control registers wired to their stages, readback, register map |
| Readable spec (HTML / PDF / MD) | overview, transfer, pins, power, registers, modes, specs, sequences, rules |
| Tests (YAML / C-style / pseudo) | flows that use only registers and sequences defined in the model |

## The kit

| File | Role |
|---|---|
| `spec_to_yaml_guide.md` | Start here: the worked example, step by step |
| `block_md_template.md` | The 17 categories, each tagged with its YAML section |
| `spec_to_md_prompt.md` | Stage 1 prompt |
| `md_to_yaml_prompt.md` | Stage 2 prompt, with a built-in self-check |
| `yaml_conversion_prompt.md` | Stage 3: integrating a block into the system |
| `check.py` | Model + reference cross-check, one report |
| `dac60501_ref.md`, `dac60501.yaml` | The DAC example: Stage 1 and Stage 2 output |

## Lessons learned

- Every number needs units and conditions; min/max, not just typical.
- Timing as numbers: "until stable" is not a spec.
- Side effects matter: self-clearing, read-pops, magic codes.
- Data alignment and composite reset values are easy to get wrong.
- Cross-block limits are usually INFERRED: mark and review them.
- Quote YAML values containing `[ ] : , *` (`"7:4"`, `"PIN:X"`).
- YAML 1.1 surprise: an unquoted `off:` key becomes `false`.
- A clean model is not enough: check it against the references.
