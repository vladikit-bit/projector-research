# FINDING — 2026-12-27: where Dolby Vision gets the display's capabilities (static + read-only adb)

Question: does the DV engine map to a description of *this* panel, or to a stock placeholder?
Method: `nm` + NDK `llvm-objdump` on `backup_20261003/kdrv_dolby_vision.ko` (ELF32 ARM, 940
symbols), string search in `mik.ko`, and read-only `cat`/`grep` on the device. Nothing written.

## 1. Six different "peak luminance" values exist on the device

| Value | Where | Read by |
|---|---|---|
| 400.0 | `InitTgtSigEnv` / `InitTgtSigEnv_v31p` / `InitDmCfg_v31p` constant `0x01900000` | DV algorithm default |
| 400 / 2400 / 4000 / 8000 | `DisplayTbl` (rodata, 140 B) + `DisplayIdxTbl` (bss, 50 slots, filled by `DoVi_InitializeAndLoadTargetBin`) | preset target displays, from the target bin |
| 100 (Med 50, Min 0.05) | `[CFD] MaxLuminance/MedLuminance/MinLuminance` in the **active panel INI** `CAFH016A_V3_60P_LVDS_JEIDA_SYNC_SPI.ini` | `mik.ko` (contains `HdrPanelNits`, `CustomerColorPrimaries`, `MedLuminance`) |
| 399 | `[CFD] HdrPanelNits` in the same INI | `mik.ko` |
| 281 | `dolby_factory.cfg` `[Global] Tmax` | **no vendor binary contains `TPrimaries`** — the UCF target block has no reader |
| 340.5 | `HDR.ini PanelMaxLum` | not traced |
| 500 / 0 | Android `HdrCapabilities` (dumpsys) | Android apps |

None is a measurement of this projector.

## 2. The panel INI colour block is a textbook placeholder

```
[CFD]  Rx=32000 Ry=16455  Gx=15000 Gy=30000  Bx=7500 By=3000  Wx=15635 Wy=16450   (×50000)
       MaxLuminance=100  MedLuminance=50  MinLuminance=500(×0.0001)  CustomerColorPrimaries=0
```
i.e. R(0.640,0.329) G(0.300,0.600) B(0.150,0.060) D65 — generic values, not an LCD projector's
gamut. Black level 0.05 nits is implausible for a transmissive LCD projector.

## 3. How target config reaches the algorithm

- `GetDisplay(i≤49)` → `DisplayIdxTbl[i]`; `GetPrimaries(i≤18)` → `V8PrimartTbl` (20 × 32 B).
  Despite the name, `V8PrimartTbl` does not contain xy coordinates (values 0.6/1.2/1.25/2.4/3.2
  in 16.16) — probably per-target trims. **Not verified.**
- `InitTgtSigEnv` builds defaults (1920×1080, 400.0, D65 via `GetPrimaries`, EOTF=2).
- `commit_target_config` copies a caller-supplied config (offsets +0x0..+0xb0: luminances,
  9 × 16-bit primaries/white values at +0x7c..+0x9c) into the DM register table. The caller is
  outside this driver (`MApi_DV_*` are exported to `mik.ko`).

## 4. What this does and does not establish

- Established: the device-side description of the display is stock placeholder data, and the
  only proven live reader of it is `mik.ko` via the panel INI `[CFD]` block.
- NOT established: which `[CFD]` keys feed the DV path (vs HDR10), whether `CustomerColorPrimaries=0`
  means "use Rx..Wy" or "use D65", and the projector's real gamut / black level. The 27 %
  desaturation being *caused* by this is a hypothesis, not a finding.

## 5. Cheap next steps

1. Read-only: capture `MI_CFD_INFO` / `E_MI_DISP_PARAMTYPE_HDR_SET_ATTR` log lines
   (`mik.ko` prints `bOutputMaxLuminance`) while DV plays — shows which value is live.
2. Measure the panel (white/black nits, a few saturated patches) — a meter or a calibrated
   reference frame via `measure_frame.py`.
3. Only then edit `[CFD]` in the active panel INI (backup first; `/vendor` writability must be
   re-tested — see ROLLBACK.md).
