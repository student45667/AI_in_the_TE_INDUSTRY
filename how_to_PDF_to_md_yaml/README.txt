SPEC -> MD -> YAML KIT (with DAC60501 example)
==============================================
Files created 2026-11-28 after 18:00. Turns any large spec (PDF, datasheet,
IP doc) into a checked block YAML model. Nothing here is read by
tools/check.py; the DAC60501 is a standalone example, not part of the system.

    Spec --(Stage 1)--> <block>_ref.md --(Stage 2)--> <block>.yaml --(Stage 3)--> check.py

GUIDE, TEMPLATE AND PROMPTS
---------------------------
spec_to_yaml_guide.md
    Start here. Worked example of all stages using the TI DAC60501, with
    snippets, decisions you will face, and lessons learned.
block_md_template.md
    The categories: 17 fixed headings (0 Source ... 16 Open items) for a block
    reference, each tagged with the YAML section it feeds.
spec_to_md_prompt.md
    Stage 1 prompt: spec -> block reference .md. Map the document, extract by
    category, paraphrase, keep units/conditions/sources, mark INFERRED and TBD,
    integration check, self-check.
md_to_yaml_prompt.md
    Stage 2 prompt: block reference .md -> standalone block YAML. Mapping table,
    access-type policy, naming, data alignment, reset checks, report format,
    built-in Python self-check.
    (Stage 3, integration into the system: tools/yaml_conversion_prompt.md,
    section "Integrating a new block into the system".)

DAC60501 EXAMPLE
----------------
dac60501.pdf
    Source: TI DACx0501 datasheet (SBAS794), the PDF the example was
    extracted from. https://www.ti.com/lit/ds/symlink/dac60501.pdf
dac60501_ref.md
    Stage 1 output: the DAC60501 (12-bit DAC) in prose under the 17 template
    headings. Includes the INFERRED finding that on a 3.3 V supply REF-DIV
    must be 1.
dac60501.yaml
    Stage 2 output: block model (7 registers, 14 specs, 5 sequences). Passed the
    self-check; test-integrated on a copy as DAC2 at 0x60 with 0 model errors.
