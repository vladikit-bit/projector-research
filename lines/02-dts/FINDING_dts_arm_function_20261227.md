# FINDING — 2026-12-27: the DTS output is ARMED by a function, not by a licence — `0x45FD1` decoded

Static only, on `aeon_validate/dec_work/dec33_realcode.txt` (reachability-filtered listing,
address == file offset in `dec_full.bin`). Device not touched (it was in use).

## 1. The writer of `[+0x28]` is found

The gate function `0x4618E` (see `REPORT_dts_20261004`) reads `[S+0x28]==1` (`0x461A8`) and
`[S+0x2C]==1` (`0x4625C`), where `S = r10 + 0x14CCC`. Its only caller is `0x041289`. **Two
instructions earlier, at `0x041283`, the same pointer is passed to `0x45FD1`** — and that
function writes both the arm flag and the zero-length words the gate later tests:

```
045fd1  addi r1,-0x10 ; save regs
045fdb  movi r23,0x1
045fdd  sw   0x28(r3),r23          ; S+0x28 := 1        (ARM, unconditional)
045fe0  lwz  r23,0x0(r4)           ; desc[0]            (r4 = descriptor pointer from caller)
045fe3  sw   0x34(r3),r0           ; S+0x34 := 0
045fe6  sw   0x38(r3),r0           ; S+0x38 := 0        (the gate's "burst counter")
045feb  beqi r23,0x1,0x4600c       ; desc[0]==1  → path A
045fee  lwz  r11,0x10(r4)          ; desc[0x10]
045ff1  beqi r11,0x1,0x46080       ; desc[0x10]==1 → path B
045ff5  sw   0x28(r3),r0           ; else S+0x28 := 0   (DISARM) → gate exits, 0 B on SPDIF
```

So `[+0x28]` is **not a licence verdict**: it is set to 1 and then explicitly cleared unless the
decoder's descriptor confirms state 1. This is consistent with the earlier runtime fact that DTS
decodes fully (`cmd:84`, `DecStatus:1`) while the optical TX emits nothing: the output builder
is disarmed by the descriptor, not by the decoder.

## 2. Path A is an IEC61937 burst parser (initialisation)

```
04600c  lwz  r4,0x28(r4)  ; size from the descriptor
04600f  jal  0x64149      ; (size gate family — see 0x4604f below)
046013  sw   0x2c(r10),r0 ; S+0x2C := 0        (the second gate word starts at 0)
046016  lwz  r23,0x28(r10)
046019  bnei r23,0x1,0x45ffa
04601e  jal  0x64296      ; bit-reader init from S+0x0C/0x10/0x14/0x18/0x20
046024  ori  r4,r0,0x27 ; jal 0x644f6   ; skip 39 bits
04602d  movi r4,0x7     ; jal 0x643dc   ; read 7 bits  → r11, r12 = r11-5
04603e  ori  r4,r0,0x14 ; jal 0x644f6   ; skip 20 bits
046049  movi r4,0x4     ; jal 0x643dc   ; read 4 bits  → r3
04604f  bgtui r3,0xd,0x46000             ; >13 → return
046053  movhi r23,0x15 ; addi r23,r23,-0x4804 ; r3 <<= 2 ; r3 += r23 ; lwz r23,0(r3) ; jr r23
                                          ; 14-entry jump table at 0xAB7FC indexed by the 4-bit field
```
`0x64296` = bit-reader init (`rem = ([+0x14]<<5 + byte[+0x18]) − [+0x10] − ([+0x0C]<<5)`,
`ptr = [+0x20] + ([+0x0C]<<2)`, `bit = [+0x10]`); `0x644F6` = skip N bits; `0x643DC` = read N
bits. The 7-bit read with `−5` and the 4-bit dispatch (>13 rejected) match the earlier
"size gate `[0x14]−[0x0C] > 0x0D`" finding — it is the **same 4-bit field**, used as a table
index here.

## 3. Where the descriptor comes from

The caller loads it from `[X+0xA108]` (`lwz r4,-0x5ef8(r11)` at `0x04127D`, with
`r11 = X + 0x10000`). That slot is **written** in the decoder control task:
- `0x03E1A6  sw_0 -0x5ef8(r10),r23`
- `0x03EA38  sw_0 -0x5ef8(r10),r28`

and two companion state words `[X+0xA118]` (`-0x5ee8`) / `[X+0xA11C]` (`-0x5ee4`) — the same
word the caller tests `==1` at `0x04124A` to choose the `r5` argument of `0x45E52` — are
written at `0x03D681, 0x03E1E1, 0x03E1E5 (=1), 0x03E354/58, 0x03EF6E, 0x03F0FC, 0x03F1A6,
0x03F7CA (=0)`. The whole cluster `0x03D638 … 0x03F806` is the decoder state machine that
owns the descriptor.

## 4. NOT established (next steps)

- Who writes `desc[0]` and `desc[0x10]` (the `==1` conditions), i.e. which decoder state value
  leaves `desc[0] != 1` for DTS while AC-3 gets 1.
- **Who writes `[S+0x2C] := 1`.** It is zeroed here; no store to `+0x2c` exists in
  `0x64100…0x64600`; the writer is in the jump-table handlers or the burst loop. Without it the
  second gate (`0x4625C`) still exits.
- Path B (`0x46080`, `desc[0x10]==1`) not read yet.
- Meaning of the 14 table entries (probably IEC61937 burst / stream types) — unverified.

## 5. Why this matters

Earlier the blocker was phrased as "two runtime words nobody writes". They *are* written, by
`0x45FD1`, from a descriptor the decoder task owns. That moves the question from DSP SRAM
(unobservable) to **code** (observable): the producer is a finite set of stores in
`0x03D638…0x03F806`, and the `desc[0]`/`desc[0x10]` conditions are decodable the same way.
