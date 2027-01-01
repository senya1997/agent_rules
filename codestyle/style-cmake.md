# CMake Code Style

Основной подход — Modern CMake (Target-Based CMake). Правила распространяются на `CMakeLists.txt` и файлы `*.cmake`.

## Основные правила

- В существующих файлах сохранять принятый стиль.
- Не переформатировать участки, не связанные с задачей.
- В новых файлах применять правила этого документа.
- Не повышать минимальную версию CMake без необходимости.

## gersemi

Для форматирования использовать [gersemi 0.30.3](https://pypi.org/project/gersemi/0.30.3/) с общей конфигурацией [`.gersemirc`](./.gersemirc).
При установке фиксировать версию пакета `gersemi==0.30.3`. Проверить установленную версию можно командой `gersemi --version`.

Команды ниже выполнять из корня workspace. Вместо `example/CMakeLists.txt` указать путь к нужному `CMakeLists.txt` или файлу `*.cmake`.
Передавать путь к общей конфигурации через `--config`, поскольку она хранится отдельно от проектов.

Для проверки без изменения файла использовать `--check` вместе с `--diff`.

```bash
gersemi --config agent_rules/codestyle/.gersemirc --check --diff example/CMakeLists.txt
```

Код возврата `0` означает, что форматирование не требуется, `1` — что gersemi предлагает изменения.

Для форматирования всего файла использовать `--in-place`.

```bash
gersemi --config agent_rules/codestyle/.gersemirc --in-place example/CMakeLists.txt
```

Если в существующем файле есть несвязанные отличия, ограничить форматирование изменённым участком.
Например, для строк с 10-й по 25-ю сначала проверить результат, затем применить его и просмотреть изменения.

```bash
gersemi --config agent_rules/codestyle/.gersemirc --line-ranges 10-25 --check --diff example/CMakeLists.txt
gersemi --config agent_rules/codestyle/.gersemirc --line-ranges 10-25 --in-place example/CMakeLists.txt
```

В исключительных случаях, когда форматирование ухудшает читаемость, допускается отключить его для небольшого блока.
Например, можно сохранить выравнивание столбцов в таблице значений.

```cmake
# gersemi: off
set(color_table
    red    255   0   0
    green    0 255   0
    blue     0   0 255
)
# gersemi: on
```

Параметр `unsafe: false` включает дополнительные проверки gersemi. Они не гарантируют успешную сборку проекта.
Именование, регистр ключевых слов и архитектурные правила проверять при ревью.

См. [Usage](https://github.com/BlankSpruce/gersemi/blob/0.30.3/README.md#usage) и [Formatting](https://github.com/BlankSpruce/gersemi/blob/0.30.3/README.md#formatting) в README gersemi 0.30.3.

## Форматирование

| Параметр | Правило |
|---|---|
| Отступ | 4 пробела |
| Табуляция | Не используется |
| Максимальная длина строки | 128 символов. Исключения допустимы для неделимых выражений и путей |
| Команды CMake | `lowercase` |
| Пользовательские функции | `snake_case` |
| Ключевые слова команд | `UPPERCASE` |
| Пробел перед открывающей скобкой | Не ставится |
| Закрывающие управляющие конструкции | `endif()`, `endforeach()`, `endfunction()` без аргументов |
| Многострочные списки | По одному элементу в строке |
| Закрывающая скобка многострочной команды | На отдельной строке, на уровне начала команды |
| Булевы значения | `ON` и `OFF` |
| Окончания строк | LF |

Переносы строк определяет gersemi в режиме `list_expansion: favour-expansion`.
Короткие вызовы могут оставаться однострочными. Списки из нескольких значений gersemi может развернуть даже в пределах 128 символов.

- В многострочных вызовах команд `target_*` имя цели размещать на отдельной строке после открывающей скобки.
- Имя цели и ключевые слова групп (`PRIVATE`, `PUBLIC`, `INTERFACE`) размещать с отступом в один уровень относительно команды.
- Элементы развёрнутой группы размещать по одному в строке с дополнительным уровнем отступа относительно ключевого слова.
- Ключевое слово с одним значением можно оставлять в одной строке, например `VERSION 1.0.0`.

Логически связанные команды объединяются в блоки, разделённые пустыми строками. Не следует выравнивать аргументы дополнительными пробелами по длине имени цели.

### Пример

В примерах используется условный проект `drawing`. Фрагменты иллюстрируют отдельные правила и могут описывать разные варианты одной цели.

```cmake
cmake_minimum_required(VERSION 3.22)

project(drawing VERSION 1.0.0 LANGUAGES C)

option(DRAWING_ENABLE_LOGGING "Enable logging" ON)

add_library(drawing_canvas STATIC)
add_library(drawing::canvas ALIAS drawing_canvas)

target_sources(
    drawing_canvas
    PRIVATE
        src/canvas.c
        src/pixel.c
)

target_include_directories(drawing_canvas PUBLIC include PRIVATE src)

target_compile_features(drawing_canvas PUBLIC c_std_11)

if(DRAWING_ENABLE_LOGGING)
    target_compile_definitions(drawing_canvas PRIVATE DRAWING_ENABLE_LOGGING=1)
endif()
```

## Именование

### Переменные

Имена переменных должны отражать их назначение и область применения.

- Локальные переменные, аргументы функций и внутренние временные переменные — `snake_case`.
- Переменные общей конфигурации проекта, параметры сборки (`option()`) и переменные кеша — `PROJECT_UPPER_SNAKE_CASE`.

Вместо `PROJECT` подставлять фиксированный префикс конкретного проекта. Префикс обязателен для пользовательских переменных кеша и общих параметров проекта.

```cmake
set(source_dir "${CMAKE_CURRENT_SOURCE_DIR}/src")

set(source_files
    canvas.c
    pixel.c
)

set(DRAWING_DEFAULT_COLOR "black")

option(DRAWING_BUILD_TESTS "Build unit tests" OFF)

set(DRAWING_ASSETS_DIR "" CACHE PATH "Directory with drawing assets")

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
```

Не переименовывать встроенные переменные CMake и переменные сторонних пакетов ради соответствия локальному кодстайлу.

### Цели (targets)

- Для имён собственных целей использовать `snake_case` с префиксом проекта, чтобы избежать конфликтов.
- Для библиотек, используемых другими компонентами, создавать псевдонимы с пространством имён вида `project::target_name`.
- Если у зависимости есть цель с пространством имён, отдавать ей предпочтение.
- Сохранять исходные имена импортированных целей сторонних библиотек.

```cmake
add_library(drawing_color STATIC color.c)
add_library(drawing::color ALIAS drawing_color)

add_library(drawing_logger STATIC logger.c)
add_library(drawing::logger ALIAS drawing_logger)

add_executable(drawing_app main.c)

target_link_libraries(
    drawing_app
    PRIVATE
        drawing::color
        drawing::logger
)
```

Синтаксис с `::` позволяет CMake сообщить об отсутствии псевдонима (`ALIAS`) или импортированной цели (`IMPORTED`) и предотвратить передачу произвольного имени библиотеки компоновщику.

### Функции и макросы

- Пользовательские функции и макросы именовать в `snake_case` с префиксом проекта.
- Аргументы функций именовать в `snake_case`.
- Предпочитать функции (`function()`) макросам (`macro()`), поскольку функция создаёт отдельную область видимости переменных.
- Использовать макросы только при обоснованной необходимости работы в области видимости вызывающего кода.

```cmake
function(drawing_enable_warnings target_name)
    target_compile_options(
        ${target_name}
        PRIVATE
            -Wall
            -Wextra
            -Wpedantic
    )
endfunction()
```

Пример предназначен для компиляторов, совместимых с GCC.

## Архитектурные правила

### Target-Based CMake

Для каждой цели явно указывать её исходные файлы, требования к компиляции, зависимости и параметры компоновки.

Для заголовочных файлов достаточно указать каталоги через `target_include_directories()`. Перечислять отдельные заголовочные файлы в `target_sources()` необязательно.

Предпочтительно использовать команды, действующие на конкретную цель, вместо изменения состояния всего каталога или проекта.

| Не рекомендуется по умолчанию | Предпочтительный подход |
|---|---|
| `include_directories()` | `target_include_directories()` |
| `add_definitions()` | `target_compile_definitions()` |
| `add_compile_options()` | `target_compile_options()` |
| `link_directories()` | Импортированные цели (`IMPORTED`) или полные пути к библиотекам |
| `link_libraries()` | `target_link_libraries()` |
| `set(CMAKE_C_FLAGS ...)` | `target_compile_options()` |
| `set(CMAKE_C_STANDARD ...)` | `target_compile_features()` |
| `set(CMAKE_POSITION_INDEPENDENT_CODE ON)` | Свойство цели `POSITION_INDEPENDENT_CODE` |
| `add_link_options()` | `target_link_options()` |

Применение команд уровня каталога и глобальных настроек должно быть обосновано, например при настройке инструментов сборки (toolchain) или общих политик сборки.

Так можно включить генерацию позиционно-независимого кода для конкретной библиотеки.

```cmake
set_target_properties(
    drawing_canvas
    PROPERTIES
        POSITION_INDEPENDENT_CODE
            ON
)
```

Не следует вручную копировать пути к каталогам заголовочных файлов и флаги зависимостей между целями. Необходимые требования должны передаваться через интерфейсы целей.

### Области видимости `PRIVATE`, `PUBLIC`, `INTERFACE`

По умолчанию использовать `PRIVATE`. Применять `PUBLIC` и `INTERFACE` только при необходимости передачи требований потребителям цели.

| Область видимости | Требования к компиляции самой цели | Требования к компиляции потребителей цели |
|---|:---:|:---:|
| `PRIVATE` | Да | Нет |
| `PUBLIC` | Да | Да |
| `INTERFACE` | Нет | Да |

```cmake
target_link_libraries(drawing_canvas PUBLIC drawing::color PRIVATE drawing::logger)
```

- `PUBLIC` — требования необходимы как самой цели, так и её потребителям (например, если публичные заголовки используют типы другой библиотеки).
- `PRIVATE` — требования необходимы только реализации цели.
- `INTERFACE` — требования необходимы только потребителям цели.

Даже `PRIVATE`-зависимости статической библиотеки могут транзитивно участвовать в итоговой компоновке. При этом статическая библиотека не передаёт потребителям требования этих зависимостей к компиляции.

### Исходные файлы

Явно перечислять компилируемые исходные файлы цели. Не применять `file(GLOB ...)` и `file(GLOB_RECURSE ...)` для автоматического поиска компилируемых исходников, включая вариант с `CONFIGURE_DEPENDS`.

```cmake
add_library(
    drawing_canvas
    STATIC
    canvas.c
    pixel.c
    line.c
)
```

Если список исходных файлов формируется отдельно или из нескольких каталогов, использовать `target_sources()`.

```cmake
add_library(drawing_canvas STATIC)

target_sources(
    drawing_canvas
    PRIVATE
        canvas.c
        pixel.c
        line.c
)
```

Изменения состава цели должны быть видны в выводе `git diff`.

### Пути и независимость компонентов

Без необходимости не привязывать внутренние пути модулей к корневым каталогам исходных файлов и сборки.

Предпочтительные переменные для локальных путей приведены в таблице.

| Переменная | Назначение |
|---|---|
| `CMAKE_CURRENT_SOURCE_DIR` | Каталог исходных файлов, соответствующий текущему `CMakeLists.txt` |
| `CMAKE_CURRENT_BINARY_DIR` | Каталог сборки, соответствующий текущему `CMakeLists.txt` |
| `CMAKE_CURRENT_LIST_DIR` | Каталог обрабатываемого файла CMake |
| `CMAKE_CURRENT_FUNCTION_LIST_DIR` | Каталог файла, в котором определена функция |

`CMAKE_SOURCE_DIR` использовать только тогда, когда нужен корневой каталог исходных файлов, а `CMAKE_BINARY_DIR` — когда нужен корневой каталог сборки.

Компоненты по возможности должны оставаться пригодными для подключения из другого проекта через `add_subdirectory()`.

## Организация проекта

### Рекомендуемая структура каталогов

```text
drawing/
├── CMakeLists.txt
├── CMakePresets.json
├── cmake/
│   ├── compiler_options.cmake
│   ├── dependencies.cmake
│   ├── functions.cmake
│   └── toolchains/
│       ├── arm_a9_baremetal.cmake
│       └── arm_a53_baremetal.cmake
├── libs/
│   ├── color/
│   │   ├── CMakeLists.txt
│   │   ├── include/
│   │   └── src/
│   ├── logger/
│   │   ├── CMakeLists.txt
│   │   ├── include/
│   │   └── src/
│   └── canvas/
│       ├── CMakeLists.txt
│       ├── include/
│       └── src/
├── apps/
│   ├── CMakeLists.txt
│   └── main.c
└── tests/
    ├── CMakeLists.txt
    └── test_canvas.c
```

Структура носит рекомендательный характер. Не создавать пустые каталоги и модули без необходимости.
При использовании общей конфигурации gersemi копировать `.gersemirc` в каждый проект не требуется.

- Корневой `CMakeLists.txt` описывает общую структуру проекта и параметры сборки.
- Каждый самостоятельный компонент описывает собственные цели в своём `CMakeLists.txt`.
- Переиспользуемые CMake-функции и общие настройки размещаются в каталоге `cmake/`.
- Toolchain-файлы размещаются в `cmake/toolchains/`.
- Конфигурации запуска CMake рекомендуется фиксировать в `CMakePresets.json`.

### Корневой `CMakeLists.txt`

```cmake
cmake_minimum_required(VERSION 3.22)

project(drawing VERSION 1.0.0 LANGUAGES C)

option(DRAWING_BUILD_TESTS "Build unit tests" OFF)
option(DRAWING_BUILD_APPS "Build applications" ON)

include(cmake/compiler_options.cmake)

add_subdirectory(libs/color)
add_subdirectory(libs/logger)
add_subdirectory(libs/canvas)

if(DRAWING_BUILD_APPS)
    add_subdirectory(apps)
endif()

if(DRAWING_BUILD_TESTS)
    enable_testing()
    add_subdirectory(tests)
endif()
```

Корневой файл не должен содержать детальные настройки всех целей проекта. Зависимости и общие настройки должны быть доступны в тех областях видимости, где они используются.

CMake 3.22 и стандарт C11 приведены для примера. Минимальную версию CMake и стандарт языка C выбирать с учётом требований проекта и возможностей поддерживаемых инструментов сборки.
