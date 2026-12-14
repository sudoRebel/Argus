# Argus

A lightweight C++20 task manager library for Linux, focused on process scanning, process control signals, and utility helpers.

## Requirements

- A C++ compiler supporting C++20 (`clang++ 13+` recommended, or `g++ 11+`)
- `ar` (LLVM `llvm-ar` or GNU `ar`, for building a static archive)
- Linux environment

## Project Structure

```text
├── include/
│   ├── operations.hpp   # Process control signals
│   ├── processes.hpp    # Process scanning
│   └── utils.hpp        # Utility functions
├── src/
│   ├── operations.cpp
│   ├── processes.cpp
│   └── utils.cpp
├── compile_flags.txt    # Editor configuration
└── README.md
```

## How to Setup

Clone the repository and enter the project directory:

```bash
git clone [https://github.com/sudoRebel/Argus.git](https://github.com/sudoRebel/Argus.git) && cd Argus
```

Because Argus does not use a `Makefile` or build system yet, choose one of the two integration methods below.

### Option 1: Build a Static Library (`libargus.a`)

Compile each source file in `src/` into an object file inside a `build/` directory, then archive them into `libargus.a`:

```bash
mkdir -p build
clang++ -std=c++20 -Wall -Wextra -Iinclude -c src/operations.cpp -o build/operations.o
clang++ -std=c++20 -Wall -Wextra -Iinclude -c src/processes.cpp -o build/processes.o
clang++ -std=c++20 -Wall -Wextra -Iinclude -c src/utils.cpp -o build/utils.o
ar rcs build/libargus.a build/*.o
```

To use `libargus.a` in an external C++20 project, pass the Argus `include/` path, library directory, and `-largus`:

```bash
clang++ -std=c++20 -I/path/to/Argus/include your_code.cpp -L/path/to/Argus/build -largus -o your_code
```

### Option 2: Compile Source Files Directly

If you prefer not to build a static archive first, compile the Argus `.cpp` files directly with your application source:

```bash
clang++ -std=c++20 -Wall -Wextra -Iinclude src/*.cpp /path/to/your_code.cpp -o your_code
```

*(With `g++`: replace `clang++` with `g++` in any of the commands above.)*

## Usage Example

Include the headers you need from `include/` and link against Argus when building:

```cpp
#include "operations.hpp"
#include "processes.hpp"
#include "utils.hpp"

int main() {
    // Scan processes, send control signals, or call utility helpers
    return 0;
}
```

## Editor Configuration

`compile_flags.txt` provides compiler flags (such as `-std=c++20` and `-Iinclude`) for language servers and editors (`clangd`, Neovim, VS Code) so header resolution and C++20 diagnostics work out of the box without a build file.

## Utility Tools

- Used AI to write the README.md File.
