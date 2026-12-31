# Thermia iTec Eco — protocol documentation

Vendor-independent documentation of the **Thermia iTec Eco** heat-pump RS485 bus (controller CM930,
software 2.3–2.4; reference unit: Eco 8). Enough to build your own client — reading, control, calendar,
and the online-gateway session — without the paid Thermia Online module.

## Contents

- **[PROTOCOL.md](PROTOCOL.md)** — how the bus works: framing, value encoding (scale, sign, enums,
  bitfields), reading, the two write paths (room-sensor emulation on `0x0A`; online-gateway session on
  `0x0F`), the `0708` mailbox and request bits, the write whitelist, status/alarm bitfields, and the pump
  calendar.
- **[REGISTERS.md](REGISTERS.md)** — the register map: a slim per-slave table (name, unit, scale, sign,
  status), generated from the maintained register map.

## Recent changes

Newest first; full history in the commit log.

- **2026-12-31** — REGISTERS: electric heater steps confirmed on my Eco 8: `W15 reg2013` (page `07D0` word 13) bit 7 =
  step 1 (3 kW), `W15 reg2014` (word 14) bit 4 = step 2 (6 kW, same as `W2 reg43021` bit 4). Checked against the
  pump's energy meter on 27 and 28 Dec (+2.8–2.9 kW for step 1, ~6 kW for step 2; step 1 switches off when step 2
  switches on). Korsberg verified the same bits physically on an XT10 (`07DD` bit 7, `07DE` bit 4). Thanks!
  Bit 3 of `reg2014` (step 3) is still a candidate.
- **2026-12-31** — REGISTERS: page `0x0F 0820` (`W15 reg2080–2093`) relabelled. The old names (high-side pressure,
  suction, superheat, EXV opening) came from OEM gateway definitions and are wrong on iTec. Word map from Korsberg's
  display-checked table (XT10); on my Eco 8 words 0, 1, 3, 7 and 8 match the confirmed condenser in/out, discharge,
  supply setpoint and compressor Hz registers. The whole page is a copy of the outdoor-unit block `0x1E` (`R30 reg0–16`;
  word 7 = reg10, 8 = reg11, 10 = reg13, 11 = reg14, 13 = reg16), checked over a full day. Thanks, Korsberg.
- **2026-12-25** — PROTOCOL §6: known session refusal on an iTec Total with DISPLAY 2.1.0 (correct answers, no early
  ACKs); working units are 2.3.0–2.4.0; cause unproven, display not field-updatable (reported).
- **2026-12-17** — PROTOCOL §7.1: write with `W1`+`W3` confirmed on a second unit (Eco Plus); a missed FC03 pull
  leaves the controller re-reading the page — answering the leftover pull with the desired image recovers it (reported).
- **2026-12-16** — PROTOCOL §7.1: a desired-page write raises the page bit in **both** the push word (`W1`/`W0`) and
  the read word (`W3`/`W2`); the controller then pulls the page with FC03 and republishes it (= confirmation).
  The push bit alone was reported to leave the controller re-reading the page until a power cycle.
- **2026-12-15** — PROTOCOL §6.1: **do not ACK any page before the approval answer** (confirmed on a second unit,
  Eco Plus, same algorithm); cold-start sequence on Eco 8; panel symbol “O” / “O with a bar” (online session,
  needs `W5 = 0x0006`); page `07D0` starts with supply/return in whole °C.
- **2026-12-09** — REGISTERS: supply/return `2000`/`2001`, outdoor-unit refrigerant circuit `2080–2088` (candidate).
- **2026-12-08** — `2020` = outdoor-unit temperature (whole °C, signed).
- **2026-12-05** — PROTOCOL §10.3: circulation pumps (condenser vs system pump on two-pump models).
- **2026-11-28/29** — controller output bits `43020`/`43021`; outdoor temperature copies; defrost with ENERGY PR.H.W
  OFF; `2149` bits follow the active circuit.
- **2026-11-22** — PROTOCOL §6.1: approval algorithm (XXTEA; key not included).

## Status and scope

- Facts are tagged `confirmed` (verified on an Eco 8), `candidate` (observed, not fully verified), or
  `unknown` (seen, meaning open). Treat `candidate`/`unknown` as hypotheses.
- Model-specific to **CM930 2.3–2.4 / Eco 8**. Related iTec models (XTR, ATEC) share the Connect profile but
  differ in topology and in which writes a controller accepts.

## Safety

Every write and every emulated response is **active transmission on a live heat-pump bus**. Never run two
responders on the same accessory slot, and never answer `0x0F` while a genuine online module is connected.
Writes change a real pump — keep ranges narrow and verify on the panel.

## Not included

The `0x0F` approval **key** is **not** part of this documentation (the algorithm is described in PROTOCOL §6.1).
A client can join an already-live session without it, but initiating a session after a pump restart requires the
key, supplied locally by you.

## Register table

`REGISTERS.md` is generated from the maintainer's working register map (not published as such), so treat
`REGISTERS.md` as the reference and do not edit it by hand — corrections are welcome as issues. For the record,
the generator is `tools/generate_registers.py <map.yaml> -o REGISTERS.md` (requires PyYAML).

## Acknowledgements

- **ryckema** — iTec XTR M register map with certainty levels, live tests on the XTR and many cross-checks:
  https://github.com/ryckema/Thermia_itec
- **fclauson** — capture of a genuine DCM03 online module on an ATEC, which first showed the `0x0F` mailbox and
  page layout: https://github.com/fclauson/Thermia-ATEC-ESP-emulator-of-DCOM
- **An iTec Eco 5 owner** (who prefers not to be named) — a capture of a genuine Thermia Online gateway on an
  iTec, which located the gateway session on `0x0F` and its challenge window.

## License

MIT (see `LICENSE`). Not affiliated with Thermia, Danfoss or Samsung. Every write is your responsibility.
