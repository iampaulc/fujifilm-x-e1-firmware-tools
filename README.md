# fujifilm-x-e1-firmware-tools

Reverse-engineering & Ghidra 12.2 decompilation artifacts for **Fujifilm X-E1** (`FWUP0001.DAT`, v2.113).

> Part of the **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** project.
> **No proprietary firmware binaries are hosted in this repository.**

## Firmware Summary

| Field | Value |
| :--- | :--- |
| **Camera Model** | Fujifilm **X-E1** |
| **Processor** | Unknown |
| **Firmware File** | `FWUP0001.DAT` (v2.113, 38.27 MB) |
| **Container Type** | Type 4 |
| **Support Status** | **CFW-FULL (`XOR 0xFF` + Method-4 LZSS)** |
| **SHA-256** | `2cd3be7c65a3c269a1be230180d6da9634c37755389963705c35ae1081090a63` |
| **Decompiled Functions** | **2** (Ghidra 12.2 Headless) |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0x10025c.bin` | `0x10025c` | 32-bit | `0x774000` | `0x8552f8` | 1 | `decompiled/stream_00_0x10025c.c.gz` |
| `stream_01_0x24025c.bin` | `0x24025c` | 32-bit | `0xe09400` | `0xf52984` | 1 | `decompiled/stream_01_0x24025c.c.gz` |

## Usage

Inspect or unpack your own official `FWUP0001.DAT` with [open-camera-firmware](https://github.com/iampaulc/open-camera-firmware):

```bash
node open-camera-firmware.mjs info FWUP0001.DAT
node open-camera-firmware.mjs unpack FWUP0001.DAT unpacked/
```
