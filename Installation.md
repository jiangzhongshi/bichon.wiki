
## Installation via CMake [![CMake](https://github.com/jiangzhongshi/bichon/actions/workflows/cmake.yml/badge.svg)](https://github.com/jiangzhongshi/bichon/actions/workflows/cmake.yml)
Our system is developed in a Linux environment, with GCC-9 and Clang-12, and is tested on macOS and ~~Windows~~ (TODO). 
Please refer to [cmake.yml](.github/workflows/cmake.yml) for a more detailed setup.

```bash
mkdir build
cd build
cmake -DCMAKE_BUILD_TYPE=Release ../
make -j4
```

## Windows Installation
Currently work-in-progress.