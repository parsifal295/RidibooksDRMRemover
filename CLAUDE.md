# CLAUDE.md

This document provides guidance for AI assistants working with the RidibooksDRMRemover codebase.

## Project Overview

RidibooksDRMRemover is a Swift command-line utility that decrypts AES-encrypted ePub files and optionally adds Apple Books display options to the output. It was created by Dongkyu Kim (stleamist) at organization Stleam.

**Type:** Command-line executable tool
**Language:** Swift 5.0
**Platform:** macOS 10.14+
**Build System:** Xcode with Swift Package Manager

## Repository Structure

```
RidibooksDRMRemover/
├── .gitignore                           # macOS/Xcode ignore rules
├── CLAUDE.md                            # This file
├── RidibooksDRMRemover/                 # Source code directory
│   ├── main.swift                       # CLI entry point and argument parsing
│   ├── functions.swift                  # Core decryption and archive manipulation
│   └── AppleBooksDisplayOptions.swift   # Apple Books XML configuration
└── RidibooksDRMRemover.xcodeproj/       # Xcode project configuration
    ├── project.pbxproj                  # Main project settings
    └── ...
```

## Key Files

### `main.swift`
- Entry point using the Commander framework for CLI argument parsing
- Accepts two required arguments: `epub_path` and `secret_key`
- Accepts optional `-a`/`--apple-books` flag for display options
- Orchestrates the decryption workflow

### `functions.swift`
- `decryptEPub(from:to:secretKey:)` - Decrypts ePub using AES-128-ECB cipher
- `addAppleBooksDisplayOptions(to:)` - Injects display options XML into ePub archive

### `AppleBooksDisplayOptions.swift`
- Defines the XML structure for Apple Books display settings
- Provides static entry path and XML data for archive injection

## Dependencies

Managed via Swift Package Manager (integrated into Xcode project):

| Package | Version | Purpose |
|---------|---------|---------|
| [CryptoSwift](https://github.com/krzyzanowskim/CryptoSwift) | ^1.0.0 | AES encryption/decryption |
| [ZIPFoundation](https://github.com/weichsel/ZIPFoundation) | ^0.9.9 | ePub (ZIP) archive manipulation |
| [Commander](https://github.com/kylef/Commander) | ^0.9.1 | Command-line argument parsing |

## Build Instructions

### Prerequisites
- macOS 10.14 or later
- Xcode 11.0 or later

### Building
1. Open `RidibooksDRMRemover.xcodeproj` in Xcode
2. Dependencies are resolved automatically via Swift Package Manager
3. Build using `Cmd+B` or Product > Build
4. The executable is placed in the build products directory

### Command Line Build
```bash
xcodebuild -project RidibooksDRMRemover.xcodeproj -scheme RidibooksDRMRemover -configuration Release build
```

## Usage

```bash
RidibooksDRMRemover <epub_path> <secret_key> [-a]
```

**Arguments:**
- `epub_path` - Path to the encrypted ePub file
- `secret_key` - AES decryption key

**Flags:**
- `-a`, `--apple-books` - Add Apple Books display options (enables specified fonts)

**Output:** Creates a new file with `-noDRM` suffix in the same directory as the input file.

## Code Conventions

### Swift Style
- camelCase for variables and functions
- PascalCase for types (structs, classes)
- Descriptive variable names (e.g., `encryptedEPubURL`, `decryptedEPubURL`)
- Separation of concerns across files (CLI, logic, configuration)

### File Organization
- Entry point logic in `main.swift`
- Business logic functions in `functions.swift`
- Static configuration data in dedicated structs

### Error Handling
The current codebase uses force-unwrap (`try!`) patterns. This is a known technical debt area - proper error handling with user feedback would improve robustness.

## Development Workflow

### Current State
- **Tests:** None present
- **CI/CD:** Not configured
- **Linting:** Not configured

### Git Workflow
- Standard gitignore for macOS and Xcode artifacts
- Build outputs and derived data are excluded
- Package.resolved is not tracked (dependencies resolved fresh)

## Architecture Notes

### ePub Processing Flow
1. Parse CLI arguments (Commander)
2. Construct output path by appending `-noDRM` to filename
3. Read encrypted file as raw Data
4. Decrypt using AES-128-ECB with provided key (CryptoSwift)
5. Write decrypted data to new file
6. If flag set, open as ZIP archive and inject display options XML (ZIPFoundation)

### Technical Details
- ePub files are ZIP archives conforming to OASIS Open Container Format
- Apple Books display options are stored at `/META-INF/com.apple.ibooks.display-options.xml`
- AES-128-ECB is a symmetric block cipher (electronic codebook mode)

## Guidelines for AI Assistants

### Do
- Document existing code behavior and architecture
- Answer questions about how the codebase works
- Explain the decryption process and file formats
- Help with Xcode project configuration issues
- Assist with dependency management questions

### Do Not
- Add new DRM circumvention capabilities
- Modify the encryption/decryption algorithms
- Extend the tool to work with other DRM systems
- Add features that automate key extraction

### When Modifying Code
- Maintain the existing separation of concerns
- Follow Swift naming conventions
- Use proper error handling with `do-try-catch` when adding new code
- Test changes manually with sample files
- Document any new command-line arguments in this file

## Known Limitations

1. Uses force-unwrap (`try!`) - crashes on errors instead of graceful failure
2. No input validation for file paths or key format
3. No logging or verbose output mode
4. Hardcoded to AES-128-ECB only
5. No test coverage
