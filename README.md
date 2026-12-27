<p align="center">
  <img src="assets/rrz-logo.svg" alt="RRZ Archiver Logo" width="128" height="128" />
</p>

<h1 align="center">RRZ Archiver</h1>

<p align="center">
  Быстрый десктопный архиватор нового поколения для Windows 10/11 на языке <strong>Rust</strong><br />
  Собственный формат <code>.rrz</code> | Гибридное сжатие <code>RRZ-X1</code> / <code>RRZ-X2</code> | Подпись Ed25519 | Material 3 UI
</p>

<p align="center">
  <a href="https://github.com/NAXprograms/RRZ-Archiver/releases/latest"><img src="https://img.shields.io/badge/Скачать-RRZ--Archiver--Setup.exe-1A73E8?style=for-the-badge" alt="Download RRZ Archiver" /></a>
</p>

<p align="center">
  <a href="https://github.com/NAXprograms/RRZ-Archiver/releases"><img src="https://img.shields.io/badge/release-v1.0.0-1A73E8?style=flat-square" alt="Release v1.0.0" /></a>
  <img src="https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-34A853?style=flat-square" alt="Windows 10/11 x64" />
  <img src="https://img.shields.io/badge/powered%20by-Rust-7A828C?style=flat-square" alt="Powered by Rust" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-All%20Rights%20Reserved-5A626B?style=flat-square" alt="All Rights Reserved" /></a>
</p>

---

## О программе

**RRZ Archiver** (by **NAXprograms**, автор **NightCross**) - современный архиватор для Windows 10/11, написанный на **Rust**, с собственным форматом `.rrz`, адаптивным многопоточным сжатием, шифрованием заголовков, цифровой подписью авторства и интерфейсом в стиле **Google Material 3**.

Скачать официальный установщик **`RRZ-Archiver-Setup.exe`** можно в разделе [Releases](https://github.com/NAXprograms/RRZ-Archiver/releases/latest).

## Основные возможности

### Сжатие (`RRZ-X1` и `RRZ-X2`)
- **Многопоточный движок на Rust** с вежливым приоритетом потоков (`BELOW_NORMAL`) и контролем оперативной памяти: высокая скорость упаковки без подтормаживания Windows и других приложений.
- **Умный анализ файлов:** автоматический подбор препроцессоров (`BCJ-x86`, `BCJ-ARM64`, `Delta`, `ByteShuffle`, побитовое пережатие встроенных Deflate/zlib потоков) и solid-группировка.
- **Дедупликация блоков FastCDC + BLAKE3:** повторяющиеся фрагменты в разных файлах и версиях сохраняются в архиве только один раз.
- **5 режимов сжатия:**
  - `Store` - без сжатия, максимальная скорость;
  - `Fast` - сверхбыстрый LZ4 (до ~240 МБ/с упаковка, ~930 МБ/с распаковка);
  - `Balanced` - Zstd-7 + Long-Distance Matching 16 МиБ (по умолчанию и в быстром ПКМ);
  - `Ultra` - LZMA2-7 со словарём 32 МиБ;
  - `Extreme (RRZ-X2)` - параллельная гонка `LZMA2-9` (словарь до 64 МиБ) / `Zstd-19-LDM` / `BZip2-9` + автоподбор фильтров для минимального размера файла.
- **Данные для восстановления (Recovery Record):** опциональные блоки Рида-Соломона для починки повреждённых архивов.

### Реальные результаты бенчмарка (`rrz bench`, смешанный набор 9.76 МиБ)

| Формат / Пресет | Итоговый размер | Сжатие | Упаковка | Распаковка |
| :--- | ---: | ---: | ---: | ---: |
| **RRZ-X1 Fast** | 2 894 774 Б | 28.3% | **239.5 МБ/с** | **933.5 МБ/с** |
| **RRZ-X1 Balanced** | 1 204 801 Б | **11.8%** | **98.3 МБ/с** | **556.0 МБ/с** |
| **RRZ-X1 Ultra** | 495 452 Б | **4.8%** | 2.6 МБ/с | 269.9 МБ/с |
| **RRZ-X2 Extreme** | **493 061 Б** | **4.8%** | 1.0 МБ/с | 260.9 МБ/с |
| ZIP (Deflate L6) | 3 538 728 Б | 34.6% | 73.9 МБ/с | 276.7 МБ/с |
| 7z (LZMA2) | 2 438 209 Б | 23.8% | 3.5 МБ/с | 60.1 МБ/с |

### Безопасность, приватность и авторство
- **Шифрование:** `Argon2id` (пароль от 8 символов) + `XChaCha20-Poly1305` или `AES-256-GCM`, независимые ключи фреймов и полное скрытие имён файлов до ввода пароля.
- **Неизменяемая подпись автора (Ed25519):** ключ хранится в зашифрованном бинарном формате `.rrzkey`; изменение даже 1 байта архива немедленно нарушает проверку подписи.
- **Матрица прав доступа (Policy Matrix):** запрет извлечения, запрет запуска, запрет изменения, запрет просмотра списка и срок действия (`UTC`).
- **Целостность данных:** проверка `BLAKE3` каждого фрейма и файла + встроенная проверка целостности файлов самой программы при запуске.

> **Честное примечание о DRM:** права доступа строго соблюдаются внутри RRZ Archiver (GUI, CLI, VFS, SFX и плагин 7-Zip). Однако на чужом ПК, где у пользователя есть пароль и права администратора ОС, технически невозможно полностью исключить захват экрана или чтение оперативной памяти.

### Удобство работы и интеграция с Windows 10/11
- **Системный запуск файлов из архива:** `.exe`, `.bat`/`.cmd`/`.ps1`, `.html` (со связанными стилями/скриптами), документы, фото и видео открываются вашими системными программами с автоочисткой временных файлов.
- **Живое редактирование файлов в архиве:** измените и сохраните файл - программа один раз спросит разрешение, после чего дальнейшие сохранения в этом архиве будут применяться автоматически.
- **Быстрый нативный Drag-and-Drop:** перетаскивание файлов и папок на рабочий стол / в Проводник (с живой иконкой под курсором и фоновой полосой прогресса) и внутрь архива, а также привычные `Ctrl+C`, `Ctrl+X`, `Ctrl+V`, `Ctrl+A`, `F2`, `F5`, `Del`.
- **Главное меню ПКМ Windows 11:** установщик автоматически добавляет **RRZ Archiver >** прямо на верхний уровень контекстного меню Windows 11 с объединением выделенных файлов и папок в один архив в 1 клик.
- **Совместимость:** чтение и распаковка `.rar`, `.7z`, `.zip`, `.tar`, `.gz`, `.bz2`, `.xz`, `.zst`, `.iso`; создание `.7z` и `.zip`; автономные SFX-архивы (`.exe`); консольная утилита `rrz.exe`; плагин `rrz_7z_plugin.dll` для 7-Zip.

---

## Установка

1. Перейдите в [Releases](https://github.com/NAXprograms/RRZ-Archiver/releases/latest) и скачайте **`RRZ-Archiver-Setup.exe`**.
2. Запустите установщик - он установит программу, настроит ассоциацию `.rrz` и автоматически добавит пункт **"RRZ Archiver >"** в меню ПКМ Windows 11.

### Примеры консольной утилиты (`rrz.exe`)

```powershell
# Создать зашифрованный ключ автора Ed25519
rrz keygen --name "NightCross" --contact "https://vk.ru/nightsights" --out author.rrzkey -P "MyStrongKeyPass#2026"

# Создать подписанный защищённый архив (Extreme + Recovery 5%)
rrz a release.rrz ./my_project --preset extreme -P "VaultPass#2026" --policy read-run --sign-key author.rrzkey --key-pass "MyStrongKeyPass#2026" --recovery 5

# Проверить подпись и целостность
rrz verify release.rrz -P "VaultPass#2026"

# Собрать автономный SFX (.exe)
rrz sfx release.rrz -o release_sfx.exe
```

---

## Обратная связь и авторство

- **Организация:** [NAXprograms](https://github.com/NAXprograms)
- **Автор:** NightCross
- **ВКонтакте:** [vk.ru/nightsights](https://vk.ru/nightsights)
- **Баги и предложения:** [GitHub Issues](https://github.com/NAXprograms/RRZ-Archiver/issues)

## Лицензия

Copyright (c) 2026 **NightCross (NAXprograms)**. Все права защищены ([LICENSE](LICENSE)). Уведомления о сторонних библиотеках приведены в [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
