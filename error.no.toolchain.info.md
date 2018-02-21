##### *What happens*

* CMake fatal error with message: `[hunter ** FATAL ERROR **] No toolchain info generated`

##### *Explanation*

* Hunter use [try_compile](https://cmake.org/cmake/help/v3.0/command/try_compile.html) to calculate [toolchain-id](https://github.com/ruslo/hunter#toolchain-id). Internally `*.cpp` file with `#pragma message(...)` directives used to print different system macros. This error occurs when no information printed on compilation step.

##### *What to do*

* Error may occurs for old version of compilers without `#pragma message` support. E.g. minimal version of gcc is [4.4.7](https://gcc.gnu.org/onlinedocs/gcc-4.4.7/gcc/Diagnostic-Pragmas.html#Diagnostic-Pragmas). In this case you need to update your compiler.
* Update LLVM compiler in Homebrew infrastructure, see: [comment #1](https://github.com/ethereum/homebrew-ethereum/issues/121#issuecomment-322513918) or [comment #2](https://github.com/ethereum/homebrew-ethereum/issues/116#issuecomment-308650103)
* This may happens because of wrongly created/unsupported toolchain. Please open [new issue](https://github.com/ruslo/hunter/issues/new) with information about toolchain you're using.
