# clangd-inactive-region-repro

clangd renders a header's entire body as an inactive region when the compile command it infers for that header force-includes a same-named header from a different directory that shares the same include-guard macro.

```bash
cmake -B build -G Ninja -DCMAKE_CXX_COMPILER=clang-cl
clangd --check=deps/target-lib/foo.h --compile-commands-dir=build --log=verbose
```
