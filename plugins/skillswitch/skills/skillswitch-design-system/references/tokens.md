# SkillSwitch дизайн токендері

Атаулар мен мәндер `SkillSwitch-Design-System-Responsive.fig` файлындағы айнымалылар және мәтін стильдері бойынша тексерілді. Файлды Figma-ға импорттаған соң жергілікті коллекцияларды **Local variables** панелінен, мәтін стильдерін **Styles** панелінен атауымен табыңыз. Автоматты байланыстыру қажет болса, импортталған файлдың жергілікті ресурстарын Figma-дан анықтаңыз.

| Коллекция | Режим | Мазмұны |
| --- | --- | --- |
| `01 · Primitives` | `Value` | 36 базалық түс |
| `02 · Semantic color` | `Light`, `Dark` | 39 рөл |
| `03 · Layout` | `Value` | 19 сандық айнымалы |

## Базалық түстер

Брендтің 11 Indigo реңкіне бейтарап түстер және мәртебеге арналған жасыл, қызғылт және кәріптас түстер қосылған. `06 · 11 реңк` бетінде Indigo реңктері компоненттермен салыстырылады. Өнім экранының түсін семантикалық айнымалы арқылы таңдаңыз.

| Айнымалы | HEX |
| --- | --- |
| `indigo/50` | `#eef2ff` |
| `indigo/100` | `#e0e7ff` |
| `indigo/200` | `#c6d2ff` |
| `indigo/300` | `#a3b3ff` |
| `indigo/400` | `#7c86ff` |
| `indigo/500` | `#615fff` |
| `indigo/600` | `#4f39f6` |
| `indigo/700` | `#432dd7` |
| `indigo/800` | `#372aac` |
| `indigo/900` | `#312c85` |
| `indigo/950` | `#1e1a4d` |
| `neutral/white` | `#ffffff` |
| `neutral/canvas` | `#f8f9fe` |
| `neutral/dark` | `#151236` |
| `neutral/ink` | `#110e2d` |
| `neutral/slate` | `#515570` |
| `neutral/muted` | `#6a6e8a` |
| `neutral/night-muted` | `#b6b9db` |
| `neutral/night-edge` | `#7575a6` |
| `neutral/divider` | `#dedff0` |
| `green/50` | `#ecfdf5` |
| `green/200` | `#a7f3d0` |
| `green/400` | `#34d399` |
| `green/700` | `#047857` |
| `green/950` | `#0b342d` |
| `rose/50` | `#fff1f2` |
| `rose/200` | `#fecdd3` |
| `rose/400` | `#fb7185` |
| `rose/700` | `#be123c` |
| `rose/800` | `#9f1239` |
| `rose/950` | `#481628` |
| `amber/50` | `#fffbeb` |
| `amber/200` | `#fde68a` |
| `amber/400` | `#fbbf24` |
| `amber/800` | `#92400e` |
| `amber/950` | `#422609` |

## Түстің семантикалық рөлдері

Әр ұяшықтағы бірінші атау — базалық айнымалыға сілтеме, екінші мән — сол режимде шығатын түс. Экранның түбір фреймінде `02 · Semantic color` коллекциясының `Light` немесе `Dark` режимін таңдаңыз. Web бағаны Figma-да сақталған CSS синтаксисін көрсетеді.

| Айнымалы | Light | Dark | Web синтаксисі |
| --- | --- | --- | --- |
| `surface/canvas` | `neutral/canvas` · `#f8f9fe` | `neutral/ink` · `#110e2d` | `var(--bg)` |
| `surface/panel` | `neutral/white` · `#ffffff` | `neutral/dark` · `#151236` | `var(--sf)` |
| `surface/subtle` | `indigo/50` · `#eef2ff` | `indigo/950` · `#1e1a4d` | `var(--ss-surface-subtle)` |
| `surface/brand` | `indigo/950` · `#1e1a4d` | `indigo/950` · `#1e1a4d` | `var(--ss-surface-brand)` |
| `surface/raised` | `neutral/white` · `#ffffff` | `indigo/950` · `#1e1a4d` | `var(--ss-surface-raised)` |
| `text/primary` | `indigo/950` · `#1e1a4d` | `neutral/white` · `#ffffff` | `var(--tx)` |
| `text/secondary` | `neutral/slate` · `#515570` | `neutral/night-muted` · `#b6b9db` | `var(--mu)` |
| `text/muted` | `neutral/muted` · `#6a6e8a` | `neutral/night-muted` · `#b6b9db` | `var(--ss-text-muted)` |
| `text/brand` | `indigo/700` · `#432dd7` | `indigo/300` · `#a3b3ff` | `var(--ss-text-brand)` |
| `text/on-brand` | `neutral/white` · `#ffffff` | `indigo/950` · `#1e1a4d` | `var(--ss-text-on-brand)` |
| `text/on-dark` | `neutral/white` · `#ffffff` | `neutral/white` · `#ffffff` | `var(--ss-text-on-dark)` |
| `text/disabled` | `neutral/slate` · `#515570` | `neutral/night-muted` · `#b6b9db` | `var(--ss-text-disabled)` |
| `border/default` | `neutral/divider` · `#dedff0` | `indigo/900` · `#312c85` | `var(--bd)` |
| `border/strong` | `neutral/muted` · `#6a6e8a` | `neutral/night-edge` · `#7575a6` | `var(--bd2)` |
| `border/brand` | `indigo/600` · `#4f39f6` | `indigo/300` · `#a3b3ff` | `var(--ss-border-brand)` |
| `border/focus` | `indigo/600` · `#4f39f6` | `indigo/300` · `#a3b3ff` | `var(--ss-border-focus)` |
| `action/default` | `indigo/600` · `#4f39f6` | `indigo/300` · `#a3b3ff` | `var(--pr)` |
| `action/hover` | `indigo/700` · `#432dd7` | `indigo/200` · `#c6d2ff` | `var(--prh)` |
| `action/pressed` | `indigo/800` · `#372aac` | `indigo/100` · `#e0e7ff` | `var(--ss-action-pressed)` |
| `action/disabled` | `indigo/50` · `#eef2ff` | `indigo/950` · `#1e1a4d` | `var(--ss-action-disabled)` |
| `action/subtle-hover` | `indigo/50` · `#eef2ff` | `indigo/900` · `#312c85` | `var(--ss-action-subtle-hover)` |
| `action/subtle-pressed` | `indigo/100` · `#e0e7ff` | `indigo/800` · `#372aac` | `var(--ss-action-subtle-pressed)` |
| `status/success/surface` | `green/50` · `#ecfdf5` | `green/950` · `#0b342d` | `var(--ss-status-success-surface)` |
| `status/success/text` | `green/700` · `#047857` | `green/200` · `#a7f3d0` | `var(--okt)` |
| `status/success/border` | `green/700` · `#047857` | `green/400` · `#34d399` | `var(--ok)` |
| `status/error/surface` | `rose/50` · `#fff1f2` | `rose/950` · `#481628` | `var(--ss-status-error-surface)` |
| `status/error/text` | `rose/700` · `#be123c` | `rose/200` · `#fecdd3` | `var(--er)` |
| `status/error/border` | `rose/700` · `#be123c` | `rose/400` · `#fb7185` | `var(--ss-status-error-border)` |
| `status/error/solid` | `rose/700` · `#be123c` | `rose/200` · `#fecdd3` | `var(--erb)` |
| `status/error/solid-hover` | `rose/800` · `#9f1239` | `rose/400` · `#fb7185` | `var(--ss-status-error-solid-hover)` |
| `status/error/on-solid` | `neutral/white` · `#ffffff` | `rose/950` · `#481628` | `var(--ss-status-error-on-solid)` |
| `status/warning/surface` | `amber/50` · `#fffbeb` | `amber/950` · `#422609` | `var(--ss-status-warning-surface)` |
| `status/warning/text` | `amber/800` · `#92400e` | `amber/200` · `#fde68a` | `var(--ss-status-warning-text)` |
| `status/warning/border` | `amber/800` · `#92400e` | `amber/400` · `#fbbf24` | `var(--wn)` |
| `status/info/surface` | `indigo/50` · `#eef2ff` | `indigo/950` · `#1e1a4d` | `var(--ss-status-info-surface)` |
| `status/info/text` | `indigo/700` · `#432dd7` | `indigo/200` · `#c6d2ff` | `var(--ss-status-info-text)` |
| `status/info/border` | `indigo/600` · `#4f39f6` | `indigo/300` · `#a3b3ff` | `var(--ss-status-info-border)` |
| `progress/track` | `indigo/100` · `#e0e7ff` | `indigo/900` · `#312c85` | `var(--ss-progress-track)` |
| `progress/fill` | `indigo/600` · `#4f39f6` | `indigo/300` · `#a3b3ff` | `var(--ss-progress-fill)` |

- Бет фонына `surface/canvas`, карточкаға `surface/panel`, жұмсақ ерекшелеуге `surface/subtle` қолданыңыз.
- Толтырылған негізгі батырманың мәтініне `text/on-brand`, қою бренд панеліндегі мәтінге `text/on-dark` таңдаңыз. Қатені білдіретін толтырылған әрекетте `status/error/on-solid` қолданыңыз.
- Сәтті, қате, ескерту және ақпарат күйлерін тиісті `status/*` рөлдерімен, мәтінмен және қажет болса иконкамен көрсетіңіз. Клавиатура фокусын `border/focus` арқылы белгілеңіз.
- Реңктерді салыстырғанда шағын мәтін үшін `indigo/50`–`indigo/400` үстіне `indigo/950`, `indigo/500`–`indigo/950` үстіне `neutral/white` қолданыңыз. Жаңа фон мен мәтін жұбын екі режимде де тексеріңіз.

## Аралық, радиус және өлшем

| Айнымалы | Мәні, px | Figma ауқымы |
| --- | ---: | --- |
| `space/4` | 4 | `GAP` |
| `space/8` | 8 | `GAP` |
| `space/12` | 12 | `GAP` |
| `space/16` | 16 | `GAP` |
| `space/20` | 20 | `GAP` |
| `space/24` | 24 | `GAP` |
| `space/32` | 32 | `GAP` |
| `space/40` | 40 | `GAP` |
| `space/48` | 48 | `GAP` |
| `space/64` | 64 | `GAP` |
| `radius/4` | 4 | `CORNER_RADIUS` |
| `radius/8` | 8 | `CORNER_RADIUS` |
| `radius/12` | 12 | `CORNER_RADIUS` |
| `radius/16` | 16 | `CORNER_RADIUS` |
| `radius/24` | 24 | `CORNER_RADIUS` |
| `radius/full` | 999 | `CORNER_RADIUS` |
| `size/control` | 44 | `WIDTH_HEIGHT` |
| `size/field` | 48 | `WIDTH_HEIGHT` |
| `size/control-large` | 52 | `WIDTH_HEIGHT` |

Бір жолды өрістің негізгі биіктігі — 48 px. Батырманың M өлшемі — 44 px, L өлшемі — 52 px. Басу аймағына кемінде 44 × 44 px қалдырыңыз. `radius/full` дөңгелек және капсула пішіндеріне арналған.

Файлдағы примитивтер мен өлшемдердің Web синтаксисі `var(--ss-…)` үлгісін қолданады. Мысалы, `indigo/600` → `var(--ss-indigo-600)`, `radius/12` → `var(--ss-radius-12)`. Вебте айнымалыны қолданар алдында оның CSS декларациясын жоба тақырыбынан тексеріңіз.

## Мәтін стильдері

| Figma стилі | Қаріп және салмақ | Өлшем, px | Жол биіктігі, px | Әріп аралығы, px |
| --- | --- | ---: | ---: | ---: |
| `SkillSwitch/Display` | Inter Extra Bold | 56 | 64 | -2 |
| `SkillSwitch/Heading` | Inter Bold | 32 | 40 | -0.8 |
| `SkillSwitch/Title` | Inter Semi Bold | 20 | 28 | -0.3 |
| `SkillSwitch/Body` | Inter Regular | 15 | 22 | 0 |
| `SkillSwitch/Label` | Inter Semi Bold | 14 | 20 | 0 |
| `SkillSwitch/Caption` | Inter Medium | 12 | 18 | 0 |
| `SkillSwitch/Mono` | IBM Plex Mono Medium | 12 | 18 | 0 |

Тақырып, батырма мәтіні және көмекші жазу үшін қолданыстағы мәтін стилін таңдаңыз. Қазақша мәтін ұзарғанда жолға сыйуын және қазақ әліпбиіндегі әріптердің дұрыс көрсетілуін тексеріңіз.
