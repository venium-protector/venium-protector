<div align="center">
  <img src="./assets/venium-mark.png" alt="Venium" width="128" />
  <h1>VENIUM</h1>
  <p><strong>Native Windows PE Protector · Morph Obfuscator · V-Core Virtualizer · Obsidian Shield</strong></p>
  <p>
    <a href="https://venium-protector.github.io"><img src="https://img.shields.io/badge/Docs-venium-protector.github.io-111111?style=flat-square" alt="Docs" /></a>
    <img src="https://img.shields.io/badge/Platform-Windows%20x86%20%7C%20x64-1f2937?style=flat-square" alt="Platform" />
    <img src="https://img.shields.io/badge/SDK-C%20%7C%20C%2B%2B%20%7C%20Rust-0f766e?style=flat-square" alt="SDK" />
    <img src="https://img.shields.io/badge/Output-Single--EXE%20%7C%200%20RWX-3730a3?style=flat-square" alt="Single-EXE" />
  </p>
</div>

---

### Protection Tiers

| Mode | Description | Ideal For |
| :--- | :--- | :--- |
| **Morph** | Instruction-level mutation, dead-register noise, and control-flow obfuscation at near-native speed. | Performance-critical routines & hot paths |
| **V-Core** | Custom virtualized instruction set architecture (ISA) with randomized handlers and encrypted bytecode. | License logic, protocol parsers, key validation |
| **Obsidian** | Full multi-layer shielding combining **Morph + V-Core + CodeVault** and runtime integrity verification. | Crown-jewel algorithms & security boundaries |

---

### IDA 9.3 Pro · Hex-Rays `F5` Preview (Before → After Obsidian)

<p align="center">
  <img src="https://raw.githubusercontent.com/venium-protector/venium-protector.github.io/main/assets/previews/ida-f5-before.png" alt="Hex-Rays Before" width="720" />
</p>
<p align="center">
  <img src="https://raw.githubusercontent.com/venium-protector/venium-protector.github.io/main/assets/previews/ida-f5-after.png" alt="Hex-Rays After" width="720" />
</p>

### Randomized PE Sections & Strict `0 RWX`

<p align="center">
  <img src="https://raw.githubusercontent.com/venium-protector/venium-protector.github.io/main/assets/previews/ida-segments-after.png" alt="Venium Segments" width="820" />
</p>

---

### Repositories

- **[venium-protector.github.io](https://github.com/venium-protector/venium-protector.github.io)** — Official website, full IDA 9.3 Pro Before/After previews, `.configvnm` docs, and `version.json`
- **[venium-sdk](https://github.com/venium-protector/venium-sdk)** — Official zero-dependency C/C++ and Rust SDK headers & crate
