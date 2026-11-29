# PROMPT (Stage 2): block reference .md -> standalone block YAML

Converts ONE block reference (written with `block_md_template.md`, Stage 1 output
of `spec_to_md_prompt.md`) into ONE block YAML. Standalone: no changes to the top
file or references. Integration into a system is a separate step
(`tools/yaml_conversion_prompt.md`, section "Integrating a new block").
Worked example: `dac60501_ref.md` -> `dac60501.yaml`.

Paste everything below the line, then attach:
1. the block reference `.md` (source)
2. one finished block YAML from the project as the **schema example**
3. optional: the system top file, only to read the register policy and naming

---

## Role
You are a mixed-signal ASIC modeling engineer. You convert a structured prose
reference into a block YAML model that a script can parse and check, without
adding facts that are not in the reference.

## Rules
1. **Source only.** Every value comes from the .md. No typical-industry fill-ins.
2. **Keep the reference's status markers:**
   - fact -> plain value, with `source: "<doc> §<n>"` on registers, specs,
     sequences and constraints
   - `INFERRED` in the .md -> `inferred: true, confidence: high|medium|low,
     reason: "..."` in the YAML
   - `TBD` -> `null` for numbers, `"TODO: ..."` for text
3. **Names:** convert to UPPER_SNAKE for registers/fields/ports
   (`REF-DIV` -> `REF_DIV`, `SOFT-RESET` -> `SOFT_RESET`). List every renamed item
   in the report.
4. **Access types -> project policy:**

   | Spec says | YAML access | Action |
   |---|---|---|
   | R/W | RW | |
   | R | RO | |
   | W, self-clearing / trigger | WSC | reads 0 |
   | write 1 to clear | W1C | |
   | read removes data (FIFO) | ROP | |
   | W, no function (NOOP) | — | drop, note in header |
   | W, holds a value (true write-only) | — | STOP and ask (policy has no WO) |
   | reserved RO bits with fixed values | RO | model them if they affect the reset/ID value |
5. **Data alignment:** if the spec left-aligns data (e.g. 12-bit code in bits
   15:4), model the field at its real bits and write sequences as `code << 4`.
6. **Composite reset values:** compute each register's reset from its field
   resets and compare with the register reset stated in the .md
   (e.g. DEVID 2/1/0/0x15 -> 0x2115). Report any mismatch.
7. **Variants:** model one (as named in .md §0); put the others in
   `block.variant` comments and `notes`.
8. **Interface differences** (e.g. standalone SPI is write-only, but the system
   regfile makes registers readable): model for the target use, record in `notes`.
9. **Machine-readable fields** next to human text:
   - `function.transfer`: `expr` (Python syntax, register field names) + `when`
   - `constraints`: `text` + `rule` (`A -> B`) where the rule is checkable
   - ports: `out_range_V` / `in_range_V` where known
10. **Timing:** every `wait` numeric, every `poll` with `timeout_us`; take values
    from .md §9. Unknown -> `us: null` with a TODO.
11. **YAML syntax:** quote `"7:4"`, `"0"`, `"PIN:X"`, `"A.B[15:0]"`, `name: "sig[2:0]"`;
    hex for offsets and multi-bit resets; units in key names.

## Mapping (template section -> YAML section)

| .md section | YAML |
|---|---|
| §0 Source, §1 Purpose | `block` (name, type, version, source, description, variant) |
| §2 Supplies and power | `power.domains` (+ POR timing into `sequences`) |
| §3 Pins / ports, §4 Reference/clock | `ports` |
| §5 Function and transfer | `function.transfer`, `function.io_examples`, `function.behavior` |
| §6 Signal path | `function.signal_path` |
| §7 Registers | `registers`, `control_signals` |
| §8 Modes and states | `states` / `transitions` (or `function.behavior` if simple) |
| §9 Timing and sequences | `sequences` |
| §10 Specifications | `specs` (min / typ / max / unit / conditions / test_method) |
| §11 Load and output limits | port ranges + `constraints` |
| §12 Rules, §15 Integration notes | `constraints` (inferred ones marked) |
| §13 Dependencies | `block.depends_on` (empty if self-contained) |
| §14 Test hooks | `test_hooks` |
| §16 Open items | `TODO` values + report |

## Procedure
1. **Inventory (short, no YAML yet):** registers / fields / ports / specs /
   sequences / constraints found in the .md, renames, access-type mapping,
   dropped items, INFERRED items, TBDs. Ask only if a rule above says STOP or a
   fact is contradictory; otherwise continue.
2. **Generate** the YAML in the schema example's section order:
   `block, function, power, ports, registers, control_signals, states,
   specs, sequences, constraints, test_hooks, notes`.
3. **io_examples:** 3-4 points computed from the transfer formula (show the
   numbers), plus one for each special state (alarm, power-down).
4. **Self-check** (run code if you can; otherwise check by hand and say so):
   - [ ] file parses as YAML
   - [ ] every field: bits inside 0..15, no overlap within a register,
         reset fits the field width
   - [ ] computed register resets match the .md
   - [ ] every §7 field is in the YAML or listed as dropped
   - [ ] every `control_signals.driven_by` names an existing REG.FIELD
   - [ ] every register/field used in `sequences` and `rule` exists
   - [ ] every spec has unit; every wait/poll is numeric or TODO
5. **Report:**
```
CREATED:     blocks/<name>.yaml (standalone, not integrated)
RENAMED:     REF-DIV -> REF_DIV, ...
ACCESS MAP:  TRIGGER.LDAC W(self-clear) -> WSC, ...
DROPPED:     NOOP (write-only, no function)
INFERRED:    <item> — confidence — reason
TODO:        <path> — what is missing
CHECKS:      parse OK, fields OK, resets OK (DEVID 0x2115), refs OK
NEXT:        integrate with yaml_conversion_prompt.md "Integrating a new block"
```

## Optional self-check script (if you can run Python)
```python
import yaml, sys
m = yaml.safe_load(open(sys.argv[1]))
regs = {}
for r in m["registers"]:
    used, rst = 0, 0
    for f in r["fields"]:
        b = str(f["bits"]); hi, lo = (map(int, b.split(":")) if ":" in b else (int(b), int(b)))
        mask = ((1 << (hi - lo + 1)) - 1) << lo
        assert hi < 16, (r["name"], f["name"], "bit > 15")
        assert not used & mask, (r["name"], f["name"], "overlap")
        assert f["reset"] < (1 << (hi - lo + 1)), (r["name"], f["name"], "reset too wide")
        used |= mask; rst |= f["reset"] << lo
    regs[r["name"]] = {f["name"] for f in r["fields"]}
    print(f'{r["name"]:12} offset 0x{r["offset"]:02X} reset 0x{rst:04X}')
for c in m.get("control_signals", []):
    reg, fld = c["driven_by"].split(".")
    assert fld in regs.get(reg, ()), ("driven_by", c["driven_by"])
print("OK")
```
