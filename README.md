# archlinux-llvm-toolchain

Custom Arch Linux dummy/meta `PKGBUILD`s for replacing GNU toolchain packages with LLVM equivalents.

> [!WARNING]
> Some packages in this repository (such as `binutils-llvm`) are based on **CachyOS PKGBUILDs** rather than vanilla Arch Linux PKGBUILDs, and may contain CachyOS-specific assumptions or metadata.

> [!CAUTION]
> Expect differences or missing behavior. It is not recommended to use this if any code or tools you already use depend on GNU-specific quirks. For more details, see [llvm-mingw's README on known issues](https://github.com/mstorsjo/llvm-mingw#known-issues).

## Packages

### `binutils-llvm` (`1.0-1`)
Dummy `binutils` package (`provides=(binutils)`, `conflicts=(binutils binutils-multilib)`) that depends on `llvm` and `lld` and symlinks replaceable `/usr/bin` utilities to their LLVM equivalents:

- `addr2line` → `llvm-addr2line`
- `ar` → `llvm-ar`
- `c++filt` → `llvm-cxxfilt`
- `dwp` → `llvm-dwp`
- `ld` → `ld.lld`
- `nm` → `llvm-nm`
- `objcopy` → `llvm-objcopy`
- `objdump` → `llvm-objdump`
- `ranlib` → `llvm-ranlib`
- `readelf` → `llvm-readelf`
- `size` → `llvm-size`
- `strings` → `llvm-strings`
- `strip` → `llvm-strip`

Intentionally omitted: `as` (`llvm-as` is the LLVM IR assembler, not a native assembler), `ld.bfd`, `ld.gold`, `elfedit`, `gprof`, `gprofng*`, `gp-*`, and GNU binutils shared libraries (`libbfd`, `libopcodes`, `libctf.so`, `libgprofng.so`, `libsframe.so`).

### `base-devel-llvm` (`1-1`)
Replacement for `base-devel` (`provides=(base-devel)`, `conflicts=(base-devel)`) based on Arch Linux's `base-devel` (`1-2`), swapping `binutils` for `binutils-llvm`, omitting `gcc`, and adding `clang`.

### `gcc-headers` (`16.2.1+r501+g4c5507b1d4e9-2`)
C/C++ headers, libraries (including static archives), CRT objects, specs, and libstdc++ extras extracted from CachyOS's prebuilt `gcc` package (binaries, compiler plugins, LTO plugins, and GCC-specific docs/locales removed). Matches the version of CachyOS `toolchain/gcc`. Provides `gcc=${pkgver}-${pkgrel}` and conflicts with `gcc`.

## Building & Installing

Build and install from each package directory:

```bash
cd binutils-llvm && makepkg -si
cd ../base-devel-llvm && makepkg -si
cd ../gcc-headers && makepkg -si
```

Or build all and install together with `pacman`:

```bash
(cd binutils-llvm && makepkg -d)
(cd base-devel-llvm && makepkg -d)
(cd gcc-headers && makepkg -d)
sudo pacman -S lld
sudo pacman -U binutils-llvm/binutils-llvm-*.pkg.tar.zst base-devel-llvm/base-devel-llvm-*.pkg.tar.zst gcc-headers/gcc-headers-*.pkg.tar.zst
```

## License

The `PKGBUILD`s and repository files are licensed under the [0BSD License](LICENSE). Individual packages retain the licenses of the upstream software/metadata they provide.
