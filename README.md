<div align="center">

<img src="docs/app_icon.png" alt="LocalForge Icon" width="112" />

# LocalForge

**Карманная IDE и офлайн ИИ-помощник по коду для Android**

Запускай локальные `.gguf` нейросети прямо на смартфоне через нативный `llama.cpp`.  
Без облака. Без аккаунтов. Без подписок и трекеров.

<br/>

[![Latest Release](https://img.shields.io/github/v/release/chiperdm/localforge?style=for-the-badge&label=Версия&color=FF5E3A&labelColor=181B22)](https://github.com/chiperdm/localforge/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/chiperdm/localforge/total?style=for-the-badge&label=Скачиваний&color=181B22&labelColor=181B22)](https://github.com/chiperdm/localforge/releases)
[![Platform](https://img.shields.io/badge/Android-8.0%2B-181B22?style=for-the-badge&logo=android&logoColor=FF5E3A)](#системные-требования)
[![ABI](https://img.shields.io/badge/ABI-arm64--v8a-181B22?style=for-the-badge)](#движок-и-параметры-сборки)
[![Mode](https://img.shields.io/badge/Offline-On--Device-FF5E3A?style=for-the-badge)](#приватность)

<br/>

**[Скачать LocalForge v0.1.0-beta (APK)](https://github.com/chiperdm/localforge/releases/latest)**

[Возможности](#возможности) · [Модели](#встроенный-каталог-моделей) · [Пресеты](#пресеты-производительности) · [Движок и сборка](#движок-и-параметры-сборки) · [Тесты](#тесты-производительности) · [Установка и SHA-256](#установка-и-проверка-sha-256) · [Ограничения](#известные-ограничения) · [Changelog](#changelog)

</div>

---

## О приложении

**LocalForge** (`com.dmlabs.localforge`) превращает Android-смартфон в автономную среду для вайбкодинга и работы с локальными LLM. Один раз скачайте модель с Hugging Face (или импортируйте свой `.gguf` файл из памяти телефона) — и дальше пишите код, вносите правки, запускайте веб-прототипы и общайтесь с ИИ без подключения к сети.

---

## Возможности

| Функция | Описание |
| :--- | :--- |
| **Нативный движок** | Локальный запуск `.gguf` моделей на процессоре смартфона (`llama.cpp`, `arm64-v8a`) со стримингом токенов через безопасный `jbyteArray` + `StreamingUtf8Decoder` (без падений на эмодзи и многобайтовых символах) и мгновенной остановкой генерации. |
| **Код-режим и патчинг** | Модель создаёт файлы проекта и вносит точечные правки через `SEARCH / REPLACE` с историей версий и откатом (**Undo**). |
| **HTML-превью в песочнице** | Мгновенный запуск сгенерированных HTML / CSS / JS страниц и мини-игр через изолированный `WebViewAssetLoader` (без доступа к `file://`), с корректным освобождением `WebView` при закрытии экрана. |
| **Каталог, поиск и докачка** | Встроенный каталог моделей, поиск по Hugging Face, импорт своих `.gguf` файлов с валидацией заголовков и фоновая загрузка с докачкой через `WorkManager` (HTTP `Range`, обработка `416` и `401/403/404`). |
| **Режим рассуждений (`<think>`)** | Автоматическая поддержка thinking-моделей (`Qwen3`, `DeepSeek-R1`) со сворачиваемым блоком размышлений. |
| **Защита от перегрева** | Модуль `ThermalGuard` (`RECEIVER_NOT_EXPORTED`) отслеживает температуру батареи (`≥ 42.0 °C`, на зарядке `≥ 40.0 °C`), системный `THERMAL_STATUS_SEVERE` (API 29+) и заряд (`< 11%` без зарядки). |
| **Локальная история** | Чаты, проекты и версии файлов сохраняются локально в `Room`; длинный контекст автоматически ужимается без вылетов по памяти. |

---

## Встроенный каталог моделей

Во встроенный каталог входят 8 моделей в квантовании `Q4_K_M` (размеры указаны в двоичных ГБ, как отображается на Android, плюс точный объём в байтах):

| Модель | Квант | Размер | Минимум ОЗУ | Режим `<think>` |
| :--- | :---: | :---: | :---: | :---: |
| **Qwen2.5-Coder-1.5B-Instruct** | `Q4_K_M` | ~1.04 ГБ (`1 120 000 000` Б) | от 4 ГБ | Нет |
| **Qwen2.5-Coder-3B-Instruct** | `Q4_K_M` | ~1.96 ГБ (`2 100 000 000` Б) | от 6 ГБ | Нет |
| **Qwen3-1.7B** | `Q4_K_M` | ~1.19 ГБ (`1 280 000 000` Б) | от 4 ГБ | Да |
| **Qwen3-4B** | `Q4_K_M` | ~2.47 ГБ (`2 650 000 000` Б) | от 6 ГБ | Да |
| **DeepSeek-R1-Distill-Qwen-1.5B** | `Q4_K_M` | ~1.04 ГБ (`1 120 000 000` Б) | от 4 ГБ | Да |
| **Gemma-3-4B** | `Q4_K_M` | ~2.32 ГБ (`2 490 000 000` Б) | от 6 ГБ | Нет |
| **Phi-4-mini** | `Q4_K_M` | ~2.32 ГБ (`2 490 000 000` Б) | от 6 ГБ | Нет |
| **SmolLM2-1.7B** | `Q4_K_M` | ~0.99 ГБ (`1 060 000 000` Б) | от 4 ГБ | Нет |

> *Через поиск по Hugging Face или кнопку «Импорт .gguf» можно подключить и другие совместимые модели.*

---

## Пресеты производительности

Фактическое окно контекста (`effectiveCtx`) автоматически ограничивается максимумом выбранной модели (но не ниже `512` токенов), а `maxNewTokens` дополнительно ограничивается сверху значением `max(128, effectiveCtx / 2)`:

| Пресет | Контекст | `maxNewTokens` (Чат / Код) | `temperature` (Чат / Код) | `topP` |
| :--- | :---: | :---: | :---: | :---: |
| **LOW** | `2048` | `256 / 512` | `0.2 / 0.1` | `0.85` |
| **MEDIUM** | `4096` | `512 / 1024` | `0.6 / 0.3` | `0.95` |
| **HIGH** | `8192` | `896 / 1536` | `0.8 / 0.45` | `0.98` |
| **MAX** | `16384` | `1280 / 2048` | `1.0 / 0.6` | `1.00` |

---

## Движок и параметры сборки

Инференс построен на открытом проекте [llama.cpp](https://github.com/ggml-org/llama.cpp) (MIT License) с собственным JNI-мостом:

| Параметр | Значение |
| :--- | :--- |
| **Приложение** | `com.dmlabs.localforge` · `v0.1.0-beta` (`versionCode: 1`) |
| **Текущий APK** | `LocalForge-v0.1.0-beta-arm64.apk` (`release`, подписанный, `14.2 МБ` / `14 889 228` байт) |
| **Android SDK** | `minSdk 26` · `compileSdk 35` · `targetSdk 35` |
| **Целевой ABI** | `arm64-v8a` |
| **Версия `llama.cpp`** | коммит `98c03e1` (`2026-12-16`) |
| **NDK / CMake** | `27.0.12077973` / `3.22.1` |
| **Бэкенд и флаги** | Только CPU: `GGML_SYSTEM_ARCH="ARM"`, `GGML_CPU_KLEIDIAI=OFF`, `GGML_OPENMP=OFF`, `GGML_LLAMAFILE=OFF`, `LLAMA_CURL=OFF` (Vulkan/OpenCL отключены) |
| **Флаги C++** | `-O3 -fexceptions -frtti`, `-DANDROID_STL=c++_shared`, `C++17 / C11` |
| **Потоки CPU** | `availableProcessors().coerceIn(2, 4)` (от 2 до 4 потоков) |
| **R8 / Shrink** | `isMinifyEnabled = true`, `isShrinkResources = true`, `debuggable = false` |
| **Подпись** | `CN=LocalForge, OU=DM Labs, O=DM Labs, L=Almaty, ST=Almaty, C=KZ` |

**Нативные библиотеки внутри `lib/arm64-v8a/`:**

| Библиотека | Размер | Назначение |
| :--- | :---: | :--- |
| `liblocalforge_llama.so` | `61 936` Б | JNI-мост LocalForge |
| `libllama.so` | `4 715 816` Б | Ядро инференса `llama.cpp` |
| `libllama-common.so` | `5 038 032` Б | Вспомогательные утилиты `llama.cpp` |
| `libggml.so` | `57 728` Б | Диспетчер тензорных операций `ggml` |
| `libggml-cpu.so` | `911 376` Б | CPU-бэкенд `ggml` (ARM) |
| `libggml-base.so` | `869 344` Б | Базовый рантайм `ggml` |
| `libc++_shared.so` | `1 292 896` Б | Стандартная библиотека C++ |
| `libandroidx.graphics.path.so` | `10 096` Б | AndroidX Graphics |
| `libdatastore_shared_counter.so` | `7 112` Б | AndroidX DataStore |

---

## Тесты производительности

Подтверждённые логи замеров скорости (`tok/s`) и нагрева для сборки `v0.1.0-beta` пока не опубликованы. Таблица будет пополняться по мере тестирования на реальных смартфонах (без зарядки, при стабильной температуре батареи).

Хотите добавить свой замер? Откройте тикет в **[Issues](https://github.com/chiperdm/localforge/issues)** и укажите: модель смартфона, SoC и объём ОЗУ, версию Android, модель `.gguf`, пресет (`LOW`–`MAX`), скорость `tok/s` из ответа и изменение температуры батареи.

---

## Системные требования

| Параметр | Минимум | Рекомендуется |
| :--- | :--- | :--- |
| **ОС и ABI** | Android 8.0 (API 26), `arm64-v8a` | Android 12+, `arm64-v8a` |
| **ОЗУ** | 4 ГБ (для `1.5B–1.7B`) | 6–12+ ГБ (для `3B–4B` и контекста `8K–16K`) |
| **Свободное место** | 2 ГБ | 5+ ГБ |

---

## Установка и проверка SHA-256

1. Скачайте `LocalForge-v0.1.0-beta-arm64.apk` (`v0.1.0-beta`) со страницы **[Releases](https://github.com/chiperdm/localforge/releases/latest)**.
2. Сверьте контрольную сумму `SHA-256` перед установкой:

**Windows (PowerShell):**
```powershell
Get-FileHash .\LocalForge-v0.1.0-beta-arm64.apk -Algorithm SHA256
```

**macOS / Linux / Termux (Android):**
```bash
sha256sum LocalForge-v0.1.0-beta-arm64.apk
```

Ожидаемый `SHA-256` для `LocalForge-v0.1.0-beta-arm64.apk` (`v0.1.0-beta`):
```text
44BB40BCF7D77766B384EF53A2451AD233796C55E6E11DDDB254DF42009F0F92
```

**SHA-256 сертификата подписи:**
```text
fb81321757e48ef7a1f3df6869c92bd437893207763160f89eaeca4d1271831e
```

3. Установите `.apk` на смартфон (при необходимости разрешите установку из неизвестных источников), откройте библиотеку и скачайте `.gguf` модель или импортируйте свой файл с устройства.

---

## Известные ограничения

- **Бета-версия (`v0.1.0-beta`):** подписанная release-сборка с R8 прошла юнит-тесты; на живых устройствах может потребоваться дополнительная полировка edge-кейсов.
- **Только `arm64-v8a`:** 32-битные устройства (`armeabi-v7a`) не поддерживаются.
- **Только CPU-инференс:** Vulkan / OpenCL / KleidiAI / OpenMP отключены в текущей сборке ради стабильности и совместимости.
- **Превью только для веба:** песочница запускает `HTML / CSS / JS`; код на других языках можно генерировать и редактировать, но не исполнять внутри приложения.
- **Нагрев и лимиты памяти:** при перегреве (`≥ 42.0 °C` или `≥ 40.0 °C` на зарядке) либо заряде `< 11%` без зарядки генерация ставится на паузу модулем `ThermalGuard`.
- **Закрытый исходный код:** распространяется бесплатно в виде готовых APK; движок основан на открытом `llama.cpp` (MIT License).

---

## Приватность

- Чаты, файлы проектов и модели хранятся **только локально** на устройстве.
- В манифесте отключены резервное копирование (`allowBackup="false"`) и незашифрованный HTTP-трафик (`usesCleartextTraffic="false"`).
- Нет аккаунтов, облачных серверов, аналитики и рекламы.
- Сетевые запросы идут к `huggingface.co` — только при поиске и загрузке моделей.

---

## Changelog

### `v0.1.0-beta` (`versionCode: 1`)
- Первая подписанная **release-сборка** с R8-минификацией и сжатием ресурсов (`14.2 МБ`, `debuggable = false`).
- **JNI и UTF-8 стриминг:** переход с `NewStringUTF` на `jbyteArray` (`emit_bytes` с `DeleteLocalRef` и `ExceptionCheck`) + `StreamingUtf8Decoder` на стороне Kotlin — исправлены потенциальные `CheckJNI` / `SIGABRT` вылеты на 4-байтовых эмодзи и рваных многобайтовых последовательностях.
- **Адаптивная иконка:** добавлены vector/adaptive/monochrome иконки и PNG всех плотностей + `docs/app_icon.png`.
- **`ThermalGuard`:** добавлен флаг `RECEIVER_NOT_EXPORTED` и `@Synchronized` при регистрации/снятии ресивера.
- **`GgufReader`:** усилена валидация битых `.gguf` файлов (проверки `fileSize >= 24`, лимиты на `kvCount`, массивы, строки и переполнение смещения).
- **`ModelDownloadWorker`:** корректная обработка HTTP `416` (удаление `.part` + `retry()`) и `401/403/404` (`failure()`).
- **`LibraryViewModel`:** очистка временного файла при ошибке парсинга `.gguf` и обработка `SecurityException`.
- **`PreviewScreen`:** освобождение `WebView` через `DisposableEffect` и заглушка для пустого проекта.
- **R8 / ProGuard:** добавлены `-keep` правила для `LlamaEngine`, `kotlinx.serialization`, `Room`, `WorkManager` и `DataStore`.
- Базовый функционал: нативный движок `llama.cpp` (`98c03e1`, `arm64-v8a`), чат с `<think>` и 4 пресетами (`LOW`–`MAX`), код-режим (`SEARCH / REPLACE` + `Undo`), каталог из 8 моделей (`Q4_K_M`) и поиск по Hugging Face.

---

<div align="center">

Разработано в **DM Labs** · [@chiperdm](https://github.com/chiperdm) · [Сообщить о баге](https://github.com/chiperdm/localforge/issues)

</div>
