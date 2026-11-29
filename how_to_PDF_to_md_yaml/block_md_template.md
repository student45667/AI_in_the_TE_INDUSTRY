# <BLOCK NAME> — collected reference (prose)

<!-- Fill-in template for one block. Keep the headings and their order: each
     section maps to a YAML section (shown in [brackets]). Write in your own
     words, keep every number with its unit and conditions, cite the source,
     mark conclusions as INFERRED and unknowns as TBD. Avoid markdown tables
     here (check.py would try to parse them); use bullets. -->

## 0. Source                                         [block.source]
- Document, revision, date, URL/file. Variant/part number covered.
- Sections / pages used. Sections deliberately skipped.

## 1. Purpose                                        [block.description]
- One paragraph: what the block does, resolution/range, key features.
- Variants (e.g. power-on state, resolution options) and which one is modeled.

## 2. Supplies and power                             [power.domains]
- Each supply: name, nominal / min / max, abs max.
- Current: off / power-down, typical active, maximum active (with conditions).
- Power-up / power-down order, POR behaviour and delay.

## 3. Pins / ports                                   [ports]
- Each pin: name, direction, kind (power / analog / digital / clock / bias),
  width, range, function. Pins that must be static. Pins that need external parts.

## 4. Reference, bias and clock inputs               [ports + function]
- Internal / external reference: value, accuracy, drift, range limits, required
  capacitors. Clock: source, frequency range, duty cycle.

## 5. Function and transfer                          [function.transfer]
- Formula with units, e.g. VOUT = CODE/4096 x VREF x GAIN/DIV.
- Valid input/output ranges, clipping, what happens out of range.
- Output in each special state (power-down, alarm, reset).

## 6. Signal path                                    [function.signal_path]
- Internal stages in order, and which register bit controls each stage.

## 7. Registers                                      [registers + control_signals]
- Interface frame format (bits, address, data alignment).
- Each register: address, reset value; each field: bits, access
  (RW / RO / WSC / W1C / ROP / write-only), reset, meaning of each value,
  side effects (self-clearing, read-to-clear, pops), physical effect + settle time.

## 8. Modes and states                               [states / transitions]
- Operating modes, how each is selected, transitions and their delays.

## 9. Timing and sequences                           [sequences]
- Step-by-step: power-up, init, configure, measure, power-down, reset.
- Every wait as a number (us / ms), every poll with its timeout.

## 10. Specifications                                [specs]
- Each spec: name, min / typ / max, unit, conditions, how it is measured.

## 11. Load and output limits                        [ports ranges + constraints]
- Resistive / capacitive load limits, drive / short-circuit current,
  headroom to rails, output impedance.

## 12. Rules and constraints                         [constraints]
- Every "must / must not / only when" rule, especially ones involving other
  blocks or supplies. Write as testable statements.

## 13. Dependencies                                  [block.depends_on]
- Blocks / supplies / clocks that must be ready first.

## 14. Test hooks and observability                  [test_hooks]
- What can be measured directly, what cannot, ID registers, bypass / test modes.

## 15. Integration notes (INFERRED)                  [constraints, notes]
- How it fits the target system: supply choice, ranges vs neighbours,
  register policy differences, address window, anything that breaks.

## 16. Open items                                    [TODO / null]
- Missing values, unclear statements, conflicts between sources.
