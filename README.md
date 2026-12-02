# Fujifilm X-E1 — Full Firmware Reverse Engineering & Decompilation

Reverse engineering, unpacking, and **Ghidra 12.2 C decompilation (2 functions)** for the **Fujifilm X-E1** (Unknown, Type 4) — powered by **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`open-camera-firmware.mjs`).

> **No proprietary firmware binaries are hosted in this repository.** Bring your own official `.DAT` update file.

## Highlights

- **Support Status**: **CFW-FULL (`XOR 0xFF` + Method-4 LZSS)**
- **Firmware Tested**: `FWUP0001.DAT` (v2.113, 38.27 MB)
- **SHA-256**: `2cd3be7c65a3c269a1be230180d6da9634c37755389963705c35ae1081090a63`
- **Ghidra 12.2 Decompilation**: **2 functions** exported across 2 executable code stream(s).

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `decompiled/` | Ghidra 12.2 C decompilation (2 compressed `.c.gz` stream(s)) |
| `README.md` | Firmware summary, stream map, and quick usage |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0x10025c.bin` | `0x10025c` | 32-bit | `0x774000` | `0x8552f8` | 1 | `decompiled/stream_00_0x10025c.c.gz` |
| `stream_01_0x24025c.bin` | `0x24025c` | 32-bit | `0xe09400` | `0xf52984` | 1 | `decompiled/stream_01_0x24025c.c.gz` |
---

## Quick Usage

```bash
node open-camera-firmware.mjs info FWUP0001.DAT
node open-camera-firmware.mjs unpack FWUP0001.DAT unpacked/
```
