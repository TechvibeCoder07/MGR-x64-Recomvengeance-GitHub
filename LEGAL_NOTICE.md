# Legal Notice, Ownership Requirement & Anti-DMCA Compliance

## 1. Zero Copyrighted Game Content Included
This package (**MGR x64 Static Recompiler Alpha**) contains **ZERO** copyrighted game files, game binaries, assets, shaders, audio, video, extracted assembly fixtures, or machine code derived from *Metal Gear Rising: Revengeance*.

All pre-compiled runtime files in `lib/` (`mgr_x64_runtime.dll`, `mgr_x64_runtime.lib`, `host_stub.obj`, `mgr_x64.res`) are compiled exclusively from our clean-room MIT-licensed C++/ASM project source code.

## 2. Legally Purchased Copy Required
You **must own and supply your own legally purchased PC copy** of *Metal Gear Rising: Revengeance*. Binary translation and linking happen locally on your own machine using your own lawfully obtained files.

**Do NOT distribute the `mgr_x64.exe` or `.obj` files generated from your copy of the game.**

## 3. Non-Affiliation
Independent, non-commercial technical preservation project. Not affiliated with or endorsed by Konami Digital Entertainment Co., Ltd., PlatinumGames Inc., Kojima Productions, Microsoft, NVIDIA, or Valve.

## 4. Bundled Open-Source Third-Party Tools (`bin/`)
- **M-HT/SR (`bin/srw/srw-x64.exe` + `bin/srw/x64-support/`)** — MIT (modified SRW build; see `licenses/MHT-SR-MIT.txt` and `licenses/udis86-BSD.txt`; upstream: https://github.com/M-HT/SR)
- **NASM 2.16.03 (`bin/nasm/nasm.exe`)** — 2-Clause BSD License (`licenses/BSD-2-Clause-NASM.txt`)
- **LLVM LLD 23.1.6 (`bin/lld/lld-link.exe`)** — Apache License v2.0 with LLVM Exceptions (`licenses/LLVM-APACHE-2.0-LICENSE.txt`, upstream: https://github.com/llvm/llvm-project)

## 5. Alpha Test Build & Bug Reports
Provided "AS IS" without warranty. Use the bundled Bug Report tool and attach the reviewed diagnostics to a GitHub issue.
