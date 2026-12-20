<div align="center">

![MSI Afterburner & RTSS Suite](assets/hero-banner.png)

# MSI Afterburner & RTSS Suite

**Автоматическая настройка MSI Afterburner, RivaTuner Statistics Server (RTSS), андервольтинга RTX 5080 и низколатентного профиля NVIDIA (`Low Input Lag`) для максимального FPS и стабильного `1% Low` в CS2 и играх на Windows 10 / 11 (x64)**

[![Release](https://img.shields.io/github/v/release/Vektor010/msi-afterburner-rtss?color=00D9FF&label=Release&logo=github&style=for-the-badge)](https://github.com/Vektor010/msi-afterburner-rtss/releases/latest)
[![Telegram](https://img.shields.io/badge/Telegram-NexCore_PC-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/nexcorepc)
[![PowerShell](https://img.shields.io/badge/PowerShell-5.1%2B-397BFF?logo=powershell&logoColor=white&style=for-the-badge)](https://learn.microsoft.com/powershell/)
[![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011%20x64-9B5CFF?logo=windows&logoColor=white&style=for-the-badge)](https://www.microsoft.com/windows)
[![License: MIT](https://img.shields.io/badge/License-MIT-10B981?style=for-the-badge)](LICENSE)

<br>

**🇷🇺 Русский** &nbsp;•&nbsp; [🇬🇧 English](README_EN.md)
<br><br>
[Быстрый старт](#-быстрый-старт) &nbsp;•&nbsp; [Тест FPS в CS2](#-результат-в-cs2-11222-fps--4250-p1) &nbsp;•&nbsp; [Какой пресет выбрать](#-сравнение-пресетов) &nbsp;•&nbsp; [Управление](#-горячие-клавиши) &nbsp;•&nbsp; [FAQ](#-частые-вопросы) &nbsp;•&nbsp; [Telegram-канал](https://t.me/nexcorepc)

</div>

---

> [!TIP]
> **Мой Telegram-канал [t.me/nexcorepc](https://t.me/nexcorepc)** — свежие твики Windows, оптимизация игр, гайды по железу, андервольтингу и новые релизы скриптов выходят там первыми.

---

## Зачем этот проект (простыми словами)

После переустановки Windows настраивать **MSI Afterburner** и **RivaTuner Statistics Server (RTSS)** вручную долго: нужно отключать лишние загрузчики DirectX/VCRedist, расставлять десятки датчиков по цветам, настраивать графики фреймтайма и прописывать исключения для игр с античитами.

Этот репозиторий делает всё **одним запуском `Setup.ps1`**:

* **Независимый запуск RTSS (`EnableServer=0`, `SingleTrayIconMode=0`)**: MSI Afterburner запускается с Windows сам и **не тянет за собой в фон RTSS** (`RTSS.exe`, `EncoderServer64`, `RTSSHooksLoader64`). Когда нужен ограничитель FPS или оверлей — вы сами запускаете RTSS из меню «Пуск», и его иконка нормально отображается в трее.
* **Чистый экран при старте (`EnableOSD=0`)**: счётчик не мешает на рабочем столе и при входе в матч — включается и скрывается в игре нажатием <kbd>Alt</kbd> + <kbd>1</kbd>.
* **Тихая установка без мусора**: скачивает установщик без сетевых веб-установщиков DirectX / VC++ Redist и автоматически чистит временные файлы из `%TEMP%`, не создавая папок `Logs\` и лишних бэкапов.
* **Профили разгона 1 и 2 готовы сразу**: профиль 1 применяется автоматически при запуске MSI Afterburner, а профиль 2 доступен по хоткею.
* **Идемпотентность**: если Afterburner и RTSS уже стоят на ПК, скрипт просто обновит конфиги за пару секунд без повторного скачивания.

```mermaid
flowchart LR
    A["Setup.ps1 (От Администратора)"] --> B{"Выбор пресета"}
    B -->|"[1] NextGen"| C["Компактный HUD для шутеров"]
    B -->|"[2] Moi"| D["Полная телеметрия CPU0..15"]
    B -->|"[3] Standalone"| E["Сток без разгона и профиля NVIDIA"]
    C & D --> F["Безопасная проверка GPU: RTX 5080 (DEV_2C02)?"]
    F -->|"Да"| G["VFCurve + профиль NVIDIA"]
    F -->|"Другая NVIDIA / AMD / Intel"| H["Сток частоты + безопасный OSD"]
    E & G & H --> I["Afterburner в автозапуске • RTSS отдельный запуск в трей"]
```

---

## Быстрый старт

1. Скачайте релиз [**v1.2.2**](https://github.com/Vektor010/msi-afterburner-rtss/releases/latest) (или клонируйте репозиторий).
2. Откройте **PowerShell от имени Администратора** в папке со скриптами и выполните:

```powershell
powershell -ExecutionPolicy Bypass -File .\Setup.ps1
```

3. Введите номер нужного варианта (`1`, `2`, `3`) или `T` для запуска проверки скриптов.

> [!IMPORTANT]
> **Защита видеокарты от случайного разгона:** кривые андервольта/разгона (`VFCurve` и смещение памяти) в пресетах `NextGen` и `Moi` применяются **только** при точном обнаружении `PCI Device ID` видеокарты **RTX 5080 (`DEV_2C02`)**. На всех остальных картах NVIDIA, AMD и Intel частоты и вольтаж остаются строго в стоке.

---

---

## 🏆 Результат в CS2: `1122.2 FPS` / `425.0 P1`

Тест на **RTX 5080 + Ryzen 7 9850X3D** в разрешении **`1920x1440`** (карта `fpsheaven` / `BY ANGEL`, 120 секунд, 134 285 кадров) после применения обновлённого профиля драйвера NVIDIA (`NV-Global-Gaming.nip`):

![CS2 Benchmark 1122.2 FPS Avg / 425.0 P1](assets/cs2_vprof_1122fps.png)

<br/>

| Этап настройки | Средний FPS (`Avg`) | 1% Low (`P1`) | `FrameTotal` (`Avg / P99`) |
| :--- | :---: | :---: | :---: |
| До оптимизации (старый `.nip` + Reflex Boost + окно) | `1018.3` | `394.2` | `0.98 / 2.54 мс` |
| Полный экран + Reflex Выкл (`r_low_latency 0`) | `1096.0` | `389.5` | `0.91 / 2.57 мс` |
| **Финал: новый профиль NVIDIA + выбор фильтрации от игры** | **`1122.2`** | **`425.0`** | **`0.89 / 2.35 мс`** |

> [!NOTE]
> **Конфигурация тестового стенда (для памяти):**
> - **ОС:** Windows 11 Pro 26H2 (Build 26300)
> - **Процессор:** AMD Ryzen 7 9850X3D (8C/16T)
> - **Видеокарта:** NVIDIA GeForce RTX 5080 (PCIe 5.0 x16, драйвер 621.47, профиль `NV-Global-Gaming.nip`)
> - **ОЗУ:** 64 GB DDR5 (2×32 GB, 6000 MHz EXPO)
>
> **Как получен результат (связка из 3 шагов):**
> 1. **Твики Windows 11 26H2 ([`windows-11-gaming-optimizer`](https://github.com/Vektor010/windows-11-gaming-optimizer)):** перевод GPU/PCIe/NVMe на прерывания MSI Mode, приоритеты `MMCSS Games`, отключение троттлинга сети (`NetworkThrottlingIndex`) и энергосбережения USB/NVMe/PCIe, очистка фоновых служб и телеметрии, удаление `hiberfil.sys`, рабочий брандмауэр без блокировки серверов CS2.
> 2. **Драйвер NVIDIA (`NV-Global-Gaming.nip`, 63 параметра) + андервольтинг RTX 5080:** фильтрация текстур на высокую производительность, анизотропная фильтрация отдана самой игре (без принудительных 16x и без пикселей на полу), VSync и G-SYNC принудительно выключены, в RTSS добавлены исключения (`EnableHooking=0` для CS2).
> 3. **Настройки CS2 ([`cs2-autoexec`](https://github.com/Vektor010/cs2-autoexec)):** чистый Полный экран (`+77.7 FPS`), NVIDIA Reflex Выкл (`r_low_latency 0`), `engine_low_latency_sleep_after_client_tick false`, отключение физики трупов и лишних частиц.
> 4. **BIOS, ОЗУ и PBO (`ZenTimings + Ryzen SDT`):** MSI MPG X870E EDGE TI WIFI (`1.A93`), FMax `5650 MHz`, PBO Curve Optimizer (`-12/-4/-14/-7/-13/-13/-18/-16`), 64 GB DDR5 `6000 MT/s` 1:1 (`MCLK=UCLK=3000`, `FCLK=2000`), `CL28-36-36-40-76` `1T`, `GDM Disabled`, `Power Down Disabled`, `tRFC 360`, `tREFI 65535`, `Nitro 1/2/1`.

![BIOS, ОЗУ и PBO тайминги (ZenTimings + Ryzen SDT)](assets/bios_ram_pbo_timings.png)

---

## Сравнение пресетов

<div align="center">
  <img src="assets/rtss-overlay-preview.png" alt="Сравнение NextGen и Moi" width="900">
</div>

| Характеристика | 🟢 NextGen | 🟣 Moi | 🔵 Standalone |
|---|:---:|:---:|:---:|
| **Сценарий** | Шутеры (CS2, Valorant, Apex) | Стресс-тесты, бенчмарки | Чистая установка |
| **Загруженность экрана** | Минимальная (компактный HUD) | Подробная (поядерная сетка) | Стандартная |
| **FPS, Frametime (мс), 1% & 0.1% Low** | ✅ Включено | ✅ Включено | ✅ Включено |
| **Отдельно каждое ядро `CPU0..15`** | ❌ Общий CPU | ✅ Все ядра (частота / °C / %) | ✅ Все ядра |
| **RTSS отвязан от Afterburner** | ✅ `EnableServer=0` | ✅ `EnableServer=0` | ✅ `EnableServer=0` |
| **Значок RTSS в трее при запуске** | ✅ Видим | ✅ Видим | ✅ Видим |
| **Профиль NVIDIA (Inspector `.nip`)** | ✅ Только на NVIDIA | ✅ Только на NVIDIA | 🛡️ Не трогает драйвер |
| **Совместимость AMD / Intel** | ✅ Полная | ✅ Полная | ✅ Полная |

---

## Горячие клавиши

| Комбинация | Действие |
|---|---|
| <kbd>Alt</kbd> + <kbd>1</kbd> | Показать или скрыть оверлей (OSD) прямо в игре |
| <kbd>Alt</kbd> + <kbd>F1</kbd> | Профиль Afterburner №1 |
| <kbd>Alt</kbd> + <kbd>F2</kbd> | Профиль Afterburner №2 |

> [!NOTE]
> **О раздельном запуске:** так как `EnableServer=0`, RTSS по умолчанию **не запускается сам вместе с Windows** и не держит фоновые процессы в памяти. Если вам нужно ограничить FPS в игре (Framerate limit) или включить оверлей — откройте **RivaTuner Statistics Server** через меню «Пуск» (скрипт сохраняет туда ярлык). Если нужно постоянно выводить датчики Afterburner поверх игры — включите `EnableServer=1` в настройках Afterburner.

---

## Структура репозитория

```text
msi-afterburner-rtss/
├── Setup.ps1                        # Интерактивный лаунчер выбора пресета и тестов
├── MSI-Afterburner-NextGen.ps1      # Пресет 1: компактный киберспортивный оверлей
├── MSI-Afterburner-Moi.ps1          # Пресет 2: детальный мониторинг ядер и температур
├── MSI-Afterburner-Standalone.ps1   # Пресет 3: чистая установка без разгона и профиля GPU
├── README.md                        # Документация (Русский)
├── README_EN.md                     # Documentation (English)
├── LICENSE                          # Лицензия MIT
├── assets/                          # Баннер и схема оверлеев
├── tools/                           # Портативный nvidiaProfileInspector + NV-Global-Gaming.nip
└── tests/
    └── Syntax.Tests.ps1             # Проверка синтаксиса AST, UTF-8 BOM и ключей конфига
```

---

## Частые вопросы

<details>
<summary><b>1. Почему RTSS не появляется в диспетчере задач после перезагрузки?</b></summary>
<br>
Это сделано специально начиная с <b>v1.2.0</b> (<code>EnableServer=0</code>): RTSS больше не запускается насильно вместе с MSI Afterburner. Запускайте <b>RivaTuner Statistics Server</b> из меню «Пуск» только тогда, когда нужен оверлей или ограничитель FPS — его иконка сразу появится в трее.
</details>

<details>
<summary><b>2. Как выставить ровный FPS (Frame Pacing) для мониторов 144 / 240 / 360 Гц?</b></summary>
<br>
Запустите <b>RivaTuner Statistics Server</b> из меню «Пуск», выберите глобальный профиль и укажите в поле <b>Framerate limit</b> значение на 3–4 кадра ниже частоты монитора с G-Sync / FreeSync (например, <code>141</code> для 144 Гц, <code>237</code> для 240 Гц).
</details>

<details>
<summary><b>3. Безопасно ли для CS2, Valorant, FACEIT, EAC, BattlEye?</b></summary>
<br>
Да. Для античитов и соревновательных клиентов в папке <code>Profiles\</code> автоматически создаются исключения с <code>EnableHooking=0</code> (CS2, Valorant, Rust, Apex, BF2042, EFT, R6 и др.), чтобы античит не конфликтовал с хуком оверлея.
</details>

<details>
<summary><b>4. Как проверить скрипты после своих правок?</b></summary>
<br>
Запустите встроенный набор тестов:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\tests\Syntax.Tests.ps1
```

Он проверяет синтаксис всех PowerShell-скриптов, обязательный заголовок UTF-8 BOM (для русского текста в PowerShell 5.1) и актуальные ключи установленного конфига.
</details>

---

## Поддержать проект и следить за обновлениями

<div align="center">

### ⚡ Мой Telegram-канал — **[NexCore PC](https://t.me/nexcorepc)**
Твики Windows 10/11, снижение задержки ввода, оптимизация ПК, железо и полезные утилиты

[![Перейти в Telegram](https://img.shields.io/badge/Подписаться_на_канал-t.me/nexcorepc-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/nexcorepc)

<br>

<sub><b>Теги для поиска:</b> msi afterburner, rtss, rivatuner statistics server, osd, fps counter, frametime, 1% low, monitoring, undervolt, rtx 5080, nvidia profile inspector, powershell, windows 11 optimization, gaming tweaks, nexcorepc, мониторинг фпс, оверлей, андервольтинг</sub>

</div>

---

<sub>Распространяется по лицензии [MIT](LICENSE). Проект не аффилирован с MSI или автором RivaTuner.</sub>
