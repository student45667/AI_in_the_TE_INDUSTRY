# Spec -> MD -> YAML: worked example (DAC60501)

How to turn a large specification into a checked block model, using the TI
DAC60501 (12-bit DAC, datasheet SBAS794 Rev. E) as the example.
Files: `dac60501_ref.md` (Stage 1 result), `dac60501.yaml` (Stage 2 result).

```
 Spec (PDF, 70+ pages)
   |  Stage 1: tools/spec_to_md_prompt.md  + block_md_template.md
   v
 <block>_ref.md     prose, 17 fixed headings, facts + INFERRED + TBD, sources
   |  Stage 2: tools/yaml_conversion_prompt.md  (mode: block only)
   v
 <block>.yaml       structured model, same schema as other blocks
   |  Stage 3: integrate (Y/N per file) + python3 tools/check.py
   v
 system PASS
```

---

## Stage 1 — Spec to MD

### 1.1 Map the document first
A datasheet mixes what you need with what you don't. For SBAS794:

- KEEP: features, pin functions, electrical characteristics, timing, functional
  description (reference, transfer function, POR, update modes), register map.
- SKIP: application circuits, layout, package drawings, ordering, I2C details
  (only SPI modeled), 14/16-bit family members.
- Variants: Z (power-on zero scale) and M (midscale) -> model Z, note M.

Write this in section 0 so the next person knows what was left out on purpose.

### 1.2 Extract into the template, category by category
How raw datasheet content becomes template entries (paraphrased):

- Electrical table row "supply voltage 2.7 ... 5.5 V"
  -> **§2 Supplies:** `VDD 2.7 V to 5.5 V.`
- Electrical table rows for supply current, internal vs external reference
  -> **§2:** `about 1.5 mA typ, 2.0 mA max (internal ref, full scale);
  1.4 mA max with external 2.5 V ref; 15 µA in power-down.`
  (conditions kept: which reference, which code)
- Pin table, 10 rows
  -> **§3 Pins:** one bullet per pin with direction and function; noted that
  there is no SPI data-out pin, so standalone SPI is write-only.
- Functional description, several paragraphs on reference and gain
  -> **§4/§5:** the formula `VOUT = CODE/4096 x VREF x GAIN/DIV`, the meaning of
  REF-DIV and BUFF-GAIN, and the external-reference range limits.
- Register map, 8 registers
  -> **§7:** every field with bits, access, reset and meaning, including side
  effects: LDAC self-clears; SOFT-RESET needs the exact code 0b1010; DAC data is
  left-aligned (12-bit code in bits 15:4).
- POR paragraph "communication valid after 250 µs"
  -> **§9 Timing:** `wait 250 µs after power-up before first access.`
- Spec table (INL, DNL, offset, gain error...)
  -> **§10:** min / typ / max / unit / conditions per spec.

### 1.3 Separate facts from conclusions
The most valuable line in the whole file was a conclusion, not a fact:

> INFERRED for a 3.3 V supply: the internal 2.5 V reference is above the
> REF-DIV = 0 limit (about 1.55 V), so REF-DIV must be 1. The default would
> raise the reference alarm and hold VOUT at 0 V.

The datasheet never says this in one sentence. It follows from two separate
facts (external-reference range vs VDD, and alarm behaviour) combined with the
target system (VDDA = 3.3 V). Marking it INFERRED keeps it reviewable.

### 1.4 Check before moving on
Re-read every number against its source table (min vs typ column, which
variant, which condition). Mark missing items TBD. No copied paragraphs.

---

## Stage 2 — MD to YAML

Each MD section maps to one YAML section. Examples from the DAC60501:

**§2 Supplies -> `power`**
```yaml
power:
  domains:
    - {port: VDD, nominal_V: 3.3, min_V: 2.7, max_V: 5.5,
       current_mA: {off: 0.015, active_typ: 1.5, active_max: 2.0}}
```

**§5 Function -> `function.transfer`** (human text + machine-checkable `expr`)
```yaml
transfer:
  - {output: VOUT, expr: "DATA / 4096 * VREF * (2 if BUFF_GAIN else 1) / (2 if REF_DIV else 1)",
     when: "DAC_PWDWN == 0 and REF_ALARM == 0",
     expression: "VOUT = CODE/4096 x VREF x GAIN / DIV"}
  - {output: VOUT, expression: "0 V (reference buffer off)", when: "REF_ALARM == 1"}
```

**§7 Registers -> `registers`** (names normalized: `REF-DIV` -> `REF_DIV`)
```yaml
- name: TRIGGER
  offset: 0x05
  fields:
    - {name: SOFT_RESET, bits: "3:0", access: WSC, reset: 0, description: "Write 0b1010 to reset"}
    - {name: LDAC,       bits: "4",   access: WSC, reset: 0, description: "Load DAC (sync mode)"}
- name: DAC
  offset: 0x08
  fields:
    - {name: DATA, bits: "15:4", access: RW, reset: 0, description: "12-bit code, left-aligned"}
```
Datasheet type "W, clears itself" became `WSC` (the project's access policy).

**§9 Timing -> `sequences`** (every wait is a number)
```yaml
- name: init_3v3
  steps:
    - {op: wait, us: 250, note: "POR delay"}
    - {op: read,  reg: DEVID, expect: 0x2115}
    - {op: write, reg: GAIN, value: 0x0101}     # REF_DIV=1, BUFF_GAIN=1 -> FS 2.5 V
    - {op: read,  reg: STATUS, field: REF_ALARM, expect: 0}
```

**§12 + §15 Rules -> `constraints`** (text + machine-readable `rule`)
```yaml
- {text: "With VDD 2.7-3.3 V and the internal reference, REF_DIV must be 1 (INFERRED).",
   rule: "VDD <= 3.3 and REF_PWDWN == 0 -> REF_DIV == 1"}
```

### Decisions you will have to make (and record)
- **Policy mismatch:** NOOP is write-only; the project allows no WO -> dropped,
  noted in the YAML header.
- **Interface mismatch:** standalone SPI is write-only; as an internal IP the
  registers are read through the system regfile -> recorded in `notes`.
- **Variant:** Z modeled; M differences (DATA reset 0x800, DEVID 0x2195) noted.
- **Composite reset values:** DEVID fields reset to 2 / 1 / 0 / 0x15 -> register
  reads 0x2115; verify the arithmetic.

---

## Stage 3 — Integrate and check

Integration (test copy) as DAC2 at base 0x60: instance in `top_system.yaml`,
VDD on the `vdda` net, VREFIO and VOUT to new pins. Result of `check.py`:

```
model: 11 blocks, 42 registers, 70 fields
Errors: 0
Conflicts: 2   (pinmap.csv / Spec_power_other.md: vdda loads lack DAC2.VDD)
Missing: 15    (13 new register fields, 2 new pins not yet in references)
```

Errors 0 means the model itself is consistent. The conflicts and missing items
are exactly the reference files that still need the new block: the checker
gives the to-do list for the file-by-file Y/N update.

---

## Lessons (from building MSX1)

- Units and conditions on every number; min/max, not just typical.
- Timing as numbers; "until stable" is not a spec.
- Side effects matter as much as values: self-clearing, read-pops, codes.
- Data alignment (left/right) and composite reset values are easy to get wrong.
- Cross-block / cross-supply limits are usually INFERRED; mark and review them.
- YAML quoting: bit ranges `"7:4"`, buses `"MUX.IN[15:0]"`, `"PIN:X"`.
- Keep CSV line endings as the original file (CRLF here).
- Never trust a clean model alone: run `check.py` against the references.
