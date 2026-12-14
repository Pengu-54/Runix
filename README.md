# Runix

A universal file runner for Linux. Drop a file, Runix figures out the language and runs it — no IDE required.

> Born out of frustration with Linux file managers not having a proper "Run" option for scripts.

**Version 1.8**

## Features

- Supports 18 programming languages, plus JAR files and ELF binaries
- Drag & drop or file picker
- Compile-only or compile & run
- Program arguments (GUI and **CLI**)
- Custom compiler flags for C/C++ (`-std`, `-I`, `-include`, `-lm`, **optimization `-O0`…`-Ofast`**)
- **Automatic C/C++ library detection** (Qt, GTK, GLFW, Vulkan, SDL2, SFML, ncurses, curl, math, …)
- Decompile ELF binaries and JAR files (objdump, retdec, jadx)
- Recently run **files** and **commands** (copy the exact compile/run line)
- Add your own languages (custom interpreters and compilers)
- Configurable default terminal, compilers and decompiler
- Display backend setting (X11 / Wayland)
- Built-in help and one-click settings reset
- Keyboard shortcuts
- File manager integration via `.desktop` file ("Open with Runix")

## What's new in 1.8

- **CLI program arguments:** `runix script.py arg1 arg2`
- **`--file` mode** for running multiple files without treating later paths as arguments
- **Compiler optimization flags** in the C/C++ flags window (`-O0` … `-Ofast`, `-Os`, `-Oz`, `-Og`)
- More robust auto library detection (safe `pkg-config` handling)
- Failed compiles are no longer written to the command history
- History size warning when MRRC / recent-files lists grow large

## Supported Languages

| Language | Extension | Type |
|----------|-----------|------|
| Python | `.py` | Interpreted |
| JavaScript | `.js` | Interpreted |
| TypeScript | `.ts` | Interpreted |
| PHP | `.php` | Interpreted |
| Lua | `.lua` | Interpreted |
| Ruby | `.rb` | Interpreted |
| Perl | `.pl` | Interpreted |
| Bash | `.sh` | Interpreted |
| C | `.c` | Compiled |
| C++ | `.cpp` | Compiled |
| Go | `.go` | Compiled |
| Rust | `.rs` | Compiled |
| Dart | `.dart` | Compiled |
| Swift | `.swift` | Compiled |
| Kotlin | `.kt` | Compiled |
| Java | `.java` | Compiled |
| Assembly (NASM) | `.asm` | Compiled |
| C# | `.cs` | Compiled |
| JAR | `.jar` | Bytecode |
| ELF Binary | — | Binary |

> C# files are run with `dotnet run file.cs`, which needs a .NET SDK that supports running a single file.

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl+O` | Open file |
| `Ctrl+H` | Recently run files and commands |
| `Ctrl+.` | Open settings |
| `F5` | Run |
| `F6` | Compile only |
| `Esc` | Close file |

## Right-Click Menus

| Right-click on | What it does |
|----------------|--------------|
| **Run** button | Set program arguments |
| **Compile** button | Set C/C++ compiler flags (`.c` and `.cpp` only) |
| File button | Open the recently run files and commands list |

## Program Arguments

### In the window

Right-click the **Run** button to pass arguments to the program you are about to run. Type them the way you would in a shell:

```
5 --verbose "hello world"
```

The program receives three arguments: `5`, `--verbose` and `hello world`.

Notes:

- Works for interpreted languages, compiled languages (the compiled program receives them), JAR files and ELF binaries.
- Arguments set in the GUI are **single-use**. They are cleared after you run the file, and also when you select another file or close the current one (`Esc`).

### On the command line

Arguments after the first file are passed to the program:

```bash
runix script.py Alice 42
runix main.cpp --verbose
```

Rules:

| Command | Behavior |
|---------|----------|
| `runix file.py a b` | Run `file.py` with program args `a` `b` |
| `runix --file a.py b.py` | Run both files (no program args) |
| `runix --compile file.c` | Compile only (program args are ignored) |

`--file` only needs to appear once; every path after it is treated as a file to run, not as an argument.

## Compiler Flags (C / C++)

Right-click the **Compile** button to open the flags window. It is available for `.c` and `.cpp` files.

| Field | Passed to the compiler as | Example input |
|-------|---------------------------|---------------|
| `-std` | `-std=<value>` | `c++20` |
| `-I` | `-I<path>` | `/home/user/project/include` |
| `-include` | `-include <file>` | `config.h` |
| Optimization | `-O0` … `-O3`, `-Os`, `-Oz`, `-Og`, `-Ofast` | `-O2` (default `-O0` is not added) |
| `-lm` (checkbox) | `-lm` | Links the math library |

Press **Save** to apply the flags, then use **F5** (compile & run) or **F6** (compile only) as usual.

Notes:

- Flags are **single-use**. They are cleared after the file is compiled successfully, and also when you select another file or close the current one (`Esc`).
- If the compilation fails, the flags are kept so you can fix the code and try again.
- Runix uses your default C/C++ compiler (gcc/g++ or clang/clang++) from the settings.
- Paths containing spaces are supported.
- Manual flags work together with **automatic library detection** (see below).

## Automatic library detection (C / C++)

Before compiling a `.c` or `.cpp` file, Runix scans `#include` lines and adds linker / pkg-config flags when it recognizes a known library.

Built-in detections (defaults; stored in `~/.config/runix/librarys.json` on first use):

| Include (example) | Flags / pkg-config |
|-------------------|--------------------|
| `#include <QApplication>` | `pkg-config Qt6Widgets` (fallback Qt5Widgets) |
| `#include <GLFW/glfw3.h>` | `-lglfw -lGL -ldl` |
| `#include <vulkan/vulkan.h>` | `-lvulkan` |
| `#include <gtk/gtk.h>` | `pkg-config gtk4` (fallback gtk+-3.0) |
| `#include <math.h>` | `-lm` |
| `#include <curl/curl.h>` | `pkg-config libcurl` |
| `#include <SFML/Graphics.hpp>` | `pkg-config sfml-all` (fallback sfml-graphics) |
| `#include <SDL2/SDL.h>` | `pkg-config sdl2` |
| `#include <ncurses.h>` | `pkg-config ncurses` (fallback `-lncurses`) |

You can add more headers and flags from the **library** UI (or by editing `librarys.json`).

If `pkg-config` is missing or a package is not installed, Runix skips that entry instead of crashing. Install `pkgconf` for the best results.

The exact command Runix ran (including auto flags) appears under **Most Recently Run Command**.

## History (Ctrl+H)

- **Most Recently Run Files** — reopen a file you ran before.
- **Most Recently Run Command** — shows the exact command Runix ran, with any compiler flags and program arguments. Click a command to copy it to the clipboard, then paste it into a terminal.

Only successful compiles are recorded. If a history file grows very large (~1 MB), Runix can offer to reset it when the window opens.

## Custom Languages

Built-in languages work out of the box. For any other language, add it yourself in the **Add Language** window. Each language you add is saved as a small JSON file in `~/.config/runix/custom_lang/` (for example `.f90.json`).

The window asks for:

| Field | What to enter |
|-------|---------------|
| Exec | The command, using the placeholders below |
| File extension | For example `jl` or `.jl` (the dot is added for you) |
| Compiler or Interpreter name | The program Runix checks for, for example `julia` |
| Interpreter / Compile | Whether the file is run directly or compiled first |
| Compiled File Type Extension | `ELF` for a native program, or an extension such as `.jar` (compile only) |
| Execute command | How to run the compiled file (compile only, not used for `ELF`) |

### Placeholders

Write commands with these placeholders instead of real file names. Each placeholder must be a separate word, for example `-o rcc=compiledfile` (not `-orcc=compiledfile`):

| Placeholder | Replaced with |
|-------------|---------------|
| `rcc=file` | The full path of the file you are running |
| `rcc=compiledfile` | The compiled file name (without the folder). For `ELF` this is the file name without extension, otherwise the extension from "Compiled File Type Extension" is added |

### Examples

An interpreted language (Julia):

| Field | Value |
|-------|-------|
| Exec | `julia rcc=file` |
| File extension | `.jl` |
| Name | `julia` |
| Type | Interpreter |

A compiled language that produces a native program (Fortran):

| Field | Value |
|-------|-------|
| Exec | `gfortran rcc=file -o rcc=compiledfile` |
| File extension | `.f90` |
| Name | `gfortran` |
| Type | Compile |
| Compiled File Type Extension | `ELF` |

Notes:

- Extensions of built-in languages (`.py`, `.c`, ...) cannot be overridden.
- Custom file extensions appear in the file picker, and the **Compile** button shows up for languages of type Compile.
- Custom languages work from the command line too.
- To remove a language, delete its file from `~/.config/runix/custom_lang/`.

## Settings

Open the settings with `Ctrl+.` or the `...` button.

| Tab | What you can change |
|-----|---------------------|
| Default terminal | Which terminal Runix opens (Auto, Kitty, Konsole, Alacritty, GNOME Terminal, GNOME Console, Xfce Terminal) |
| Default compiler | C++ compiler (g++ / clang++) and C compiler (gcc / clang) |
| Default decompiler/disassembler | objdump or retdec for ELF binaries |
| Runix | Display backend, help and reset |

**Reset Settings** restores the default settings after a confirmation (custom languages and your library list under `~/.config/runix/` may be cleared depending on reset scope).

## Installation

### AUR / makepkg

```bash
git clone https://github.com/Pengu-54/Runix
cd Runix
# optional: set a real checksum
# makepkg -g >> PKGBUILD   # then replace sha256sums=('SKIP')
makepkg -si
```

Replace `sha256sums=('SKIP')` with the real checksum before publishing (`makepkg -g`).

### From a release tarball

```bash
# after extracting the v1.8 source
makepkg -si
```

## Dependencies

Required:

- Python 3
- PyQt6 (`python-pyqt6`)
- `file` (used to detect ELF binaries)
- A terminal emulator (Kitty, Konsole, Alacritty, GNOME Terminal, Xfce Terminal or GNOME Console)

Optional (install what you need):

- Language runtimes and compilers: `gcc`, `clang`, `nodejs`, `php`, `lua`, `ruby`, `perl`, a JDK, `go`, `rust`, `dart`, `swift`, `kotlin`, `nasm`, `dotnet`
- Auto-detect / libraries: `pkgconf`, Qt6, GLFW, Vulkan loader, GTK4/GTK3, SDL2, SFML, ncurses, curl
- `binutils` for objdump, `jadx` for JAR decompiling, `retdec` for ELF decompiling
- `libnotify` for decompile notifications
- `qt6-wayland` to run natively on Wayland

## Command Line Usage

```bash
runix                          # Open the window
runix file.py                  # Run a file
runix file.py arg1 arg2        # Run with program arguments
runix --file a.py b.py         # Run several files (not as args)
runix --compile file.c         # Compile only
runix --decompile binary       # Decompile an ELF binary or JAR

runix --setterminal Kitty      # Set the default terminal
runix --setccompiler gcc       # Set the default C compiler (gcc or clang)
runix --setcppcompiler g++     # Set the default C++ compiler (g++ or clang++)
```

## Security

Runix runs the file you give it without asking for confirmation. Only run files you trust, and be careful when making Runix the default app for a file type.

## License

[GNU General Public License v3.0](LICENSE)
