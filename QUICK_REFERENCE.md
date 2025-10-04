# CMake C++23 Import Std Quick Reference

**The configuration that actually works with GCC 15.1 and CMake 4.1**

## Essential Configuration

### Root CMakeLists.txt
```cmake
cmake_minimum_required(VERSION 4.1)
set(CMAKE_EXPERIMENTAL_CXX_IMPORT_STD "d0edc3af-4c50-42ea-a356-e2862fe7a444")
project(YourProject)
set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_SCAN_FOR_MODULES ON)
```

### Target Configuration (CRITICAL!)
```cmake
set_target_properties(target PROPERTIES
    CXX_STANDARD 23
    CXX_MODULE_STD 1  # ← This line saves hours of debugging!
)
target_compile_options(target PRIVATE -fmodules-ts)
```

## Working Code
```cpp
import std;  // Now works!

int main() {
    std::println("Success!");
    return 0;
}
```

## Common Error
```
fatal error: unknown compiled module interface: no such module
```
**Fix**: Add `CXX_MODULE_STD 1` to target properties.

## Requirements
- GCC 15.1+
- CMake 4.1+  
- C++23 standard

Share this to save other developers time!