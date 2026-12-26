<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/hero-light.svg">
  <img alt="libpepp — Object-oriented PE parser & rebuilder in modern C++" src="docs/assets/hero-dark.svg" width="100%">
</picture>

<br>

[![MSBuild](https://img.shields.io/github/actions/workflow/status/MMitsuha/libpepp/msbuild.yml?branch=master&style=flat-square&label=MSBuild)](https://github.com/MMitsuha/libpepp/actions/workflows/msbuild.yml)
![C++](https://img.shields.io/badge/C%2B%2B-MSVC%20v143-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Windows%20x86%20%7C%20x64-0284C7?style=flat-square)
[![License](https://img.shields.io/badge/License-AGPL--3.0-blue?style=flat-square)](LICENSE.txt)

<p>
  <strong>An object-oriented Portable Executable (PE) parsing and rebuilding library in C++</strong><br>
  Wraps Win32 PE header structures with section-aware layout recalculation, data directory enumeration, and in-place serialization.
</p>

<p>
  <a href="#features">Features</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#quick-start">Quick Start</a> ·
  <a href="#api-overview">API Overview</a> ·
  <a href="#project-structure">Project Structure</a>
</p>

</div>

> [!NOTE]
> `libpepp` is an active/experimental Windows C++ static library. Core header parsing, section management, PE rebuilding, checksum calculation, and Export / Import / Base Relocation directory parsers are implemented; additional data directory enumerators (`enumResource`, `enumTls`, `enumDebug`, etc.) are currently stubs planned for future expansion.

---

## Features

| Capability | Details |
| --- | --- |
| **Object-Oriented PE Model** | Models `DosHeader`, `FileHeader`, `OptionalHeader`, `NtHeaders`, and `SectionHeader` (`std::list<SectionHeader>`) directly on top of Win32 `IMAGE_*` structs under `namespace libpepp`. |
| **File & Buffer I/O** | Loads PE images from `std::filesystem::path` or raw `libpepp::Buffer` (`std::vector<uint8_t>`) and writes modified binaries back to disk or memory. |
| **PE Layout Rebuilding** | `Pe::updateHeaders()` realigns `e_lfanew`, section `PointerToRawData`, `VirtualAddress`, `SizeOfRawData`, `SizeOfCode`, `SizeOfInitializedData`, `SizeOfUninitializedData`, `SizeOfHeaders`, `SizeOfImage`, and `NumberOfSections`. `Pe::rebuild()` serializes headers and section contents into a pre-sized buffer via `*NoAlloc` writers. |
| **Section Lookup & Address Translation** | Locate sections via `getSectionByVa`, `getSectionByRva`, `getSectionByFo`, and `getSectionByName`, and convert between VA / RVA / FO using `Details::Address`. |
| **Data Directory Parsers** | Templated access via `Pe::enumDataDictionaries<T>()` and `Pe::getDetailed<T>()` for `Details::ExportTable`, `Details::ImportTable` (ILT/IAT by name or ordinal), and `Details::BaseRelocTable`. |
| **Checksum & Logging** | Built-in `Pe::computeChecksum()` helper and structured trace/debug logging powered by `spdlog`. |

---

## Architecture

```mermaid
flowchart LR
    Input["PE File / Buffer"] --> Base["BaseObject (m_buffer)"]
    Base --> Pe["libpepp::Pe"]

    subgraph Headers["Header & Section Model"]
        Pe --> Dos["DosHeader + DosStub"]
        Pe --> Nt["NtHeaders (FileHeader + OptionalHeader)"]
        Pe --> Sec["SectionHeaders (SectionHeader + m_content)"]
    end

    subgraph Details["libpepp::Details"]
        Pe --> Addr["Details::Address (VA / RVA / FO)"]
        Pe --> Exp["Details::ExportTable"]
        Pe --> Imp["Details::ImportTable"]
        Pe --> Reloc["Details::BaseRelocTable"]
    end

    Headers --> Update["updateHeaders() -> rebuild()"]
    Update --> Output["write(path / buffer)"]
```

---

## Quick Start

### Prerequisites

- **Windows** with **Visual Studio 2022** (`v143` toolset, C++ latest / C17)
- **[vcpkg](https://github.com/microsoft/vcpkg)** integrated with MSBuild (`vcpkg integrate install`) — project uses manifest mode (`vcpkg.json`) to pull `spdlog`

### Build with MSBuild

```powershell
# Integrate vcpkg (one-time setup)
vcpkg integrate install

# Build Release (x64)
msbuild /m /p:Configuration=Release /p:Platform=x64 libpepp.sln

# Build Release (x86)
msbuild /m /p:Configuration=Release /p:Platform=x86 libpepp.sln
```

Build outputs (`libpepp.lib` and `Test.exe`) are written to `Build/<Configuration>/<Platform>/`.

### Usage Example

```cpp
#include <iostream>
#include <spdlog/spdlog.h>

#include "libpepp.h"
#include "Details/ExportTable.h"
#include "Details/ImportTable.h"
#include "Details/BaseRelocTable.h"

int main() {
    spdlog::set_level(spdlog::level::trace);

    libpepp::Pe pe(R"(C:\Windows\System32\kernel32.dll)");
    if (!pe.isValid()) {
        return 1;
    }

    auto exports    = pe.enumDataDictionaries<libpepp::Details::ExportTable>();
    auto imports    = pe.enumDataDictionaries<libpepp::Details::ImportTable>();
    auto baserelocs = pe.enumDataDictionaries<libpepp::Details::BaseRelocTable>();

    exports.enumAll([](libpepp::Details::ExportTable::Entry& entry) {
        std::cout << entry.Ordinal << ": " << entry.Name
                  << " (0x" << std::hex << entry.Rva << ")\n";
        return true;
    });

    // After editing headers or section contents:
    pe.rebuild();
    pe.write("output.dll");
    return 0;
}
```

---

## API Overview

| Component | Key Methods |
| --- | --- |
| `libpepp::Pe` | `open(path / buffer)`, `getDosHeader()`, `getNtHeaders()`, `getSectionHeaders()`, `getSectionByVa/Rva/Fo/Name()`, `getDetailed<T>()`, `enumDataDictionaries<T>()`, `updateHeaders()`, `rebuild()`, `write(path / buffer)`, `computeChecksum()`, `isValid()` |
| `libpepp::Details::Address` | `vaToRva()`, `rvaToVa()`, `foToRva()`, `rvaToFo()`, `foToVa()`, `vaToFo()` |
| `libpepp::Details::ExportTable` | `enumAll(std::function<bool(Entry&)>)` — yields `{ Ordinal, Name, Rva }` |
| `libpepp::Details::ImportTable` | `enumAll(std::function<bool(Entry&)>)` — yields `{ DllName, TimeDateStamp, ForwarderChain, Iat, Ilt }` |
| `libpepp::Details::BaseRelocTable` | `enumAll(std::function<bool(Entry&)>)` — yields `{ Type, Rva }` |
| `libpepp::SectionHeader` | Inherits `IMAGE_SECTION_HEADER`, owns `Buffer m_content`, provides `copyHeaderTo*` / `copyContentTo*` and `align_up` / `align_down` utilities |

---

## Project Structure

```text
libpepp/
├── .github/workflows/
│   └── msbuild.yml              # CI build matrix (Release x64 & x86)
├── libpepp/
│   ├── include/
│   │   ├── libpepp.h            # Main Pe facade class
│   │   ├── BaseObject.h         # Backing byte buffer and validity state
│   │   ├── DosHeader.h          # IMAGE_DOS_HEADER + DOS stub
│   │   ├── FileHeader.h         # IMAGE_FILE_HEADER wrapper
│   │   ├── OptionalHeader.h     # IMAGE_OPTIONAL_HEADER wrapper
│   │   ├── NtHeaders.h          # Signature + FileHeader + OptionalHeader
│   │   ├── SectionHeader.h      # IMAGE_SECTION_HEADER + section payload & alignment helpers
│   │   └── Details/
│   │       ├── Address.h        # VA / RVA / FO address converter
│   │       ├── ExportTable.h    # Export directory parser
│   │       ├── ImportTable.h    # Import directory (ILT / IAT) parser
│   │       └── BaseRelocTable.h # Base relocation directory parser
│   ├── source/                  # Matching C++ implementations
│   └── libpepp.vcxproj          # Static library project
├── Test/
│   ├── main.cpp                 # Sample inspector targeting kernel32.dll
│   └── Test.vcxproj
├── libpepp.sln                  # Visual Studio 2022 solution
├── vcpkg.json                   # vcpkg manifest
└── LICENSE.txt                  # AGPL-3.0 license
```

---

## License

Licensed under the [GNU Affero General Public License v3.0](LICENSE.txt).
