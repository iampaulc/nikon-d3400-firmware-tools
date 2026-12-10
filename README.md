# Nikon D3400 — Firmware Reverse Engineering & Ghidra 12.2 Decompilation

Complete Gen 2 container decryption (`0x20` digest + `0x20` spaces + 3-table XOR), CRC-16 (`0x1021`) verification, and **Ghidra 12.2 C decompilation (15363 functions)** for the **Nikon D3400** (`D3400_0113.bin`) — powered by **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`open-camera-firmware.mjs`).

## Highlights

- **Support Status**: **PARTIAL (READ-ONLY)** — Gen 2 (`0x00..0x20` header digest unverified for re-signing)
- **Processor**: `ARM:LE:32:v7`
- **Firmware Tested**: `D3400_0113.bin` (23.02 MB)
- **SHA-256**: `4310b8739598f9ebd78021cb95158423eb1481e69eeab782dcf6c6435712f37a`
- **Package CRC-16**: `0x40ee` (OK)
- **Modules**: `a1480_011001.bin`, `b1480_113.bin`
- **Ghidra 12.2 Decompilation**: **15363 functions** exported (`decompiled/b1480_113.c.gz`).

## Repository Structure

| Path | Description |
| :--- | :--- |
| `decompiled/` | Ghidra 12.2 C decompilation (`b1480_113.c.gz` + `functions_index.txt`) |
| `README.md` | Firmware summary, module map, and quick usage |

## Quick Usage

```bash
node open-camera-firmware.mjs info D3400_0113.bin
node open-camera-firmware.mjs unpack D3400_0113.bin unpacked/
```
