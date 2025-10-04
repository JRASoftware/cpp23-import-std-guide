# Stack Overflow Answer Template

## Problem: "import std;" fails with GCC 15.1 and CMake

**Error Message:**
```
fatal error: unknown compiled module interface: no such module
    4 | import std;
      | ^~~~~~
```

## Solution

The issue is missing `CXX_MODULE_STD 1` property on targets. Here's the complete working configuration:

### Root CMakeLists.txt:
```cmake
cmake_minimum_required(VERSION 4.1)  # CMake 4.1+ required!

# Enable experimental import std support
set(CMAKE_EXPERIMENTAL_CXX_IMPORT_STD "d0edc3af-4c50-42ea-a356-e2862fe7a444")

project(YourProject)
set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_SCAN_FOR_MODULES ON)
```

### Target CMakeLists.txt:
```cmake
add_executable(your_app main.cpp)

# This property is CRITICAL and often missed:
set_target_properties(your_app PROPERTIES
    CXX_STANDARD 23
    CXX_STANDARD_REQUIRED ON
    CXX_MODULE_STD 1  # ← Without this, import std; fails!
)

target_compile_options(your_app PRIVATE -fmodules-ts)
```

### Working C++ code:
```cpp
import std;

int main() {
    std::println("import std; working!");
    std::vector<int> v = {1, 2, 3};
    std::println("Vector size: {}", v.size());
    return 0;
}
```

## Key Points:
1. **CMake 4.1+** is required (not 3.28)
2. **`CXX_MODULE_STD 1`** must be set on every target using `import std;`
3. **Exact UUID** for experimental feature is required
4. **GCC 15.1+** with proper libstdc++ module support

## Requirements:
- GCC 15.1 or later
- CMake 4.1 or later  
- C++23 standard

This configuration has been tested and works. The `CXX_MODULE_STD 1` property is the most commonly missed requirement.