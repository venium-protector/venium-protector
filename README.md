<div align="center">
  <img src="./assets/venium-mark.png" alt="Venium" width="128" />
  <h1>VENIUM</h1>
  <p><strong>Native Windows PE Protector · Morph Obfuscator · V-Core Virtualizer · Obsidian Shield</strong></p>
  <p>
    <a href="https://venium2026.github.io"><img src="https://img.shields.io/badge/Docs-venium2026.github.io-111111?style=flat-square" alt="Docs" /></a>
    <img src="https://img.shields.io/badge/Platform-Windows%20x86%20%7C%20x64-1f2937?style=flat-square" alt="Platform" />
    <img src="https://img.shields.io/badge/SDK-C%20%7C%20C%2B%2B%20%7C%20Rust-0f766e?style=flat-square" alt="SDK" />
    <img src="https://img.shields.io/badge/Output-Single--EXE%20%7C%200%20RWX-3730a3?style=flat-square" alt="Single-EXE" />
  </p>
</div>

---

### Overview

**Venium** is a native Windows PE (x86 / x64) binary protection suite engineered to protect commercial applications, security tooling, and sensitive native logic against static reverse engineering, runtime tampering, and automated unpacking.

### Protection Tiers

| Mode | Description | Ideal For |
| :--- | :--- | :--- |
| **Morph** | Instruction-level mutation, opaque predicates, and control-flow obfuscation with near-native speed. | Performance-critical routines & hot paths |
| **V-Core** | Custom virtualized instruction set architecture (ISA) with randomized handlers and encrypted bytecode. | License logic, protocol parsers, key validation |
| **Obsidian** | Full multi-layer shielding combining **Morph + V-Core + CodeVault** and runtime integrity verification. | Crown-jewel algorithms & security boundaries |

### Repositories

- **[venium2026.github.io](https://github.com/Venium2026/Venium2026.github.io)** — Official landing site, documentation, `.configvnm` specification, and release metadata
- **[venium-sdk](https://github.com/Venium2026/venium-sdk)** — Official zero-dependency C/C++ and Rust SDK headers & crate (`static-sdk` / `dynamic-sdk`)
