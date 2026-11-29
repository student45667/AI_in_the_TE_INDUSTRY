# DAC60501 — collected reference (prose)

## 0. Source
- Texas Instruments, "DACx0501 16-Bit, 14-Bit, and 12-Bit, 1-LSB INL,
  Voltage-Output DACs With Precision Internal Reference", SBAS794 Rev. E (Aug 2023),
  https://www.ti.com/lit/pdf/SBAS794; register map from the TI online datasheet viewer.
- Part modeled: DAC60501 (12-bit), variant Z (power-on zero scale). Variant M noted.
- Used: features, pin functions, electrical characteristics, timing, functional
  description, register map.
- Skipped: 14/16-bit family members, I2C interface details, application circuits,
  layout, package drawings, ordering information.
- Facts are paraphrased; numbers are the datasheet's. INFERRED = my conclusion.
- Verified against the full PDF (out/dac60501.pdf, SBAS794E, revised Aug 2023).

## 1. Purpose
Single-channel 12-bit voltage-output DAC with a built-in 2.5 V precision reference
and output buffer. Monotonic by design, INL and DNL within ±1 LSB. Full-scale range
1.25 V, 2.5 V or 5 V depending on reference divider and buffer gain. Variant Z
starts at zero scale, variant M at midscale. Operating range -40 °C to +125 °C.

## 2. Supplies and power
- One supply, VDD: 2.7 V to 5.5 V. No separate logic supply.
- Supply current at full scale: about 1.5 mA typical, 2.0 mA max with the internal
  reference; 1 mA typical, 1.4 mA max with an external 2.5 V reference.
- Power-down current: about 15 µA.
- Power-on reset: wait 250 µs after power-up before any communication. A clean reset
  needs VDD below 0.7 V for at least 1 ms; between 0.7 V and 2.2 V the state is
  undefined. Power-on glitch about 200 mV with a 50 pF load.

## 3. Pins / ports
- VDD: supply input. AGND: ground.
- VOUT: analog output.
- VREFIO: reference output (internal reference) or reference input (external).
- SPI2C: interface select, low = SPI, high = I2C; must stay static after power-up.
- SCLK/SCL: serial clock. SYNC/A0: SPI frame sync, active low (I2C address bit in
  I2C mode). SDIN/SDA: serial data in (I2C data in I2C mode).
- Two no-connect pins. No SPI data-out pin: standalone SPI is write-only.
- Digital input thresholds: high above 1.62 V, low below 0.45 V.

## 4. Reference, bias and clock inputs
- Internal reference 2.5 V, ±2.5 mV at 25 °C, drift up to 10 ppm/°C (12-bit part),
  noise about 14 µVpp (0.1-10 Hz). Needs at least 150 nF from VREFIO to AGND.
- External reference: series resistance above 1 kΩ recommended to limit start-up
  current. Range with REF-DIV = 0: 1.2 V to half of VDD (half of VDD - 0.2 V when VDD
  is 2.7-3.3 V). With REF-DIV = 1: 2.4 V to VDD (VDD - 0.2 V when VDD is 2.7-3.3 V).
- No clock input other than the SPI clock.

## 5. Function and transfer
- VOUT = (CODE / 4096) × VREF × GAIN / DIV, where DIV = 1 or 2 (REF-DIV bit) and
  GAIN = 1 or 2 (BUFF-GAIN bit, default gain 2).
- Output limited by VDD: headroom / footroom roughly 0.1-0.3 V at 10 mA.
- Reference alarm: if the reference lacks headroom from VDD, the reference buffer
  turns off and VOUT goes to 0 V; codes are kept and the output recovers when the
  condition clears.
- Power-down: VOUT connected to AGND through an internal 1 kΩ resistor.

## 6. Signal path
SPI shift register (24 bits) -> buffer register -> active DAC register (immediately,
or on LDAC in synchronous mode) -> resistor-string DAC (reference after optional
divide by 2) -> output buffer (gain 1 or 2) -> VOUT. Power-down logic disconnects the
buffer and pulls VOUT to ground.

## 7. Registers
- Frame: 24 bits = 8-bit command (register address) + 16 data bits. The write takes
  effect on SYNC rising edge after at least 24 SCLK falling edges; a short frame is
  ignored. SPI clock up to 50 MHz.
- NOOP (0x0): write-only, no effect.
- DEVID (0x1, read-only): bits 14:12 resolution code (binary 010 = 12-bit), bits
  11:8 reserved (1), bit 7 RSTSEL (0 = Z, 1 = M), bits 6:0 reserved (0x15).
  Reads 0x2115 (Z) or 0x2195 (M).
- SYNC (0x2, reset 0x0000): bit 0 DAC_SYNC_EN, 0 = update immediately, 1 = update
  only on LDAC.
- CONFIG (0x3, reset 0x0000): bit 8 REF_PWDWN (1 = internal reference off), bit 0
  DAC_PWDWN (1 = DAC powered down, output 1 kΩ to ground).
- GAIN (0x4, reset 0x0001): bit 8 REF-DIV (1 = reference halved), bit 0 BUFF-GAIN
  (1 = gain 2, 0 = gain 1).
- TRIGGER (0x5, write-only, self-clearing): bit 4 LDAC loads the DAC in synchronous
  mode; bits 3:0 SOFT-RESET, writing code 1010 (binary) resets the device.
- STATUS (0x7): bit 0 REF-ALARM (read-only), 1 = reference headroom too small.
- DAC (0x8, reset 0x0000 Z / 0x8000 M): data left-aligned; 12-bit code in bits 15:4,
  bits 3:0 zero.
- Address 0x6 unused.

## 8. Modes and states
- Asynchronous update (SYNC.DAC_SYNC_EN = 0, default) or synchronous (= 1, LDAC).
- Normal / DAC power-down (CONFIG.DAC_PWDWN).
- Internal reference on / off (CONFIG.REF_PWDWN).
- Reference alarm state (automatic, STATUS.REF-ALARM).

## 9. Timing and sequences
- Power-up: wait 250 µs, then configure.
- Output settling to ±2 LSB: about 3 µs (10 mV step), about 5 µs (1/4 to 3/4 scale),
  both at VDD 5.5 V, VREFIO 2.5 V. Slew rate 2 V/µs (same conditions). The datasheet
  gives no settling figures at other supplies.
- Soft reset: write 1010 to TRIGGER bits 3:0. The datasheet states a software reset
  starts a POR event (§8.3.4). INFERRED (high confidence): apply the same 250 µs delay.
- Synchronous update: write DAC, then write LDAC = 1.

## 10. Specifications (12-bit part)
- INL ±1 LSB max, DNL ±1 LSB max (end-point fit, codes 16 to 4031).
- Total unadjusted error ±0.1 %FSR max, 0.04 typical.
- Zero-code error ±1.5 mV max, 0.5 typical, drift ±2 µV/°C.
- Offset error ±1.5 mV max, 0.5 typical, drift ±2 µV/°C.
- Gain error ±0.1 %FSR max, 0.04 typical, drift ±1 ppm FSR/°C.
- Full-scale error ±0.1 %FSR max, 0.04 typical, drift ±2 ppm FSR/°C.
- Internal reference 2.4975-2.5025 V at 25 °C.

## 11. Load and output limits
- Resistive load at least 0.25 kΩ (VDD 2.7 V) / 0.5 kΩ (VDD 5.5 V).
- Capacitive load up to 2 nF with no resistive load; up to 10 nF with a 2 kΩ load.
- Short-circuit current about 30 mA.
- DC output impedance about 0.1 Ω at midscale, about 10 Ω near the range ends.

## 12. Rules and constraints
- No communication during the 250 µs POR delay.
- SPI2C static after power-up.
- Reference must have headroom from VDD (ranges in §4), else REF-ALARM, VOUT = 0 V.
- At least 150 nF on VREFIO with the internal reference.
- DAC data left-aligned: write code << 4.
- SOFT-RESET only with code 1010.

## 13. Dependencies
- VDD present and POR delay elapsed. No other blocks required (own reference).

## 14. Test hooks and observability
- DEVID read confirms part and variant.
- VREFIO pin: internal reference directly measurable.
- STATUS.REF-ALARM shows reference headroom problems.
- Standalone part: no SPI readback of other registers (write-only SPI).

## 15. Integration notes (INFERRED)
- MSX1 supply VDDA (3.0-3.6 V) is inside 2.7-5.5 V.
- On VDDA 3.3 V the internal 2.5 V reference exceeds the REF-DIV = 0 limit
  (about 1.55 V), so REF-DIV must be 1; the reset default (0) would raise REF-ALARM
  and hold VOUT at 0 V. With REF-DIV = 1 and gain 2, full scale is 2.5 V.
- As an internal IP the registers are reached through the MSX1 SPI regfile
  (base + offset), which also makes them readable.
- NOOP is write-only and has no function: drop it (MSX1 allows no WO registers).
- Free address window: 0x60 (offsets up to 0x08 fit before 0x80).
- VREFIO and VOUT need chip pins (capacitor on VREFIO).

## 16. Open items
- Resolved from the PDF: soft reset starts a POR event (use 250 µs); capacitive load
  10 nF with 2 kΩ, 2 nF unloaded.
- Still open: settling at VDD 3.3 V with REF-DIV = 1 is not specified in the datasheet
  (only 5.5 V); characterize if the test needs it.
