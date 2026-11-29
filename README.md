<div align="center">

![MSI Afterburner & RTSS Suite](assets/hero-banner.png)

# MSI Afterburner & RTSS Suite

Набор готовых автоматизированных скриптов установки, настройки и мониторинга для Windows 10 / 11 (x64)

[![Release](https://img.shields.io/github/v/release/Vektor010/msi-afterburner-rtss?color=00D9FF&label=Release&logo=github&style=for-the-badge)](https://github.com/Vektor010/msi-afterburner-rtss/releases)
[![PowerShell 5.1+](https://img.shields.io/badge/PowerShell-5.1%2B-397BFF?logo=powershell&logoColor=white&style=for-the-badge)](https://github.com/PowerShell/PowerShell)
[![Windows 10 / 11 x64](https://img.shields.io/badge/Windows-10%20%7C%2011%20x64-9B5CFF?logo=windows&logoColor=white&style=for-the-badge)](https://www.microsoft.com/windows)
[![License: MIT](https://img.shields.io/badge/License-MIT-EAF3FF?style=for-the-badge)](LICENSE)

</div>

---

<p align="center">
  <img src="assets/neural-monitor.gif" alt="Live OSD Monitoring" width="680">
</p>

## Что это за проект

Набор идемпотентных PowerShell-скриптов для быстрой установки и настройки **MSI Afterburner** и **RivaTuner Statistics Server (RTSS)** без лишних установочных модулей (без DirectX/VCRedist веб-загрузчиков):

* **Независимая работа Afterburner и RTSS (`EnableServer=0`, `SingleTrayIconMode=0`)**:
  MSI Afterburner запускается с Windows один и **не тянет за собой в фон RTSS**, `EncoderServer64` и `RTSSHooksLoader64`.
  Когда нужен RTSS (например, ограничение FPS или оверлей), вы запускаете **RivaTuner Statistics Server** из меню «Пуск» — и у него отображается собственный значок в трее.
* **Чистый экран при старте (`EnableOSD=0`)**: оверлей скрыт по умолчанию и включается/выключается вручную клавишами **`Alt + 1`**.
* **Античит-исключения для игр**: в `Profiles\` сразу прописан `EnableHooking=0` для CS2, Valorant, FACEIT/EAC/BattlEye и др.
* **Автоматические бэкапы**: перед перезаписью старые конфиги сохраняются в `Profiles\Backup_YYYYMMDD_HHMMSS`.
* **Идемпотентность**: если Afterburner и RTSS уже установлены, скрипт обновляет конфиги без повторного скачивания дистрибутивов.

---

## Быстрый старт

Откройте **PowerShell от имени Администратора** в папке репозитория и запустите:

```powershell
powershell -ExecutionPolicy Bypass -File .\Setup.ps1
```

Выберите один из трёх пресетов:

| Вариант | Скрипт | Что ставит и настраивает |
|---|---|---|
| `[1] NextGen` | [`MSI-Afterburner-NextGen.ps1`](MSI-Afterburner-NextGen.ps1) | Минималистичный киберспортивный HUD (FPS, фреймтайм, 1% Low, общие GPU/CPU) + профиль NVIDIA для карт GeForce |
| `[2] Moi` | [`MSI-Afterburner-Moi.ps1`](MSI-Afterburner-Moi.ps1) | Подробный мониторинг каждого ядра CPU (`CPU0..15`), частоты, память, кривые + профиль NVIDIA для карт GeForce |
| `[3] Standalone` | [`MSI-Afterburner-Standalone.ps1`](MSI-Afterburner-Standalone.ps1) | Базовая чистая установка Afterburner + RTSS **без** разгона GPU и без профиля NVIDIA |

<div align="center">
  <img src="assets/rtss-overlay-preview.png" alt="NextGen vs Moi Layouts" width="880">
</div>

> **Про разгон RTX 5080:** кривые напряжения (`VFCurve`) и разгон памяти применяются в `NextGen` и `Moi` **только** при обнаружении соответствующего Device ID (`DEV_2C02`). На всех остальных видеокартах NVIDIA, AMD и Intel частоты остаются на стоке.

---

## Горячие клавиши и управление

| Комбинация | Действие |
|---|---|
| **`Alt + 1`** | Показать / скрыть оверлей (OSD) |
| **`Alt + F1`** | Профиль Afterburner #1 |
| **`Alt + F2`** | Профиль Afterburner #2 |

* **Ограничитель кадров (FPS Limit) / свой оверлей:** откройте **RivaTuner Statistics Server** из меню «Пуск» (ярлык сохраняется при установке).
* **Отображение датчиков Afterburner в RTSS OSD:** по умолчанию `EnableServer=0`, чтобы RTSS не висел в фоне постоянно. Если понадобится выводить датчики Afterburner поверх игры — включите сервер мониторинга (или запустите RTSS и выставите `EnableServer=1` в `MSIAfterburner.cfg`).

---

## Структура репозитория

```text
msi-afterburner-rtss/
├── Setup.ps1                         # Главный интерактивный лаунчер
├── MSI-Afterburner-NextGen.ps1       # Пресет: компактный игровой HUD
├── MSI-Afterburner-Moi.ps1           # Пресет: детальная поядерная телеметрия
├── MSI-Afterburner-Standalone.ps1    # Чистая установка без разгона и профиля NVIDIA
├── README.md                         # Документация
├── LICENSE                           # Лицензия MIT
├── assets/                           # Изображения для README
├── tools/                            # Портативный nvidiaProfileInspector + NV-Esports-Ultimate.nip
└── tests/
    └── Syntax.Tests.ps1              # Проверка AST, UTF-8 BOM и конфига
```

---

## Проверка перед коммитом

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\tests\Syntax.Tests.ps1
```

Проверяет:
1. Отсутствие синтаксических ошибок (PowerShell AST) во всех `.ps1` скриптах.
2. Наличие заголовка **UTF-8 with BOM** (`0xEF 0xBB 0xBF`) для корректной работы русского текста в PowerShell 5.1.
3. Ключевые параметры в установленном `MSIAfterburner.cfg` (`EnableServer=0`, `SingleTrayIconMode=0`, `OSDToggleHotkey=00040031h`) и `HotkeyHandler.cfg`.

---

## История изменений (кратко)

* **v1.2.0:** RTSS полностью отвязан от автозапуска MSI Afterburner (`EnableServer=0`), убрано принудительное скрытие иконки RTSS (`SingleTrayIconMode=0`), сохранён ярлык RTSS в меню «Пуск», очищен лишний мусор из репозитория.
* **v1.1.0:** Исправлена распаковка инсталлятора `4.6.7 Beta 2`, добавлена проверка `DEV_2C02` (RTX 5080 guard) и проверка сети через `NetworkInterface::GetIsNetworkAvailable()`, ротация логов.
* **v1.0.0:** Первый релиз набора `Moi`, `NextGen`, `Standalone` и тестов `Syntax.Tests.ps1`.

---

## Лицензия

Проект распространяется по лицензии [MIT](LICENSE).
