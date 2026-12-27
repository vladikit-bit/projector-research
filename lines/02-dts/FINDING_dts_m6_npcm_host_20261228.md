# FINDING 2026-12-28 — DTS M6 NPCM: продовження обірваного ланцюжка (хост + регістр 0xB0000870)

Продовження сесії ZCode `sess_4bc96f32-…`, перерваної о 00:51:50 через `Insufficient Start Plan balance`.
Виключно статична робота: `utpa2k_stock.ko` (ELF32 ARM, 25 381 336 Б), `dec_ours35_full.txt` (637 193 інстр.), `snd_ours34_full.txt` (590 077 інстр.), `libutopia.so`, `%TEMP%\utpa_funcs.json`, `%TEMP%\utpa_setshm_summary.json`. Пристрій не чіпали (на момент перевірки TCP ADB 5555 відхиляє з'єднання, 10061; ping 192.168.0.103 працює).

Позначення: **[VERIFIED BY BINARY]** — безпосередньо з інструкцій/таблиць; **[STRONG INFERENCE]** — один логічний крок між підтвердженими фактами; **[HYPOTHESIS]** — не доведено.

---

## 1. Підтверджено ланцюжок DSP (DTS M6 NPCM type)

**[VERIFIED BY BINARY]** `dec_ours35_full.txt`:
- `0x0298ED`: `movhi r12,0xe0; addi r12,r12,0x1e10; add r12,r24` → `r12 = 0xE1E10 + 0x3C0*idx` (за §7 FINDING, DSP-база SHM = `0xE0FF0` ⇒ `0xE1E10 = 0xE0FF0 + 0xE20`); `0x029914` перевіряє magic `0x12345677` (`[r12+0x2C8]`) — «ARM ініціалізував блок».
- `0x029900/0x029904`: стартове `[M6+0x190] = 1`, `[M6+0x18C] = 1` (тип за замовчуванням = **1**).
- `0x02A08B/0x02A08E`: `[M6+0x18C] = [r12+0x50]` (type A); `0x02A092/0x02A095`: `[M6+0x190] = [r12+0x54]` (type B). З урахуванням `+0xE20`: **`0xE70` (type A)** і **`0xE74` (type B)**.
- `0x02A42B` → `jal 0x12250(r3=[M6+0x190], r4=[M6+0x188])` (output B); `0x02A44A` → `jal 0x12188(r3=[M6+0x18C], r4=[M6+0x188])` (output A).
- `0x012188`/`0x012250`: при `type == 2` пишуть `0xB0000870` `(x & ~0x4D) | 0x40 | (enc<<2)` (A) / `(x & ~0xB1) | 0x80 | (enc<<4)` (B); при `type != 2` — `| 0x0C` / `| 0x30`. Обидва перевіряють `byte[0xB0000016]` перед записом.
- рядок `DTS M6 %d: NPCM type=%d,%d enc=%d, es=%d, by_tc=%d, bp=(%d, %d)` підтверджено за адресою **файлового зміщення `0x146988`** у `mst_codec_r2_MS12V22.bin` (`0x02895B: movhi r3,0x14; 0x02895F: addi r3,r3,0x6988`) — отже в цій IMAGE `movhi+addi` формує саме файлове зміщення рядка.

**[VERIFIED BY BINARY]** `utpa_setshm_summary.json` + §7: у `HAL_DEC_R2_Set_SHM_PARAM` **id 9 → `0xE70`**, **id 7 → `0xE74`** (dec-блок = `g_virDecR2shm + 0x3C0*dec`).

---

## 2. Хост: повний розбір `HAL_MAD_SetAC3PInfo` (виправлення до хендоффу)

**[VERIFIED BY BINARY]** Таблиця переходів `HAL_MAD_SetAC3PInfo` @ `0x463F50` (25 записів, `arg0 = 5..29`, прочитана безпосередньо з `utpa2k_stock.ko`, VA == file offset для `.text` у незлінкованому .ko):

| arg0 | Target | Що пише |
|---|---|---|
| 5 | `0x464000` / `0x464288` | DEC **id 6** = norm(arg1) (0/1) |
| **6** | `0x464028` | DEC **id 7** = **0 / 1 / 2** за norm(arg1) = 0 / 1 / 3 (`0x4642D4`, `0x4642FC`, `0x464334`) |
| 7 | `0x46407C` | DEC **id 27** = значення з switch-таблиці (тип(frame)?), default 2048 |
| 8 | `0x46409C` | DEC **id 22** = norm(arg1) |
| **9** | `0x4640B4` | DEC **id 13** = norm(arg1), `dec = uxtb(arg2)` — **НЕ id 9!** |
| 13 | `0x464118` | `HAL_AUDIO_AbsWriteMaskByte(16/0, 16/0)` |
| 14 | `0x46414C` | `FLAG_HDMI_AC3_IN_SE` = 1 при norm(arg1)==1 |
| 15 | `0x46413C` | DEC **id 2** = norm(arg1) |
| 17 | `0x464168` | DEC **id 2** = 100 |
| 19 | `0x464178` | DEC **id 8** = norm(arg1) |
| **20** | `0x464198` | DEC **id 9** = norm(arg1) (`0x4641A8`, потім `(9,1,r5)`) |
| 21 | `0x463FB4` | `g_AudioVars2+0x34/+0x35` + DEC **id 77 / id 14** |
| 23 | `0x463FE0` | DEC **id 15** = norm(arg1) |
| **29** | `0x4641C0` | SND **id 108** = `clz(norm(arg1)-1)>>5` (тобто 1 iff norm(arg1)==1) |

**Виправлення до хендоффу ZCode:** припущення «case 9 → id 9» хибне. Реальний записувач **id 9 (`0xE70`) — case arg0=20**; **id 7 (`0xE74`) — case arg0=6**. Аргумент `arg1` нормалізується в `0/1` (`cmp r5,#0; movwne r5,#1`) і для id 7 має значення `0/1/2` (вхід `0/1/3`).

**[VERIFIED BY BINARY]** Вичерпний пошук усіх викликів `HAL_DEC_R2_Set_SHM_PARAM` із `r0=7` або `r0=9` у всіх 17 624 функціях кешу:
- **id 9**: єдиний записувач — `HAL_MAD_SetAC3PInfo` case 20.
- **id 7**: `HAL_MAD_SetAC3PInfo` case 6 та `HAL_MAD_SetAudioParam2` @ `0x45D914` (`r5==1` → `(7,1,1)`).

**[VERIFIED BY BINARY]** Викличники `HAL_MAD_SetAC3PInfo`:
- `HAL_MAD_SetAC3Info` (`0x4645D4`): перетворює `arg0=6 → 6`, `arg0=5 → 5`, передає `arg1/arg2` далі; до нього веде `MDrv_AUDIO_SetAC3Info` → `_MApi_AUDIO_SetAC3Info` (Utopia vtable `AUDIOOpen` @ `0x3FF3B0/0x3FF3E8`).
- `_MApi_AUDIO_SetAC3Info` / `_MApi_AUDIO_SetAC3PInfo` → `UtopiaIoctl(h, 0x8C=140 / 0x8D=141, &{arg0,arg1,arg2})` (підтверджено також у `libutopia.so` @ `0x347BA8` / `0x347CB4`, ARM-режим, не Thumb).
- `HAL_AUDIO_HDMI_SetNonpcm` (arg0=13), `_MApi_AUDIO_Initialize` / `_MApi_AUDIO_SetSystemInfo` / `MDrv_AUDIO_Debug_Cmd_Write` (arg0=21), `_MApi_AUDIO_OpenDecodeSystem` (arg0=16).
- **Жоден внутрішній викличник у `.ko` не передає `arg0=20`** ⇒ id 9 (`0xE70`) може бути записаний лише через ioctl 141 з userspace. Прямих `bl`-викличників `MApi_AUDIO_SetAC3Info/PInfo` у наявних `.so` не знайдено (досягнення через vtable/function-pointer ⇒ статична досяжність **невизначена**, за правилом §3 arm-ko-forensic).

**[STRONG INFERENCE]** Той самий булівський «is-AC3» присутній і на SND-стороні: `HAL_AUDIO_SPDIF_ApplySetting` @ `0x4468D8` обчислює `r8 = clz([g_AudioVars2+0x4F4] - 5) >> 5` (= 1 для AC3(5), 0 для DTS(9)) і пише **SND param 110 (`0x6E`) → SND SHM `0xF8`**, єдиний відомий codec-discriminator LKM; is-DTS-парного прапорця немає (§10 arm-ko-forensic). Чи є `arg1` викликів `SetAC3Info/PInfo` тим самим значенням — не доведено.

---

## 3. КЛЮЧОВЕ ВИПРАВЛЕННЯ: `0xB0000870` не сигнал DEC→SND

**[VERIFIED BY BINARY]** У хендоффі ZCode зазначено «SND читає `0xB0000870` в одному сайті (`0xD093`)». Це **помилка**:
- `snd_ours34_full.txt` `0x00D093/0x00D09A/0x00D0A1`: у функції налаштування частоти S/PDIF (початок `0x00CF86`), яка читає `[0xB0000814]` (нижні 4 біти = індекс частоти), порівнює `[r3+0x1c]` з частотами `0x15888/0x1F400/0x2B110/0x2EE00`, маскує `[0xB0000854] &= ~0x5F`, обнуляє `[0xB0000850]`, ставить покажчики кільця `0xDD8000`, — **`0x00D0A1: bn.sw 0x0(r26),r24` ПИШЕ** `(r24 & 0xFFFF)` у `0xB0000870` (додатково `[r3+0x38] = r24` @ `0x00D097`). `r24` — результат `divs` + корекції з `[0x251194+0x14]`, тобто **16-бітний дільник/тактовий параметр**, а не прапорець типу кодека.
- Єдині читання `0x870` у SND: `0x00E1EC` (`lwz r8,0x870(r11)`, формат `"minDelay: [spk:%d(%d,%d,%d), enc:%d..."` за файловим зміщенням `0x126E53` у `mst_snd_r2_MS12V22.bin`) та `0x00E6A6` — **обидва для debug-друку** (`jal 0x10786E`).
- Інші звернення SND до `0x870`: записи в boot/init `0x00B3DD`, `0x00B708`, `0x00B8BE`, `0x00BCB6`, `0x016468`, `0x0FFDA9`, `0x1683F9`; читання `0x1005B5`.

**Наслідок:** гіпотеза «DEC виставляє `type == 2` у `0xB0000870`, а SND це читає й формує DTS IEC61937» **не підтверджується**: у SND немає жодної керуючої гілки за цим регістром. Натомість `0xB0000870` — **спільний регістр**, куди DEC пише біти типу/enc (`0x12188`/`0x12250`), а SND при зміні частоти перезаписує молодші 16 біт своїм дільником. **[HYPOTHESIS]** Можлива колізія записів (SND затирає біти 6/7 DEC) потребує перевірки порядку виконання, чого статично не встановити.

---

## 4. Що залишається відкритим і найінформативніший наступний крок

1. **[HYPOTHESIS → перевірити]** Які значення `arg1` передаються у `SetAC3Info(arg0=6)` / `SetAC3PInfo(arg0=20)` для DTS vs AC3 (тобто чи лишається DEC NPCM type = 1 замість 2 для DTS). Статично з `.ko` невизначено (vtable/UtopiaIoctl 140/141). Найпряміший шлях — прочитати DEC SHM `0xE0FF0 + 0x3C0*n + 0xE70/+0xE74` під час реального DTS-відтворення через `/proc/utopia_mdb/audio` (read_dsp_sram_type=1, root), попередньо відновивши TCP ADB на проєкторі.
2. **[HYPOTHESIS → перевірити]** Чи впливає перезапис `0xB0000870` з SND `0xD0A1` на біти, виставлені DEC `0x12188`/`0x12250` (порядок/часове вікно).
3. Не змішувати цей ланцюжок із уже доведеною лінією 02: гейт `0x4618E` ← `desc[0x10]` у DSP-приватній пам'яті (§8) і SND `is-AC3` прапорець `0xF8` (`0x6E`, §10) залишаються окремими фактами; жоден із них поки не поєднаний із DTS M6 NPCM type каузально.

---

*Складено 2026-12-28 статичним аналізом; жодних змін прошивки чи пристрою. Виправлення до `SESSION_20261228_HANDOFF.md`: case 9 → id 13 (не id 9), id 9 пише case 20; `0xB0000870` SND пише (не читає) у `0xD0A1`; назва повного SND-лістингу `snd_ours34_full.txt` (не `snd_ours334_full.txt`).*
