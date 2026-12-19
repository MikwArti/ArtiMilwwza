# PingOptimizer v2.4 (Шуточный консольный прикол)

> **Дисклеймер:** Это полностью безвредная консольная программа-розыгрыш (пранк), созданная исключительно для развлечения и дружеских шуток. Она **не** оптимизирует интернет-соединение, **не** меняет настройки системы и **не** наносит никакого вреда компьютеру.

## Что делает программа?
1. Имитирует процесс проверки и «оптимизации» сетевых настроек в консоли.
2. Очищает экран и выводит красный ASCII-череп с бесконечной строкой `XDDDD...`.
3. Не меняет файлы, реестр или сетевые параметры Windows. Закрывается обычным нажатием на крестик в углу окна (или `Ctrl + C`).

## Проверка безопасности и исходный код
В репозитории/архиве лежит полный исходный код программы (`pingopti.cpp`). 
Если вы сомневаетесь в безопасности готового `.exe` файла:
* Откройте файл `pingopti.cpp` в любом текстовом редакторе (Блокнот, VS Code) и проверьте код самостоятельно или через любую нейросеть.
* Вы можете удалить готовый `.exe` и скомпилировать программу сами из исходника.

### Почему Защитник Windows может ругаться на `.exe`?
Готовый исполняемый файл скомпилирован через MinGW (`g++`) со статической линковкой библиотек (`-static`) и без платной цифровой подписи. Нейросети антивирусов (например, `Wacatac.B!ml` в Microsoft Defender) часто выдают ложное срабатывание (`false positive`) на любые самописные консольные программы, собранные таким способом.

## Как скомпилировать самостоятельно (Windows)
Если у вас установлен компилятор `g++` (например, через MSYS2 или MinGW):

```bash
g++ pingopti.cpp -o PingOptimizer.exe -static -O2 -s
```
------------------------------------------------------------------------------------
# PingOptimizer v2.4 (Harmless Console Prank)

> **Disclaimer:** This is a completely harmless console prank program made purely for fun and joking around with friends. It does **not** actually optimize your internet connection, does **not** modify any system settings, and causes **zero** harm to your PC.

## What does it do?
1. Simulates a fake network analysis and "ping optimization" process in the console.
2. Clears the screen and displays a red ASCII skull followed by an endless `XDDDD...` stream.
3. Does not touch any files, the Windows Registry, or network adapters. You can close it anytime by clicking the window's close button (`X`) or pressing `Ctrl + C`.

## Safety & Source Code
The full source code (`pingopti.cpp`) is included in this repository/archive.
If you have any doubts about running the pre-compiled `.exe` file:
* Open `pingopti.cpp` in any text editor (Notepad, VS Code) to inspect the code yourself, or paste it into any AI assistant to verify what it does.
* Feel free to delete the provided `.exe` and compile the source code from scratch.

### Why might Windows Defender flag the `.exe`?
The pre-built executable is compiled using MinGW (`g++`) with static library linking (`-static`) and without a paid code-signing certificate. Antivirus machine-learning heuristics (such as Microsoft Defender's `Wacatac.B!ml`) frequently trigger false positives on custom C++ console apps compiled this way.

## How to Compile from Source (Windows)
If you have `g++` installed (e.g., via MSYS2 or MinGW), run the following command in your terminal:

```bash
g++ pingopti.cpp -o PingOptimizer.exe -static -O2 -s
```
