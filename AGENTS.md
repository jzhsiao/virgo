# PROJECT KNOWLEDGE BASE

**Generated:** 2026-04-14
**Commit:** 18e0a80
**Branch:** master

## OVERVIEW

Minimalist virtual desktop manager for Windows. Single-file C89 program (~370 lines) using raw Win32 API with zero dependencies. Produces a sub-10KB tray-icon executable. Fork of `papplampe/virgo` with ALT+Backspace "previous desktop" feature. 6 virtual desktops.

## STRUCTURE

```
virgo/
  virgo.c       # Entire application: structs, Win32 logic, entry point
  Makefile      # MinGW GCC build (C89, -nostdlib, extreme size optimization)
  virgo.rc      # Windows resource file (icon embedding)
  virgo.ico     # Tray icon asset
```

## WHERE TO LOOK

| Task | Location | Notes |
|------|----------|-------|
| Desktop switching logic | `virgo.c:315-334` | `virgo_go_to_desk`, `virgo_go_to_previous_desk` |
| Window move between desktops | `virgo.c:299-313` | `virgo_move_to_desk` |
| Hotkey registration | `virgo.c:271-287` | `virgo_init` — ALT+N, CTRL+N, quit, suspend, backspace |
| Hotkey dispatch (message loop) | `virgo.c:351-367` | `__main` — wParam-based routing |
| Tray icon rendering | `virgo.c:70-84` | `trayicon_draw` — GDI text-to-icon |
| Tray icon tooltip | `virgo.c:95-100` | `NIF_TIP` with hotkey help text |
| Dynamic array (stb stretchy buf) | `virgo.c:5-15` | `sb_push`/`sb_free` macros using Win32 heap |
| Window enumeration/cleanup | `virgo.c:210-234` | `enum_func`, `virgo_update` |
| Crash recovery | `virgo.c:253-269` | `recover_func`, `virgo_recover` — shows hidden windows on startup |
| Single-instance guard | `virgo.c:343-348` | `CreateMutex` prevents duplicate instances |
| Build flags | `Makefile:4-6` | CFLAGS/LDFLAGS — extreme optimization chain |

## CONVENTIONS

- **C89 strict**: `-std=c89 -pedantic`. No C99+ features (no `//` comments, no mixed declarations).
- **Tab indentation**, K&R brace style. Format with `make format` (astyle).
- **All functions `static`** except `__main` entry point.
- **No C runtime**: `-nostdlib -fno-builtin`. Use `HeapAlloc`/`HeapReAlloc` instead of `malloc`. Use `ExitProcess()` instead of `exit()`.
- **Win32 API only**: `gdi32`, `user32`, `shell32`, `kernel32`. Zero external deps.

## ANTI-PATTERNS (THIS PROJECT)

- **Never** use `malloc`/`free`/`printf` or any CRT function — binary links no C runtime.
- **Never** use C99+ syntax — strict C89 enforced by compiler flags.
- **Never** add external dependencies — the sub-10KB binary size is a design goal.
- Fork additions (lines 40, 262, 299, 310-312) use **spaces instead of tabs** — inconsistent with project style. Run `make format` after edits.
- **Never** suppress hotkey registration failures with `ExitProcess` — non-fatal skip is the convention.

## UNIQUE STYLES

- Entry point is `void __main(void)` via `__asm__("__main")` — bypasses CRT entirely. Linker flag `-Wl,-e,__main`.
- `stb__sb*` stretchy buffer macros (Sean Barrett style) reimplemented over Win32 heap API.
- Hotkey IDs encode both desktop index and action type: even IDs = switch (`ALT`), odd IDs = move (`CTRL`). Special IDs at `NUM_DESKTOPS*2+{0,1,2}` for quit/suspend/previous.
- `MOD_NOREPEAT` guard-defined for older SDK headers (line 17-19).

## COMMANDS

```bash
make                  # Build virgo.exe (requires MinGW GCC + MSYS2)
make ARCH=64          # 64-bit build
make clean            # Remove .o/.exe/.res
make format           # astyle K&R formatting
```

## NOTES

- **Cannot build on macOS/Linux** — requires MinGW cross-compiler or Windows/MSYS2.
- `.gitattributes` references `*.h` files but none exist — dead config.
- `NUM_DESKTOPS` (line 21) is compile-time configurable, currently set to 6.
- No tests, no CI, no linting beyond astyle. Manual release workflow.
