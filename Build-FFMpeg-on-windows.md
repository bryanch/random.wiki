[Reference](https://www.ffmpeg.org/platform.html#Microsoft-Visual-C_002b_002b-or-Intel-C_002b_002b-Compiler-for-Windows)
# Prerequisites
* Setup MSYS2 environment (refer to this [wiki](Setup-MSYS2-env)

# Install packages
```
// normal msys2 packages
pacman -S make pkg-config diffutils

// mingw-w64 packages and toolchains
pacman -S mingw-w64-x86_64-nasm mingw-w64-x86_64-gcc mingw-w64-x86_64-SDL2
```

