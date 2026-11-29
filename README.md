# GT Grenade Trajectory — UBGL Launch Speed Fix

Unofficial patch for **GT Grenade Trajectory** for **S.T.A.L.K.E.R. Anomaly 1.5.3**.
It fixes the grenade trajectory being displayed incorrectly when using an underbarrel grenade launcher.

Original mod: [GT Grenade Trajectory 1.5.3 on ModDB](https://www.moddb.com/mods/stalker-anomaly/addons/gt-grenade-trajectory-153)

---

## English

### Problem

The original mod calculated the grenade launch speed only from the weapon section.
Many Anomaly rifles (for example HK416, G36, AEK, SIG550) have `launch_speed = 0` and no `grenade_vel` in their own section, while the engine takes the speed from the installed underbarrel launcher section:

- `wpn_addon_grenade_launcher` — GP-25/GP-30, `grenade_vel = 77`
- `wpn_addon_grenade_launcher_m203` — M203, `grenade_vel = 76`

As a result the mod used a speed of `0`, the formula became `velocity = direction * 0`, and the whole trajectory collapsed at the muzzle.

### What the patch changes

- reads `grenade_vel` from the installed grenade launcher section found via `grenade_launcher_name`;
- for permanent launchers (for example Groza) uses `grenade_vel` from the weapon section;
- for standalone launchers (RPG-7 / RG-6) still uses `launch_speed`;
- `ammo_grenade_vel` from the grenade ammo section still has the highest priority, matching the engine;
- ignores zero values instead of using them as a valid speed.

### Affected launchers

The fix works for all standard Anomaly underbarrel grenade launchers (GP-25/GP-30, M203) and for any modded UBGL that follows the same config format. Hand-thrown grenades (F-1, RGD-5) are not affected. RPG-7 and RG-6 behaviour is unchanged.

### Installation (Mod Organizer 2)

1. Install the original **GT Grenade Trajectory**.
2. Install `GT_grenade_trajectory_UBGL_fix.zip` with MO2.
3. In the left mod pane, place **GT_grenade_trajectory_UBGL_fix below GT_grenade_trajectory** — lower in the list means higher priority.
4. Fully restart the game (script files are loaded only at startup).

Download: see [Releases](https://github.com/knyaz-ostrov/GT-grenade-trajectory-UBGL-fix/releases/latest).

### Troubleshooting

On every weapon change the script writes one diagnostic line to `appdata\logs\xray_*.log`:

```
[GT_UBGL_fix] sec=... status=... grenade_mode=... launcher_sec=... speed=... src=...
```

- If you do not see this line at all, the patch is not loaded: move the fix **below** `GT_grenade_trajectory` in the MO2 left pane and restart the game completely.
- If `src=fallback`, the launcher section was not found in the configs and the speed falls back to `76` m/s so the trajectory is still drawn.

### Changelog

- **v1.1.0** — the launch speed can no longer be empty: a missing value previously hid the whole trajectory. Added the diagnostic log line.
- **v1.0.0** — first release.


### Compatibility

- S.T.A.L.K.E.R. Anomaly 1.5.3 (xray-monolith engine).
- Does not modify weapon configs; only one script is replaced.
- If a third-party UBGL has no `grenade_vel` anywhere, there is no correct speed to use — the mod will hide the line instead of drawing a wrong one.

---

## Русский

### Проблема

Оригинальный мод вычислял скорость вылета гранаты только по секции оружия.
У многих винтовок Anomaly (например, HK416, G36, AEK, SIG550) в собственной секции стоит `launch_speed = 0` и нет `grenade_vel`, тогда как движок берёт скорость из секции установленного подствольного гранатомёта:

- `wpn_addon_grenade_launcher` — ГП-25/ГП-30, `grenade_vel = 77`
- `wpn_addon_grenade_launcher_m203` — M203, `grenade_vel = 76`

В итоге мод использовал скорость `0`, формула превращалась в `velocity = direction * 0`, и вся траектория «схлопывалась» у ствола.

### Что изменено

- скорость читается из `grenade_vel` секции установленного подствольника, найденной через `grenade_launcher_name`;
- для несъёмных гранатомётов (например, «Гроза») используется `grenade_vel` из секции оружия;
- для обычных гранатомётов (РПГ-7 / РГ-6) по-прежнему используется `launch_speed`;
- `ammo_grenade_vel` из секции гранаты сохраняет наивысший приоритет, как в движке;
- нулевые значения игнорируются и не считаются корректной скоростью.

### На какие гранатомёты влияет

Правка работает для всех стандартных подствольных гранатомётов Anomaly (ГП-25/ГП-30, M203), а также для модовых подствольников, оформленных по той же схеме конфигов. Ручные гранаты (Ф-1, РГД-5) не затрагиваются. Поведение РПГ-7 и РГ-6 не меняется.

### Установка (Mod Organizer 2)

1. Установите оригинальный **GT Grenade Trajectory**.
2. Установите `GT_grenade_trajectory_UBGL_fix.zip` через MO2.
3. В левой панели модов поставьте **GT_grenade_trajectory_UBGL_fix ниже GT_grenade_trajectory** — чем ниже в списке, тем выше приоритет.
4. Полностью перезапустите игру (скрипты загружаются только при старте).

Скачать: см. [Releases](https://github.com/knyaz-ostrov/GT-grenade-trajectory-UBGL-fix/releases/latest).

### Если траектория не появилась

При каждой смене оружия скрипт пишет одну диагностическую строку в `appdata\logs\xray_*.log`:

```
[GT_UBGL_fix] sec=... status=... grenade_mode=... launcher_sec=... speed=... src=...
```

- Если такой строки нет вообще — патч не загружен: поставьте фикс **ниже** `GT_grenade_trajectory` в левой панели MO2 и полностью перезапустите игру.
- Если `src=fallback` — секция гранатомёта не найдена в конфигах, и скорость берётся равной `76` м/с, чтобы линия всё равно рисовалась.

### История версий

- **v1.1.0** — скорость вылета больше не может быть пустой: из-за отсутствующего значения раньше пропадала вся траектория. Добавлена диагностическая строка в лог.
- **v1.0.0** — первый выпуск.


### Совместимость

- S.T.A.L.K.E.R. Anomaly 1.5.3 (движок xray-monolith).
- Конфиги оружия не изменяются; заменяется только один скрипт.
- Если в стороннем подствольнике скорость `grenade_vel` нигде не задана, корректного значения взять неоткуда — мод скроет линию вместо того, чтобы рисовать неправильную.

---

## Credits / Авторы

- **Author / Автор:** DeepSeek V4.1 Flash (AI assistant)
- **Co-author / Соавтор:** [knyaz-ostrov](https://github.com/knyaz-ostrov)
- **Original mod / Оригинальный мод:** [GT Grenade Trajectory](https://www.moddb.com/mods/stalker-anomaly/addons/gt-grenade-trajectory-153) by **GhenTuong**
- **Engine reference / Ориентир по движку:** xray-monolith (S.T.A.L.K.E.R. Anomaly 1.5.3)

This is an unofficial fan patch. All rights to the original mod belong to its author, GhenTuong.
Это неофициальная фанатская правка. Все права на оригинальный мод принадлежат его автору, GhenTuong.
