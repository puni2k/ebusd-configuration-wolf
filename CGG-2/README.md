[README_puni2k.md](https://github.com/user-attachments/files/28066771/README_puni2k.md)
# Wolf CGG-2 ebusd Configuration

ebusd configuration for the **Wolf CGG-2** gas condensing boiler with **Wolf BM** control module.

Tested with:
- Wolf CGG-2-18 (Feuerungsautomat: Kromschröder, SW=0204)

---

## Bus Layout

```
QQ=03 / ZZ=08  — Feuerungsautomat (boiler controller, Kromschröder)
QQ=30 / ZZ=35  — BM control module (master/slave)
QQ=0f / ZZ=0a  — Funk-Empfänger (wireless receiver)
```

---

## Working Parameters

### Operating Data (circuit: feuerung, ZZ=08, PBSB=5022)

| Name | Register | Description |
|---|---|---|
| `temp_burner` | CC0D00 | Boiler temperature °C |
| `performance_burner` | CC6F01 | Modulation % |
| `no_of_firing` | CC2602 | Burner starts, lower word |
| `op_hrs_heating` | CC2A02 | Burner operating hours |
| `op_hrs_supply` | CC2802 | Mains-on hours, lower word |
| `vorlauf_soll` | b80200 | Flow setpoint °C |
| `vorlauf_ist` | 280d00 | Flow actual °C |
| `warmwasser_soll` | e40300 | DHW setpoint °C |
| `warmwasser_ist` | cc0e00 | DHW actual °C |
| `pwm_pumpe` | 6d6d01 | Pump speed % |
| `tn914_luefter_hg` | fb9203 | Exhaust fan speed rpm |
| `tn374_hgstatus` | 617601 | Boiler status |
| `tn370_bits_hg` | 4d7201 | Inputs, bit field |
| `tn371_bits` | 117301 | Outputs, bit field |

Burner starts and mains-on hours are 32-bit counters:

```
burner starts  = tn551_high_word * 65536 + hg91
mains-on hours = tn553_high_word * 65536 + hg9x
```

`tn374_hgstatus`, values observed on this unit: 0 standby, 2 burner on for heating, 3 heat demand, 5 lockout time with heat demand, 6 overrun after heating, 15 DHW cylinder charging, 17 overrun after DHW charging.

Bit fields (bits counted from 0; names from the Wolf parameter list in ism7mqtt):

| Bit | `tn370_bits_hg` (inputs) | `tn371_bits` (outputs) |
|---|---|---|
| 1 | | gas valve 1 |
| 2 | | gas valve 2 |
| 3 | flame | exhaust fan |
| 4 | input E1 | pump |
| 5 | safety temperature limiter (STB) | 3-way valve (DHW) |
| 6 | | output A1 |
| 7 | demand; on this unit only set during DHW cylinder charging | |

### HG Parameters (circuit: feuerung)

Read: ZZ=08, PBSB=5022. Write: ZZ=03, PBSB=5023 with suffix `9d010000`. ebusd confirms a write with `done` or `empty`; read the value back to be sure.

| Parameter | Description | Range | Access |
|---|---|---|---|
| HG01 | Burner hysteresis | 5–25 K | r/w |
| HG06 | Pump mode | 0–2 | r/w |
| HG07 | Pump run-on time | 0–30 min | r/w |
| HG08 | Max flow temperature | 40–90 °C | r/w |
| HG09 | Burner lockout time | 1–30 min | r/w |
| HG10 | eBUS address | 1–4 | r |
| HG11 | DHW quick start | 10–60 °C | r |
| HG12 | Gas type (1 = natural gas, 0 = LPG) | 0–1 | r |
| HG13 | Input E1 function | 1–10; 0, 3, 4, 9 and 11 = no function | r/w |
| HG15 | DHW hysteresis | 1–30 K | r/w |
| HG16 | Min pump speed HC | 20–100 % | r/w |
| HG17 | Max pump speed HC | 20–100 % | r/w |
| HG21 | Min boiler temp (Wolf manual: must be set above 40 °C to prevent damage) | 20–60 °C | r/w |
| HG22 | Max boiler temp | 50–90 °C | r/w |
| HG23 | DHW max temp (`tn385_hg23`) | 60–80 °C | r |
| HG90 | Burner operating hours | h | r |
| HG91 | Burner starts | lower word | r |

### Error History

Registers TN555–TN574: ten entries of two registers each. `hg_fehler_raw` / `hg_fehler_zeit` is the newest entry (HG80 on the BM display), `hg_fehler_s8_*` the second newest, `hg_fehler_s0_*` the oldest (HG89).

```
error number = raw % 256
sub-byte     = raw // 256
zeit         = value of hg9x when the entry was stored
```

---

## Known Limitations

- **`temp_return`** (return temperature): no sensor fitted in CGG-2 hardware — register always returns 0x7FFF
- **Passive broadcast decoding** (PBSB=0503, PBSB=0800): `b`-type passive matching does not work in ebusd v26 for these message types

---

## Bus Scan Result

```
address 08: slave  MF=Kromschroeder  SW=0204  (Feuerungsautomat)
address 0a: slave  MF=Kromschroeder  SW=0204  (Funk-Empfänger slave)
address 35: slave  MF=Kromschroeder  SW=0204  (BM slave)
```

---

## References

- Wolf installation manual CGU-2/CGG-2 (3062159_1209) — HG parameter ranges and the HG21 note; the ranges of HG16, HG17 and HG22 come from the Wolf parameter list in ism7mqtt
- [ism7mqtt](https://github.com/zivillian/ism7mqtt) — Wolf SmartSet parameter extraction (TelegramNr mapping)
- FHEM forum topic 95173 — early Wolf CGG-2 eBUS findings
