# minilibx_repo

Vendored mirror of 42's MiniLibX graphics library in three platform variants (Linux/X11, macOS OpenGL, and macOS Metal).

This repository does not contain original work by the repository owner. It is kept as a dependency for my 42 graphics work: the [miniRT](https://github.com/Tuncayarda/miniRT) Makefile clones this repository into `libs/mlx`.

## Variants

| Directory | Target platform | Backend / languages | Build artifact |
| --- | --- | --- | --- |
| `minilibx_linux/` | Linux, FreeBSD, macOS (XQuartz) | X11 / XShm (C) | `libmlx.a`, `libmlx_<OS>.a`, `test/mlx-test` |
| `minilibx_opengl/` | macOS | AppKit + OpenGL (Objective-C, C) | `libmlx.a` |
| `minilibx_metal/` | macOS | Cocoa + Metal / MetalKit (Swift, C) | `libmlx.dylib` |

All three variants share the core MiniLibX C API declared in their respective `mlx.h` headers (window creation, pixel drawing, off-screen images, event hooks, and XPM loading), with a few per-variant differences:

- `minilibx_linux` adds `mlx_loop_end`, `mlx_destroy_display`, `mlx_set_font`, and `mlx_get_screen_size`. It does not include a PNG loader.
- `minilibx_opengl` adds `mlx_png_file_to_image` (via `zlib`).
- `minilibx_metal` adds `mlx_png_file_to_image`, `mlx_get_screen_size`, and `mlx_sync` (`MLX_SYNC_IMAGE_WRITABLE`, `MLX_SYNC_WIN_FLUSH_CMD`, `MLX_SYNC_WIN_CMD_COMPLETED`).

## Cloning

```sh
git clone https://github.com/Tuncayarda/minilibx_repo.git
cd minilibx_repo
```

## Building and linking

### macOS (OpenGL)

Requires macOS with Xcode Command Line Tools (`cc`, `make`, `ar`, `ranlib`, and the system `OpenGL`, `AppKit`, and `zlib` libraries).

```sh
make -C minilibx_opengl
```

This builds `minilibx_opengl/libmlx.a`. Link a C program against it with:

```sh
cc main.c -Iminilibx_opengl -Lminilibx_opengl -lmlx -framework OpenGL -framework AppKit -lz -o app
```

To remove build outputs:

```sh
make -C minilibx_opengl clean
```

### Linux / X11

Requires `gcc` (or `clang` on FreeBSD/macOS), `make` (`gmake` on FreeBSD), X11 development headers (`X11/Xlib.h`), and the XShm extension (`X11/extensions/XShm.h`). On Debian/Ubuntu, `minilibx_linux/README.md` lists `gcc`, `make`, `xorg`, `libxext-dev`, and `libbsd-dev`; on macOS it requires XQuartz.

```sh
make -C minilibx_linux
```

`Makefile` invokes `./configure`, which locates the X11 include path, generates `Makefile.gen` and `test/Makefile.gen` from the `Makefile.mk` templates, and builds `libmlx.a`, `libmlx_<OS>.a`, and `test/mlx-test`.

Link against it with:

```sh
cc main.c -Iminilibx_linux -Lminilibx_linux -lmlx -lXext -lX11 -lm -o app
```

Add `-lbsd` on Linux distributions where required (as in `minilibx_linux/test/Makefile.mk`). Clean with `make -C minilibx_linux clean`.

### macOS (Metal)

`minilibx_metal/Makefile` invokes `swiftc` and `cc` to compile Swift modules (`mlx_image.swift`, `mlx_window.swift`, `mlx_init.swift`, `interface.swift`) and C helpers (`mlx_xpm.c`, `mlx_png.c`, `mlx_string_put.c`) into the dynamic library `libmlx.dylib`:

```sh
make -C minilibx_metal
```

As documented in `minilibx_metal/mlx.h` and `minilibx_metal/man/man3/mlx.3`, callers link with `-Lminilibx_metal -lmlx` and make `libmlx.dylib` discoverable at runtime (for example in `./` or via `DYLD_LIBRARY_PATH`).

Note: `minilibx_metal` does not build out of the box on recent Apple Swift toolchains (see Known limitations below).

## Repository structure

```text
minilibx_repo/
├── minilibx_linux/     # X11 C implementation, configure script, man pages, test suite, LICENSE
├── minilibx_metal/     # Swift + C Metal implementation, Makefile, man pages
└── minilibx_opengl/    # Objective-C + C OpenGL implementation, Makefile
```

## Known limitations

- **macOS Metal build failure on current Swift toolchains**: `minilibx_metal/Makefile` passes both `-c` and `-emit-module` with `-o $@` in its `%.swiftmodule` rule. On newer `swift-driver` versions (verified on Apple Swift 6.4.2), `make -C minilibx_metal` aborts with `Fatal error: multiple producers for output mlx_image.swiftmodule`.
- **macOS OpenGL deprecation warnings**: Apple deprecated OpenGL in macOS 10.14. `minilibx_opengl` still compiles to `libmlx.a` on Apple Silicon macOS, but emits deprecation and non-prototype C warnings.
- **Unused source files**: `minilibx_opengl/mlx_opengl.m` is not listed in `minilibx_opengl/Makefile`. `minilibx_linux/mlx_ext_randr.c`, `minilibx_linux/mlx_lib_xpm.c`, and `minilibx_linux/mlx_xpm.c.ok` are not listed in `minilibx_linux/Makefile.mk`.

## Upstream attribution

MiniLibX was originally written by Olivier Crouzet for Ecole 42 (and earlier at Epitech), as noted in the source headers, man pages, and [`minilibx_linux/README.md`](minilibx_linux/README.md):

- `minilibx_linux/` mirrors `42Paris/minilibx-linux` and includes [`minilibx_linux/LICENSE`](minilibx_linux/LICENSE) (BSD 2-Clause, Copyright (c) 2021, Ecole 42), with man pages attributed to Olivier Crouzet (2002-2014).
- `minilibx_metal/` contains author notices for Olivier Crouzet in `mlx.h` and `mlx_xpm.c`, and copyright notices (`2002-2019 - Olivier Crouzet`) in `minilibx_metal/man/man3/*.3`. It does not include a separate license file.
- `minilibx_opengl/` contains author notices for Olivier Crouzet in `mlx.h`, `mlx_int.h`, `mlx_new_window.h`, and several `.c`/`.m` files. It does not include a separate license file.
