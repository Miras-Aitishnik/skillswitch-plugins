# Figma компоненттерінің каталогы

Дереккөз — `SkillSwitch-Design-System-Responsive.fig` архивіндегі негізгі компоненттер мен нұсқа жиындары. Assets панелінде кестедегі нақты ағылшынша атауды іздеңіз. [Иконкалар каталогы](icons.md)

Мазмұн қасиеттері әдепкіде мәтін. Логикалық қасиет қабаттың көрінуін басқарады, ал ауыстыру қасиеті ішкі компонентті таңдауға мүмкіндік береді. Кестедегі «—» тиісті нұсқа немесе шығарылған қасиет жоқ екенін білдіреді.

Архивтің node ID мәндері импортта ауысуы мүмкін. Файл импортталып, кітапхана ретінде рұқсатпен жарияланған соң, осы анықтамалыққа жарияланған кілттерді қосуға болады.

## 04 · Компоненттер

| Figma атауы | Нұсқа саны | Нұсқа қасиеттері мен мәндері | Мазмұн қасиеттері |
| --- | ---: | --- | --- |
| `Button` | 12 | `Size` `M`, `L`<br>`State` `Default`, `Hover`, `Pressed`, `Focus`, `Disabled`, `Loading` | `Label`, `Show icon` (логикалық), `Icon` (ауыстыру) |
| `Button / Secondary` | 10 | `Size` `M`, `L`<br>`State` `Default`, `Hover`, `Pressed`, `Focus`, `Disabled` | `Label`, `Show icon` (логикалық), `Icon` (ауыстыру) |
| `Button / Ghost` | 10 | `Size` `M`, `L`<br>`State` `Default`, `Hover`, `Pressed`, `Focus`, `Disabled` | `Show icon` (логикалық), `Icon` (ауыстыру), `Label` |
| `Button / Destructive` | 12 | `Size` `M`, `L`<br>`State` `Default`, `Hover`, `Pressed`, `Focus`, `Disabled`, `Loading` | `Label`, `Show icon` (логикалық), `Icon` (ауыстыру) |
| `Icon button` | 5 | `State` `Default`, `Hover`, `Pressed`, `Focus`, `Disabled` | `Icon` (ауыстыру) |
| `Text link` | 4 | `State` `Default`, `Hover`, `Focus`, `Disabled` | `Label` |
| `Field` | 24 | `Type` `Text`, `Search`, `Email`, `Password`<br>`State` `Default`, `Hover`, `Focus`, `Filled`, `Error`, `Disabled` | `Label`, `Value`, `Helper text`, `Show helper` (логикалық), `Trailing icon` (ауыстыру) |
| `Field / Phone` | 6 | `State` `Default`, `Hover`, `Focus`, `Filled`, `Error`, `Disabled` | `Label`, `Value`, `Helper text`, `Show helper` (логикалық) |
| `Field / Card` | 6 | `State` `Default`, `Hover`, `Focus`, `Filled`, `Error`, `Disabled` | `Label`, `Value`, `Helper text`, `Show helper` (логикалық) |
| `Text area` | 6 | `State` `Default`, `Hover`, `Focus`, `Filled`, `Error`, `Disabled` | `Label`, `Value`, `Helper text`, `Show helper` (логикалық) |
| `Checkbox` | 15 | `Checked` `No`, `Yes`, `Mixed`<br>`State` `Default`, `Hover`, `Focus`, `Disabled`, `Error` | `Label`, `Show label` (логикалық) |
| `Switch` | 8 | `Value` `Off`, `On`<br>`State` `Default`, `Hover`, `Focus`, `Disabled` | `Label` |
| `Chip` | 5 | `State` `Default`, `Hover`, `Focus`, `Selected`, `Disabled` | `Label` |
| `Radio option` | 5 | `State` `Default`, `Hover`, `Focus`, `Selected`, `Disabled` | `Label` |
| `Navigation item` | 12 | `State` `Default`, `Hover`, `Focus`, `Current`<br>`Mode` `Rail`, `Mobile`, `Compact` | `Icon` (ауыстыру), `Label` |
| `Calendar day` | 6 | `State` `Default`, `Hover`, `Focus`, `Selected`, `Today`, `Disabled` | `Day` |
| `Avatar` | 3 | `Size` `48`, `64`, `72` | `Initial` |
| `Badge` | — | — | `Label` |
| `Status badge` | 4 | `Status` `Success`, `Error`, `Warning`, `Info` | `Label` |
| `Progress` | 7 | `Value` `0%`, `25%`, `50%`, `75%`, `100%`, `30%`, `70%` | — |
| `Skeleton` | 2 | `Type` `Line`, `Card` | — |
| `Alert / Success` | — | — | `Title`, `Detail` |
| `Alert / Error` | — | — | `Title`, `Detail` |
| `Alert / Warning` | — | — | `Title`, `Detail` |
| `Alert / Info` | — | — | `Title`, `Detail` |

## 05 · Паттерндер

| Figma атауы | Нұсқа саны | Нұсқа қасиеттері мен мәндері | Мазмұн қасиеттері |
| --- | ---: | --- | --- |
| `Mentor card` | — | — | `Name`, `Role`, `Rating`, `Sessions`, `Rate` |
| `Roadmap step` | 4 | `State` `Default`, `Active`, `Completed`, `Locked` | `Step`, `Title`, `Detail` |
| `Career match card` | 2 | `State` `Default`, `Recommended` | `Title`, `Match` |
| `Job card` | 2 | `State` `Default`, `Applied` | `Title`, `Location and fit` |
| `Feature card` | — | — | `Show icon` (логикалық), `Title`, `Description` |
| `Review card` | — | — | `Name`, `Role`, `Rating`, `Quote` |
| `Lesson media` | — | — | `Title`, `Duration` |
| `Calendar` | — | — | `Month` |
| `Booking summary` | — | — | `Title`, `Mentor`, `Date and time`, `Format`, `Total`, `Show action` (логикалық) |
| `Resume preview` | — | — | `Name`, `Role`, `Experience` |
| `Pricing card` | 2 | `State` `Default`, `Selected` | `Plan`, `Price`, `Benefit 1`, `Benefit 2`, `Benefit 3` |
| `Payment summary` | — | — | `Title`, `Plan`, `Price`, `Notice` |
| `Dialog` | — | — | `Title`, `Message` |
| `Toast` | 3 | `State` `Success`, `Error`, `Warning` | `Message` |
| `Empty state` | 2 | `Context` `Search`, `Jobs` | `Title`, `Description` |
| `Timeline item` | 3 | `State` `Pending`, `Accepted`, `Rejected` | `Title`, `Status` |
| `Preview menu` | — | — | `Title` |
| `Sidebar` | — | — | — |
| `Bottom navigation` | — | — | — |
| `Split header` | — | — | `Brand` |
