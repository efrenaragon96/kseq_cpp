# kseq_cpp

A modern C++17 header-only library for parsing FASTA/FASTQ files. Based on the original [kseq.h](https://github.com/attractivechaos/klib) by Heng Li.

## Features

- **Header-only** — just include `kseq.hpp`
- **C++17** — RAII, type safety, `std::string_view`
- **Fast** — cache-line aligned buffers, branchless validation
- **Flexible** — works with `FILE*`, POSIX fd, or custom readers (e.g., zlib)
- **Iterator support** — range-based for loops

## Installation

### Copy the header

```bash
cp kseq.hpp /your/project/include/
```

### CMake FetchContent

```cmake
include(FetchContent)
FetchContent_Declare(kseq_cpp
    GIT_REPOSITORY https://github.com/YOUR_USERNAME/kseq_cpp.git
    GIT_TAG main
)
FetchContent_MakeAvailable(kseq_cpp)

target_link_libraries(your_target PRIVATE kseq_cpp::kseq_cpp)
```

### CMake subdirectory

```cmake
add_subdirectory(kseq_cpp)
target_link_libraries(your_target PRIVATE kseq_cpp::kseq_cpp)
```

## Usage

```cpp
#include "kseq.hpp"

// Read from file path
auto reader = kseq::kseq_open("sequences.fasta", "r");
while (reader->read() >= 0) {
    std::string_view name = reader->name.view();
    std::string_view seq  = reader->seq.view();
    // process...
}

// Range-based for loop
auto reader2 = kseq::kseq_open("sequences.fastq", "r");
for (auto& rec : *reader2) {
    // rec.name, rec.seq, rec.qual
}

// With zlib (gzip support)
#include <zlib.h>
gzFile fp = gzopen("sequences.fasta.gz", "r");
auto reader3 = kseq::kseq_open(fp, [](gzFile f, char* buf, std::size_t len) {
    return gzread(f, buf, len);
});
```

## Requirements

- C++17 compiler

## License

MIT License. See [LICENSE](LICENSE).
