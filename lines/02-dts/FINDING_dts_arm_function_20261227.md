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

---

## 6. Same day, later — corrections to §1–§4 and the decisive field

Corrections to my own first pass (kept for the record):
- `0x64149` is **not** a size gate: it copies 10 words (`S+0x00..0x24 := ptr[0x00..0x24]`).
- The jump table is at **`0x14B7FC`** (`movhi 0x15` − `0x4804`), not `0xAB7FC`. Little-endian entries:
  `[1] 0x46144, [2] 0x4613C, [3] 0x46134, [6] 0x4612C, [7] 0x46124, [8] 0x4611C, [11] 0x46114,
  [12] 0x4610C, [13] 0x46065`; `[0],[4],[5],[9],[10] → 0x46000` (return). **Those handler addresses
  are absent from `dec33_realcode.txt`** — the reachability filter removed them because the only
  way in is the indirect `jr r23`. They are in `dec32_clean.txt`.
- The handlers only set a **sample rate** (`[+0x80]`,`[+0x78]`,`[+0x7C]`): `0x5DC0`=24000,
  `0x2EE0`=12000, `0x3E80`=16000, `0x2B11`=11025, `0x5622`=22050, `0xAC44`=44100, `0xBB80`=48000,
  `0x7D00`=32000, `0x1F40`=8000. So the 4-bit field is a sample-rate index (which table — unverified).
  Path A therefore **never** leaves `[+0x2C]` at 1.

### Path B (`0x46080`, taken when `desc[0] != 1 && desc[0x10] == 1`) — the only way to arm both words
```
046080  lwz  r4,0x38(r4)  ; desc[0x38] = pointer to a 10-word reader descriptor
046083  jal  0x64149      ; copy it into S+0x00..0x24
046087  sw   0x2c(r10),r11 ; S+0x2C := r11 = desc[0x10] (= 1 on this path)   ← WRITER of the second gate word
04608a  j    0x46016      ; if S+0x28==1: bit-reader init, [+0x30] := read7(); then burst sizing
0460b5  r24=[+8] r23=[+0x38] ; r26 = r24+0x80 ; r25 = r23<<5
0460c2  ble r25,r26 → 0x460f3 ; else switch r23: 0x200 → 0x45D07(S,0,0x800); 0x400 → (S,1,0x1000);
                               ;           0x800 → (S,2,0x2000)      [burst sizes 512/1024/2048 B]
0460f3  0x64296 ; 0x64359 ; 0x642dc → [+0x34] := r3 ; return
```
`0x45D07` is the function already known from 09-17 as the "IEC61937 builder DEC 0x45D07".

### The gate in one sentence
`0x4618E` passes only if `S+0x28 == 1 && S+0x2C == 1`; `S+0x28` survives only when
`desc[0] == 1 || desc[0x10] == 1`, and `S+0x2C` becomes 1 only on path B. **⇒ the gate requires
`desc[0x10] == 1`.** After the gate the code writes `0x7FFE` (the DTS sync word) into both output
rings (`[S+0xF8]`, `[S+0xFC]`).

### Where the descriptor lives, and who writes it
`desc = [X+0xA108]`, and both writers of that slot store **`instance + 0x7C4`**
(`0x03E19E addi r23,r11,0x7c4` → `0x03E1A6`; `0x03EA04 addi r28,r11,0x7c4` → `0x03EA38`), with
`r11 = [X+0x414C]` (decoder instance pointer, `0x03DF2D`). Hence:
- `desc[0]` = `[inst+0x7C4]` — written by the DSP at `0x041C7A` (copy of `[inst+0x40]`, the stream type).
- `desc[0x04..0x3C]` = `[inst+0x7C8..0x7FC]` — **zeroed as a block at `0x042241…0x042275`** whenever
  `desc[0] != [inst+0x40]`.
- **`desc[0x10]` = `[inst+0x7D4]`: in the entire image (`dec32_clean.txt`, filtered-out code
  included) the only store with offset `0x7d4` is that reset (`0x04224D`, value 0).** No DSP
  instruction ever writes a non-zero value there. Scope caveat: a write through a pointer handed to
  another function was not exhaustively excluded (my scan for that returned nothing, but I could not
  confirm the scan itself ran correctly).

### Consequence
If `desc[0x10]` is ever 1 on a working device, the value is supplied from **outside the DSP
firmware** — i.e. by the host through the shared decoder control block (`instance+0x7C4..+0x804`).
That turns the DTS question into an ARM-side one: which host code fills the DEC control block, and
what it writes at `+0x10` of the `+0x7C4` sub-block for AC-3 versus DTS. The ARM side is
`utpa2k.ko`, which is **not stripped** (≈60k symbols) — a far easier target than the DSP.

### Next steps
1. ARM side: find the writer of the DEC control block sub-structure at `+0x7C4` (field `+0x10`) in
   `utpa2k.ko` — likely the "DEC setting / IEC output enable" parameter copied into SHM at decoder
   start. Compare the AC-3 and DTS call sites.
2. DSP side: confirm the block `inst+0x7C4..+0x804` is host-written (look for a DMA/mailbox copy into
   `instance+0x7C4`, or the instance being in a host-visible SHM region).
3. Read `0x46065` (table entry 13 = 48000 Hz) and the `0x200/0x400/0x800` burst-length selection
   against IEC61937-6 to name the table.

---

## 7. ARM side (utpa2k_stock.ko, ELF32 ARM, 59 896 symbols) — the host→DEC channel and the address calibration

- **`HAL_DEC_R2_Set_SHM_PARAM(id 0..208, dec 1..2, a, b)`** is a 209-way switch; each handler
  stores its value into `g_virDecR2shm` (= `HAL_AUDIO_GetDspMadBaseAddr(2) + 0xE01000`, mapped with
  `MsOS_PA2KSEG1`). Per-decoder base = `SHM + 960*dec`. Simple handlers and their offsets (first 60):
  `0→0xD94, 1→0xE10, 2→0xE14, 3→0xE1C, 4→0xE18, 5→0xE4C, 6..15→0xE68..0xE94, 16/17→0xEC8/0xECC,
  26→0xE38+0xE3C (64-bit, with MsOS_FlushMemory), 28→0xD90, 30→0xE50, 32→0xE54, 33→0xE58,
  34/35→0xE40, 36/37→0xE44, 40..45→0xFB8..0xFEC, 54..59→0xF4C..0xF60`. Handlers 18–25 store
  through a computed address (not yet read).
- **Params 1–4 are NOT flags**: they store `min(value,100)*90` (a gain). My guess "desc[0x10] =
  param 2" was therefore wrong and is withdrawn.
- **Callers** (by function): `HAL_AUDIO_SetDecCmd` (ids 1, 27, 145, 203/204), `HAL_AUDIO_SetDecodeSystem`
  (84), `HAL_AUDIO_DigitalTx_ApplySetting` (12, 13, 51, 76, 79, 154, 159, 192), `HAL_MAD_SetAC3PInfo`
  (0x0, 2, 6–9, 14, 15, 22, 77), `HAL_MAD_SetDTSCommonCtrl` (**48, 49**), `HAL_MAD_SetCommInfo`
  (18, 25, 85, 175, 184–185, 96–98), `HAL_MAD_SetAudioParam2` (1, 2, 3, 4, 5, 7, 25, 33, 82, 83,
  119, 122, 127, 147/152), `HAL_MAD_SetAACInfo` (6, 11), `HAL_MAD_SetWmaInfo` (27), COOK/RA8/XPCM
  setters (40–47, 54–74), `MDrv_AUDIO_Debug_Cmd_Write` (1, 52, 53, 189, 193), `HAL_ADVSOUND_*`
  (22, 86, 103), `HAL_AUDIO_HDMI_SetNonpcm` (50).
- **Address calibration DSP ↔ ARM** (DSP `0x012107`): `p = 0xE1E10 + 960*idx; [p+0x2C8] == 0x12345677`
  is the same magic ARM writes to `SHM + 960*dec + 0x10E8` (`HAL_DEC_R2_init_SHM_param`).
  ⇒ **SHM base in DSP addresses = `0xE0FF0`**, decoder *n* block = `0xE0FF0 + 0x3C0*n`.
  (`HAL_DEC_R2_init_SHM_param` also memsets 0x1C98 bytes at the SHM start and 960 bytes per decoder,
  and writes `+0x10D0=19200, +0x10CC/+0x10C8=8192, +0x10C4=~30, +0x10D4=16, +0x1144=16,
  +0x1184=+0x1190=1`.)
- **Instance pointer**: `r11 = [X+0x414C]`; the only store to that slot (`0x03DF79`) writes back the
  value just loaded, after `memset(instance, 0, 0xAC6C)` and `memset([X+0x4CC8], 0, 0x7E60)`. So the
  instance pointer is initialised somewhere that is not a plain `[r10+0x414C]` store — **K (the
  instance's offset from the decoder block) is still unknown.** Until K is known I cannot say which
  ARM handler (if any) writes `desc[0x10] = instance + 0x7D4`.

### Open
1. Find K: the first writer of `[X+0x414C]` (block copy / table init), or infer it from
   `[X+0x4CC8]`, `[X+0xA124]`, `[X+0xA12C]` against the ARM layout above.
2. Read handlers 18–25 (computed-address stores).
3. `HAL_MAD_SetDTSCommonCtrl` → ids 48/49: a DTS-specific host→DEC write worth naming.
4. Runtime (device is free now, read-only): dump the DEC control block through the kernel's own
   mapping (`g_virDecR2shm`) — the ARM kernel can read what the DSP-side instruments could not.

---

## 8. Where the descriptor really lives (correction of §6) and the exhaustive writer search

Correction: in the decoder task the convention is `r10 = r3 + 0x10000`, `r11 = r3`. The "instance"
of §6 is simply the **task base** `r11`; `desc = r11 + 0x7C4`. The task base is
`r15 = B0 + 0xBA0` (`0x03761C`), and `B0 = [stream_struct + 0x14]` (`0x029A5A`, caller of the decoder
init `0x0375BE`, present only in `dec32_clean.txt`). So the descriptor is in **DSP-private memory**,
not in the host-visible SHM block (`0xE0FF0 + 0x3C0*n`).

A second reader of the same flags exists at `0x03D63C…0x03D657`: tests `desc[0]==1`, `desc[0x10]==1`,
`desc[0x24]==1`, `desc[0x20]==1`.

### Every write to the descriptor found in the whole image
| where | what |
|---|---|
| `0x041C7A` | `desc[0x00] := [task+0x40]` (stream type) |
| `0x03D894`, `0x03D8A7`, `0x03F84E` | `desc[0x00] := r0 / r25` |
| `0x03D8A0` | `desc[0xB4] := 0` |
| `0x03EFB7` | `desc[0x12C] := r24` |
| `0x03F4ED`, `0x03FD4A`, `0x03FE4A`, `0x04004E` | byte store to `+0x7DC` (task base) |
| `0x042241…0x042275` | reset: `desc[0x04..0x3C] := 0` when `desc[0] != [task+0x40]` |

**No instruction in the image sets `desc[0x10]` (`task+0x7D4`) to anything but 0** — checked by:
displacement form (`0x7d4(`), computed pointers (`addi …,0x7c4` → only `0x03E19E`, `0x03EA04`; no store
of `0x10(r23/r28)` follows), stores through the desc pointer, and ARM `Set_SHM_PARAM` (no handler
writes any offset in `0x7C4..0x804` of the host block; the block's low part is not host-written at all).

### Consequence (still a hypothesis about runtime, but now a narrow one)
On this firmware path B of `0x45FD1` cannot run and the gate `0x4618E` cannot pass, unless
`desc[0x10]` is written by a mechanism outside instruction-level DSP code or the simple ARM
parameter channel — i.e. a host→DSP **block copy / IDMA** into the decoder's private memory, or a
command ("CommInfo") handler that I have not located. The two things to look at next are on the
ARM side: `HAL_DEC_R2_SetCommInfo` (reached from `Set_SHM_PARAM` id 29 and `HAL_MAD_SetCommInfo`)
and any routine that copies a parameter block into DEC private memory
(`HAL_AUDIO_SetDecodeSystem`, `HAL_AUDIO_WriteStopDecTable`, `HAL_MAD_SetDTSCommonCtrl`).

---

## 9. The runtime refusal explained in code — "wrong cpuDec change state cmd" (param 0x2000)

The string `0x1412C2` is printed from **one** place: `0x15F37` in the DEC command dispatcher
(`dec_full.bin`). The handler for the state-change command:

```
015cee  r11 = 0xE0000 + 0x1BC8 + 0x78*dec_id          ; comm struct, stride 0x78 (dec_id 0..)
015cf6  r6  = [cmd+0x38]                              ; decInCpudec
015cff  if (r6 != 0) goto 0x15EFC                     ; decInCpudec present → check request
015d03  if (r10 != 0) goto 0x15F21  (ERROR)           ; else: state≠0 requested with no decoder
015efc  r24 = [comm+0x10]                             ; "request pending" flag
015eff  if (r24 != 0) goto 0x15D07 (ACCEPT)
015f03  if (r10 == 0) goto 0x15D07 (ACCEPT)           ; state 0 (stop) always allowed
015f07  goto 0x15F21 (ERROR)                          ; print (…, param=0x2000, val=r10)
015d25  ACCEPT: [comm+0x10] := 0 ; memset(comm+0x10, 4, 4) ; … continue
```
Our recorded runtime line (`MUSE_TASK_r2_state_cmd_reject_20260930`): `type=97, decInCpudec=1,
runState_req=0, dec_id=0, param=2000, val=2`. decInCpudec=1 passes the first test; **val=2 ≠ 0 with
`[comm+0x10] == 0`** is exactly the error branch. `runState_req=0` is `[comm+0x0C]` (requested
state), i.e. **no state request was pending when the "go to state 2" command arrived.**

The comm struct is **DSP-internal** (no ARM code touches SHM offsets 0x11D8…0x1250; no
`Set_SHM_PARAM` handler writes them). Its pending-request fields are written by the cpuDec module
in six places, always as a pair `comm+0x0C := state ; comm+0x10 := 1` then flush:

| site | state written to `+0x0C` | guard |
|---|---|---|
| `0x11E6F/79` | 6 | `[cmd+0x38]==0`, `[r11]==2`, `[r11+0xC]==0` → memset 0x1808 first |
| `0x1814A/4F` | `[r10+0xC]` (from the stream struct) | unconditional in its branch; also `+0x08`, `+0x00 := r16` |
| `0x18764/67` | 5 | — |
| `0x1878E/96` | 5 | — |
| `0x18837/41` | 2 | `[dec+0x00] != 2`, `[comm+0x10]==0` |
| `0x197A3/AD` | 2 | same pattern |

So for DTS the cpuDec issued the state-2 command **without** having gone through `0x18841` /
`0x197AD` / `0x1814F` first. The question narrows to: which path sends (0x2000, val=2) to the DEC
mailbox, and why for DTS it skips the request-registration sites above.

## 10. Where the state command comes from, and what is next

- The dispatcher is a plain function `0x15C51 f(dec_id, cmd, val)` with cases
  `2, 3, 4, 5, 6, 0x2000, 0x2001, 0x2002, 0x2003`; **one caller**: the mailbox pump at `0x00E6CD`
  (the area that reads the `0xB000xx` mailbox registers).
- ARM origin of that mailbox write: `HAL_DEC_R2_SetCommInfo(dec, cmd, a1, a2)` writes
  `0x112E82 (cmd), 0x112E84 (a1), 0x112E86 (a2), 0x112E80 (dec | 1<<8 trigger)` under
  `_s32AUDIOMutexIDMA`, then waits ≤ 0x1F3 × 20 µs for the trigger byte to clear. It is reached from
  `HAL_MAD_SetCommInfo(p1, packed)` (`cmd = packed>>16`, `a1 = packed>>16`, `a2 = packed&0xFFFF`,
  dec via `HAL_AUDIO_Convert_DecId_to_ADECId`) and from `Set_SHM_PARAM` id 29. Callers of
  `HAL_MAD_SetCommInfo`: `HAL_AUDIO_HDMI_SetNonpcm`, `HAL_AUDIO_SetSystem`,
  `MDrv_AUDIO_System_Control`, `MDrv_AUDIO_Debug_Cmd_Write`. (The exact call site that sends
  `0x2000/2` is not yet isolated — the constant is not built as a literal at the call sites.)
- The state-2 registration sites are entries of their own functions:
  `0x18800 f(r3=ptr)`: `memset(0xE0000+0x26B0+0x290*dec, 0, 0x290)`, then
  `if [dec+0x00] != 2 && [comm+0x10] == 0 → comm+0x0C := 2 ; comm+0x10 := 1`;
  `0x187C0`: prints `0x14183F`, calls `0x1760D`; `0x1976A`: same pattern as `0x18800`.
  **Next:** callers of `0x18800` / `0x187C0` / `0x1976A` and the condition that keeps DTS out of
  them while AC-3 enters — that is the fork the whole line has been looking for.

---

## 11. CORRECTION of a three-month-old lead: the "wrong cpuDec change state cmd" error is a teardown race, not the block

Re-read of our own capture `runs/R2_dbg20_dts.log` (2026-09-30) with the state machine now decoded:

```
394812  playCmd 0x84 -> 0xc4 ; dec pause            (end of file / Player.Stop)
394814  change state (reqState:3, runState:3)        pause
394815  playCmd 0xc4 -> 0x0 ; dec stop
394819  change state (reqState:2, runState:2)        state 2 = ready/idle (NOT "play")
394847  playCmd 0x0 -> 0x84 ; dec play ; Re-init ; cpuDec_dtsX_hook/init ok ; 48 kHz
394907  playCmd 0x84 -> 0x0 ; dec stop ; "pcm output stop !!"          (60 ms later)
394943  change state (reqState:2, runState:1)        DSP moved to 1 on its own
394943  Err!! receive wrong cpuDec change state cmd (val=2)           host's late "state 2"
[395391] houseKeeping: dec stop & CLEAR meta Data
```
Before that, lines 150–162 show **DTS decoding normally** (`type<97> cmd<4> play=1 … state=3,0(9)`,
`frmCnt` 0x0256→0x028D, ES/PCM counters running). Across the whole capture: 29 accepted state
changes, exactly **one** rejection, and it is in the stop/teardown sequence. AC-3: 19 accepted, 0
rejected — but AC-3's capture does not contain the same pause→stop→play→stop sequence.
So the rejection (dispatcher `0x15C51`, `comm+0x10 == 0`) is the host asking for "ready" after the
DSP has already torn the decoder down. `FINDING_dts_cpudec_state_cmd_20261001.md` called this
validator "the best patch candidate in the project" and read `val` as the discriminator — both
are withdrawn: it is not where DTS output is lost.

## 12. What the `0x4618E` gate really is, and the honest state of the line

Re-reading `0x4618E` with the today's structures: it zero-fills two output regions of
`[S+0x38]*4` words at `[S+0xF8]` / `[S+0xFC]`, copies `[S+0x30]` words with a fixed-point gain
(`shift 0x12` = unity, or `[S+0x1C]` when `[S+0x30]==1`), and — when `[S+0x30]==0` and
`halfword[S+0x16C]==0` — writes the markers `0x7FFE`, `0x8001` into both rings. Those are the
DTS core-frame sync words. I.e. this is the **non-PCM (raw DTS) output writer for the two output
rings**, and it needs `S+0x28 == 1 && S+0x2C == 1`, which needs `desc[0x10] == 1` (§6–§8), which
**no instruction in this firmware and no host parameter ever sets**.

Why the earlier one-instruction patches were null (P-A at `0x45FF5`, H1 `0x461A8`, H3' `0x4625C`):
the body needs the reader descriptor copied on path B (`S+0x00..0x24 := *desc[0x38]`, then
`[S+0x30]`, `[S+0x34]`, `[S+0x38]` filled). Forcing only the flags leaves `[S+0x38] == 0` (nothing
to copy) and `desc[0x38] == 0` (no reader state) — which is exactly "bursts with wrong cadence /
AVR does not lock" that P-A produced on 09-13.

**Model of the block (consistent with every observation so far, still a model):** the DTS raw-out
path is compiled in, but its enable (`desc[0x10]`) and its reader descriptor (`desc[0x38]`) have
no producer in this build. Decode works, PCM out works, raw-out never arms.

### What would settle it
1. Static: find any writer of `desc[0x38]` (`task+0x7FC`) with the task base — the scan in §8
   covered displacement/computed forms only for `0x7D4`; `0x7FC` had many hits under *other*
   bases that were not resolved.
2. Static: in a DTS-enabled build of the same MS12 family (Xiaomi m7632 / OnePlus dumps,
   `andreock/mi_tv_a2_tarzan`) check whether `aucode_adec_r2_MS12V22.bin` contains a store to
   `task+0x7D4`/`+0x7FC` at the corresponding site — a real differential at the decoder level,
   not the host level that TCL comparisons exhausted.
3. Runtime (read-only, device free): none of the DSP-private fields is reachable from Android;
   no safe runtime probe exists for this question.

## 13. Second decoder build on the same device — same gate, same absence

`BACKUP_20260914_0717/DEVICE_aucode_adec_r2.bin` (2 736 372 B, the non-MS12V22 decoder also shipped
on the TD98) contains the same code byte-for-byte at shifted addresses:

| function | ours (`dec_full.bin`, MS12V22) | alt (`aucode_adec_r2.bin`) | Δ |
|---|---|---|---|
| arm/disarm `0x45FD1` | `0x45FD1` | `0x50DC8` | +0xBDF7 |
| gate `0x4618E` | `0x4618E` | `0x50F85` | +0xBDF7 |
| IEC builder `0x45D07` | `0x45D07` | `0x50AFE` | +0xBDF7 |
| descriptor reset | `0x42241` | `0x4D038` | +0xADF7 |
| dispatcher `0x15C51` | `0x15C51` | `0x15BD8` | −0x79 |
| error string | `0x1412C2` | `0x1CE84F` | — |

Byte scan for 4-byte stores (`op EF/EE/EC/ED`, displacement `0x7C4/0x7D4/0x7FC`) in the alt build:
`EC 7D4` ×2 — one is the reset block (`0x4D044`), the other (`0xC1ACC`) is an element of an
unrelated array with stride 0x3C (`…0720, 075C, 0798, 07D4, 0810…`). No new writer of
`desc[0x10]`. Caveat: this is a byte scan, not a disassembly of the alt build.

So both decoder images on the device carry the raw-DTS output writer with its enable flag left
without a producer. (Note the word index of `desc[0]` inside the decoder base is
`0x1360/4 = 0x4D8` and `desc[0x10]` is `0x4D9` — numerically the same indices as the ARM-side
`AV+0x4D0/4/8` licence words from the September IPAUTH work; whether the host copies a word array
into the DEC block at that index is **unverified** and is the most direct thing to check next in
`utpa2k.ko`.)

## 14. Third build: OnePlus TV decoder (`r0rt1z2-dumpyard/oneplus_dubai_dump`) — code identical

Fetched `vendor/lib/utopia/audio_bin/aucode_adec_r2_MS12V22.bin` (1 967 540 B, blob
`3c34169d…`) into `C:\firmware_temp\donor_oneplus_dec\` (untrusted data, only byte-read).

| item | ours | OnePlus | note |
|---|---|---|---|
| arm/disarm `0x45FD1` | `0x45FD1` | `0x4399F` | −0x2632 |
| gate `0x4618E` | `0x4618E` | `0x43B5C` | function length 445 B in both |
| IEC builder `0x45D07` | `0x45D07` | `0x436D5` | |
| descriptor reset | `0x42241` | `0x3FC13` | |
| error string / `dtsX_hook` / `Invalid Spdif license` | `0x1412CF` / `0x148379` / `0x144904` | `0x13EDC7` / `0x145685` / `0x142115` | |

Byte diff of the two functions: arm/disarm 445 B → **19 differing bytes**, gate 370 B →
**4 differing bytes**, and every one of them is the low byte of a relative `jal` target or of an
address constant (`c2 74 0c 0a` ↔ `c2 3e 0c 0a`, `03 c7 22 d0` ↔ `03 c6 ec d0`, …). Store scan
(`EF/EE/EC/ED` × `0x7C4/0x7D4/0x7FC`): same picture as ours, no extra writer of `desc[0x10]`.

### Consequence — the "castrated in our build" model is weakened
The gate logic and the absence of a visible writer for `desc[0x10]` are **the same in another
vendor's decoder**. Two readings remain:
- (a) the flag is set through a mechanism that is not a displacement store anywhere (computed
  address, or a block copy into decoder-private memory) — identical in all builds, and what differs
  between a DTS-passing and a non-passing device is *data supplied at runtime*; or
- (b) `0x4618E` is not the S/PDIF DTS path at all (it may be a legacy / alternate raw-out), and
  the S/PDIF non-PCM writer lives elsewhere — the SND-side `SDO_SpdifPacker` already named on
  09-07 is the natural next candidate.
What is **not** supported any more: "our build simply lacks the producer that other builds have".

## 15. The SND processor is where the builds actually differ

OnePlus `vendor/lib/utopia/audio_bin/aucode_asnd_r2_MS12V22.bin` (1 839 592 B; ours
`DEVICE_aucode_asnd_r2_MS12V22.bin` 1 839 920 B, Δ 328 B):

- 1 676 480 differing bytes in the common prefix (**91.1 %**); 65 clusters; the first kilobytes
  differ in single bytes at a 0x100-periodic pattern (load-base / padding style differences).
- Blocks are **shifted**: our `0x60000` block is at `0x6036F` in OnePlus (+0x36F), our `0x100000`
  block at `0x100461` (+0x461) — a different build, not relocated-identical code.
- Symbol-ish strings present in both but moved: `SDO_SpdifPacker*` ours `0x183402…0x183763` →
  OnePlus `0x183326…0x183687` (−0xDC); `nonpcm` `0x126EBE/0x126EFD` → `0x127123/0x127162`;
  `DTS`/`dts` strings around `0x1041CA, 0x1062B3, 0x12ADF7…` → `0x10462B, 0x106714, 0x12B047…`.

So, at DSP level, the DEC code is common across vendors while the **SND firmware is a genuinely
different build per vendor**. The S/PDIF non-PCM packer (`SDO_SpdifPacker`) lives on the SND side
(named 2026-09-07). Next: disassemble the OnePlus SND image with the existing AEON tooling
(`SND32_DumpAll` → reachability filter) and compare the non-PCM / `SDO_SpdifPacker` path with
`aeon_validate/snd_work/snd33_realcode.txt`.

## 16. 2026-12-28 — §15 is corrected: the SND builds are the same code, and the old SND listing was 81 % empty

### 16.1 Tooling defect (affects every earlier SND-side conclusion)

`aeon_validate/snd_work/snd32_clean.txt` (293 718 instructions) was produced by `SND32_DumpAll`,
which only **reads instructions that already exist** — and on a raw binary with no entry points the
Ghidra analyzer reaches about one fifth of the code. Measured on the code region `0xB03C..0x126000`:
**403 550 of 497 988 bytes (81.0 %) had no instruction at all**. The old reachability-filtered
`snd33_realcode.txt` (253 507 addresses) therefore rested on a fragment — and 3 869 of its
addresses are *mis-aligned artefacts* (instructions the analyzer created at wrong boundaries).

Example: the real instruction `bg.addi r3,r3,0x6ea0` (the reference to
`[SPDIF] spdif ISR: fs:%d(%d), nonpcm_sel:%d, state:%d, owner:%d`) sits at file offset `0x00E34F`
and had **no listing line**. The whole S/PDIF block was missing from every SND analysis so far.

Working recipe (new, reproducible — `tools/aeon/gh_snd_fresh.bat`):

1. import **with `-noanalysis`** into a **new** project folder/name and run the self-disassembling
   sweep `SND33_DumpAll.java` (it calls `disassemble()` itself). A program that was analysed
   before is *not* usable: its stale mis-aligned instructions block the correct decode and leave
   ~140 short holes (446 bytes) in the code region.
2. Java scripts load only from `C:\Users\k0994\ghidra_scripts\` on this machine (`-scriptPath`
   fails with "Failed to get OSGi bundle").
3. Extract with `tools/aeon/extract_log.py`, filter with `tools/aeon/aeon_reach_diff.py reach`.
   Seeds = direct `jal` targets ∪ instruction after a return ∪ stack-frame prologue
   (`bn.addi r1,r1,-N` / `bt.addi r1,-N`) — ISRs are never a `jal` target.
   `bt.trap 0xN` (`80xx`) is a 16-bit register **push**, not a trap.

Result (`aeon_validate/snd_op_work/`):

| file | instructions | notes |
|---|---|---|
| `snd_ours34_full.txt` | 590 077 | code-region holes: 1 byte |
| `snd_op34_full.txt` (OnePlus) | 590 191 | code-region holes: 5 bytes |
| `ours_realcode.txt` | **486 796** | superset of the old 253 507: 249 638 shared, **237 158 new**, 3 869 old-only artefacts |
| `snd_op_realcode.txt` | 484 918 | |

### 16.2 The two SND images are the same source at adjacent revisions

- Strings (≥ 6 chars): ours 2 967 unique, OnePlus 2 945; **2 902 common**. Only-ours (65) is
  almost entirely the `cpu_sound` CLI and `show_mips`; only-OnePlus (43) the
  `dmx_input_is_from_mchBuf` debug plus renamed `L0_dirty_sndProc_in_spkDmx` buffers. **Every
  DTS / S/PDIF string exists in both** (669 DTS-ish hits in each SND, 17 in each DEC).
- The 91 %-different bytes of §15 are an **address shift**, exactly as with the DEC images: the
  same strings move by +0x260…+0x27E, code by a piecewise-constant shift.
- Normalized instruction diff (`aeon_reach_diff.py diff`: branch targets relativised, call targets
  and address-building immediates masked, load/store displacements counted separately):
  **436 387 of 486 796 instructions aligned** (89.6 %); 3 021 aligned pairs differ in a data
  displacement (struct layout moved), 29 015 in address constants only; 1 982 hunks with an
  opcode/register/size change (50 409 instructions), concentrated where the `cpu_sound` module and
  re-compiled functions live. The reviewed "structural" differences inside shared functions are
  **register-allocation differences** (`r12↔r11`, `r14↔r15`, `bn.sfnei+bn.bf` vs `bg.bnei`) with
  identical constants — a different compiler pass over the same source, not different logic.

### 16.3 The S/PDIF output path is identical in both builds

- MMIO page `0xB000`: the audio-out register block **`0xB0000800…0xB0000878` uses the same 25
  registers in both builds**. Page-level differences are outside it (ours also `0xB0000C00`,
  `0xB0000C08`; OnePlus also `0xB0000C2C`).
- S/PDIF ring: ours `0xD72000..0xDD8000` (span `0x66000`), OnePlus `0xADC000..0xB42000` (same
  span). All **14** code sites that build base or limit pair one-to-one and have **zero**
  structural differences. HDMI buffer likewise `[0xDD8000,0xF7C000,0xFA4000]` vs
  `[0xB42000,0xCE6000,0xFA4000]` — same sizes, different placement.
- 103 code sites build a `0xB00008xx` address: 83 have an instruction-identical neighbourhood
  (the S/PDIF ISR / debug functions at `0xE2D6…0xE5xx`, the ring driver `0xC49D…0xD050`, the
  `0x804/808/824/828` function at `0xF4xx`); the other 20 sit in functions that were re-compiled
  (two reviewed by hand as pure register renaming — boot/init `0xB2D3…0xB5B2` and `0x176EE`;
  eighteen not individually proven equivalent). Of the 20, six touch S/PDIF registers
  (`0x814`/`0x848`/`0x858`: `0xB348, 0xB3C1, 0xBF7D, 0xC4A1, 0x169D9, 0x1873A`), the rest HDMI.

Facts read from the complete listing (ours): `0xC49D` = S/PDIF ring check/reset
(`[0xB000814]` write ptr, `[0xB00080C]` read ptr, `[0xB000854] & 0xA` must be set, reset writes
`0xD72000` into the software pointers); `0xB000814` low nibble = fs index into the table at
`0x127B80` (15 rates, entries = fs×2 bytes/s), bits 4–15 = PCM fs index, then `nonpcm_sel`,
`state`, `owner`; `0xB000840…0xB000858` = S/PDIF registers, `0xB00085C…` = HDMI.

### Consequence

A OnePlus SND image is **not a donor for DTS over S/PDIF**: its S/PDIF driver, ring, ISR and
register set are the same code as ours, and its memory layout differs (ring, buffers, struct
offsets +0xC), so it could not be transplanted either. What the complete listing changes is the
*analysis* side: the SND non-PCM path can now be traced for real — the next step on this line.

Scope: two SND images compared as code + strings; runtime data (OTP/licence, host parameters)
is not covered by this comparison.

### 16.4 The DEC listings are sound (checked the same way)

Fresh `-noanalysis` sweeps of the three decoder images (`snd_op_work/dec_ours35_full.txt`,
`dec_op35_full.txt`, `dec_alt35_full.txt`): 637 193 / 632 399 / 884 197 instructions. Ours has
only **5 203 uncovered bytes (0.26 %**, runs of 1–3 bytes) and **zero** same-address decode
differences against `dec32_clean.txt` (the two listings differ only in ~6 000 addresses of local
desync, 1 %). Re-verified on the complete listings: the gate's single caller `0x041289`, the arm
call `0x041283`, the dispatcher call `0x00E6CD` (OnePlus `0x03EC55/0x03EC5B`, alt
`0x04C07A/0x04C080`), and the negative that `desc[0x10]` (`+0x7D4`) has **only the zeroing
writer** in ours and OnePlus; the alt build has one extra *reader*
(`0x0B1F7B lwz r25,0x7d4(r10)`) and a second zero-store (`0x0C1ACC`), still no non-zero writer.
The §1–§14 conclusions therefore stand; only the SND-side statements needed correction.
