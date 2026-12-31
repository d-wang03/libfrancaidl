# libfrancaidl

A C++14 library providing the Franca IDL (`.fidl`) and Franca deployment (`.fdepl`) model, parser, and reference-resolution API. It parses IDL files into an in-memory model tree that can be consumed by code generators or other tools.

## Origin

`libfrancaidl` is derived from the Franca IDL model, parser and reference-resolution components of [hanhai-modules/fidl-generator](https://gitee.com/hanhai-modules/fidl-generator) on Gitee, the Franca IDL (FIDL) generator published by Black Sesame Technologies (黑芝麻智能科技, `bstai` / Hanhai) under the Apache License, Version 2.0 (`Copyright (c) 2024 Black Sesame Technologies`).

It has been reorganized into a standalone C++ library. The companion CLI repository is `francaidl-generator`; all original copyright and attribution notices from the upstream source files are retained verbatim.

## Features

- `FidlParser` / `FDParser`: parse `.fidl` and `.fdepl` files (including imports and `platform:/plugin/` imports)
- `FModel`, `FDModel` and their managers: in-memory model tree
- `ReferenceManager`, `FDReferenceManager`, `ModelValidator`: reference resolution and validation

## Build dependencies

1. C++14 compiler (GCC >= 6.1)
2. CMake >= 3.15
3. GNU Bison >= 3.7 and Flex
4. GoogleTest (only when building tests; `BUILD_TESTING=ON` by default)
5. `fmt` 8.1.1 is included as a git submodule (`thirdparty/fmt`)

```sh
git clone --recurse-submodules <this-repo>
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
ctest --test-dir build --output-on-failure
cmake --install build --prefix /path/to/stage
```

## Usage

Link against `libfrancaidl::libfrancaidl` (or individual exported targets
`libfrancaidl::FModel`, `libfrancaidl::FDModel`, `libfrancaidl::FValidator`,
`libfrancaidl::IDLParser`, `libfrancaidl::FDIDLParser`):

```cmake
find_package(libfrancaidl CONFIG REQUIRED)
target_link_libraries(my_app PRIVATE libfrancaidl::libfrancaidl)
```

```cpp
#include "parser/FidlParser.h"
#include "FDParser/FDParser.h"
#include "model/FModelManager.h"
#include "FDModel/FDModelManager.h"
#include "utilities/path_utility.h"

int main()
{
    // Optional: base directory containing "plugin/" for "platform:/plugin/..." imports.
    // Can also be set via the FRANCAIDL_PLUGIN_ROOT environment variable.
    CurrentAppPath::getInstance().setPluginRoot("/path/to/install-root");

    BstIdl::FidlParser fidlParser;
    fidlParser.parse("Demo.fidl");

    BstIdl::FDParser fdParser;
    fdParser.parse("Demo1.fdepl");

    auto &fidlModels = BstIdl::FModelManager::getInstance().getModelList();
    auto &fdModels = BstIdl::FDModelManager::getInstance().getModelList();
}
```

Note: model managers and factories are process-wide singletons; avoid concurrent parsing into the same process unless synchronized.

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
The bundled `fmt` submodule is licensed under the MIT License.
