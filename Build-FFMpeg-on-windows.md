# References
* [FFMpeg platform specific](https://www.ffmpeg.org/platform.html#Microsoft-Visual-C_002b_002b-or-Intel-C_002b_002b-Compiler-for-Windows)
* [FFMpeg compilation guide for x64](https://trac.ffmpeg.org/wiki/CompilationGuide/WinRT#Windows10x64)

# Prerequisites
* Setup MSYS2 environment (refer to this [wiki](Setup-MSYS2-env))

# Clone the source
```
git clone git://source.ffmpeg.org/ffmpeg
```

Alternative options
* mirror on github: `https://github.com/FFmpeg/FFmpeg.git`
* Microsoft interop project at https://github.com/microsoft/FFmpegInterop
```
git clone --recursive git://github.com/microsoft/FFmpegInterop.git
```

# Install packages
```
// normal msys2 packages
pacman -S make pkg-config diffutils

// mingw-w64 packages and toolchains
pacman -S mingw-w64-x86_64-nasm mingw-w64-x86_64-gcc mingw-w64-x86_64-SDL2
```

# Build using MINGW-W64
configure, this step may take quite some minutes
```
./configure
```

build, as said in [the official instructions](https://www.ffmpeg.org/platform.html#Native-Windows-compilation-using-MinGW-or-MinGW_002dw64), use make -r to speed up the time for re-building
```
make -r 
```

# Build using MSVC
Refer to the [the official instructions](https://www.ffmpeg.org/platform.html#Native-Windows-compilation-using-MinGW-or-MinGW_002dw64), the `configure` step needs an extra parameter
```
./configure --toolchain=msvc
```

# Build with GPU acceleration support
Reference [the official instructions](https://developer.nvidia.com/ffmpeg)
1. Download the [CUDA toolkit](https://developer.nvidia.com/cuda-toolkit)
2. configure including CUDA headers
```
./configure --enable-cuda --enable-cuvid --enable-nvenc --enable-nonfree --enable-libnpp 
--extra-cflags=-I/usr/local/cuda/include --extra-ldflags=-L/usr/local/cuda/lib64
``` 
3. make
```
make -j 10
```