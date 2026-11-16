Current builds of the **UnixBench portable harness**: a single executable that runs UnixBench's CPU tests (Dhrystone 2, Whetstone, arith and hanoi) on systems that can't run the regular Perl/`make`/`fork` UnixBench. Every build below reports itself as `UnixBench 6.0.1-portable`.

The sources and build instructions are in [`UnixBench/portable`](https://github.com/danifunker/byte-unixbench/tree/portable-harness/UnixBench/portable) on the `portable-harness` branch. Its [README](https://github.com/danifunker/byte-unixbench/blob/portable-harness/UnixBench/portable/README.md) has the details for each platform.

*Last updated: 2026-11-16.*

## Releases

| Release | Platforms | Published |
|---|---|---|
| [portable-irix6-r3](https://github.com/danifunker/byte-unixbench/releases/tag/portable-irix6-r3) | SGI IRIX 6.2+ (n32, MIPS III/IV) | 2026-11-16 |
| [portable-irix53-r1](https://github.com/danifunker/byte-unixbench/releases/tag/portable-irix53-r1) | SGI IRIX 5.3 (o32, MIPS I/II) | 2026-11-15 |
| [Test (1.0)](https://github.com/danifunker/byte-unixbench/releases/tag/1.0) | Windows NT 4.0 PowerPC, PINT (NT 4.0 on ARM), MS-DOS, SPARC NetBSD/Solaris | 2026-10-30, assets added later |

Classic Mac OS builds aren't in a GitHub release yet. They're linked below from the [`release/`](https://github.com/danifunker/byte-unixbench/tree/portable-harness/UnixBench/portable/release) folder on the branch.

## Builds by platform

### SGI IRIX 6.2 and later (n32)

Built with MIPSpro 7.4 on IRIX 6.5.22 from commit `9df3f9e`. `libm` is linked in statically, so the only shared library they need is `libc.so.1`. They run on IRIX 6.2 and later, including 6.2 systems without `compiler_eoe.sw32.lib`. Release: [portable-irix6-r3](https://github.com/danifunker/byte-unixbench/releases/tag/portable-irix6-r3).

| Binary | Flags | Runs on |
|---|---|---|
| [`ubench-irix6-mips3`](https://github.com/danifunker/byte-unixbench/releases/download/portable-irix6-r3/ubench-irix6-mips3) | `-n32 -mips3` | R4000/R4400/R4600/R4700 and later |
| [`ubench-irix6-mips4`](https://github.com/danifunker/byte-unixbench/releases/download/portable-irix6-r3/ubench-irix6-mips4) | `-n32 -mips4 -r5000` | R5000, RM5200, RM7000, R8000, R10000 and later |
| [`ubench-irix6-mips3-r5k`](https://github.com/danifunker/byte-unixbench/releases/download/portable-irix6-r3/ubench-irix6-mips3-r5k) | `-n32 -mips3 -r5000` | R4000 and later (scheduling variant) |
| [`ubench-irix6-mips4-default`](https://github.com/danifunker/byte-unixbench/releases/download/portable-irix6-r3/ubench-irix6-mips4-default) | `-n32 -mips4` (MIPSpro's default scheduling) | R5000 and later (scheduling variant) |

**Tested on:** `mips3` and `mips3-r5k` on IRIX 6.2 (MiSTer Indy core, R4600) and IRIX 6.5 (IRIS). The MIPS IV builds have only run under IRIS (R5000). On an R4x00, IRIX refuses the MIPS IV builds with "Program not supported by architecture".

### SGI IRIX 5.3 (o32)

Built natively on IRIX 5.3 from commit `10587e0`. Static (`-non_shared`), so nothing needs to be installed. Release: [portable-irix53-r1](https://github.com/danifunker/byte-unixbench/releases/tag/portable-irix53-r1).

| Binary | Flags | Runs on |
|---|---|---|
| [`ubench-irix53`](https://github.com/danifunker/byte-unixbench/releases/download/portable-irix53-r1/ubench-irix53) | `-mips1` | every IRIX 5.3 machine, R3000 included |
| [`ubench-irix53-r4k`](https://github.com/danifunker/byte-unixbench/releases/download/portable-irix53-r1/ubench-irix53-r4k) | `-mips2` | R4000/R4400/R4600/R4700/R5000 and later |

### Windows NT 4.0 (PowerPC)

| Binary | Runs on | Release |
|---|---|---|
| [`ubench-ppc-winnt4.exe`](https://github.com/danifunker/byte-unixbench/releases/download/1.0/ubench-ppc-winnt4.exe) | Windows NT 4.0 on PowerPC (built on NT with Visual C++) | [Test (1.0)](https://github.com/danifunker/byte-unixbench/releases/tag/1.0) |

**Tested on:** an IBM RS/6000 7248 (PowerPC 604), NT 4.0 SP2.

### PINT (Windows NT 4.0 on ARM)

| Binary | Runs on | Release |
|---|---|---|
| [`ubench-arm-pint.exe`](https://github.com/danifunker/byte-unixbench/releases/download/1.0/ubench-arm-pint.exe) | [PINT](https://github.com/tenox7/PINT) | [Test (1.0)](https://github.com/danifunker/byte-unixbench/releases/tag/1.0) |
| [`unixbench-nt-arm.zip`](https://github.com/danifunker/byte-unixbench/releases/download/1.0/unixbench-nt-arm.zip) | the same binary, plus a README and results from QEMU `raspi2b` | [Test (1.0)](https://github.com/danifunker/byte-unixbench/releases/tag/1.0) |

### MS-DOS (x86)

| Binary | Runs on | Release |
|---|---|---|
| [`ubnchx86.exe`](https://github.com/danifunker/byte-unixbench/releases/download/1.0/ubnchx86.exe) | DOS on a 386 or later, built with DJGPP. CWSDPMI is bound in, so it runs from plain DOS. Whetstone needs an FPU. | [Test (1.0)](https://github.com/danifunker/byte-unixbench/releases/tag/1.0) |

The CPU-specific DOS builds (`ub486.exe`, `ub586.exe`, `ub686.exe`) can be built with `build-dos.sh variants`, but aren't published.

### SPARC: NetBSD and Solaris 8

Cross-compiled with GCC 12.2: NetBSD from commit `9b94782`, Solaris from `b583e05`. The same files are in [`release/`](https://github.com/danifunker/byte-unixbench/tree/portable-harness/UnixBench/portable/release).

| Binary | Runs on | Flags | Release |
|---|---|---|---|
| [`ubench-sparc-netbsd`](https://github.com/danifunker/byte-unixbench/releases/download/1.0/ubench-sparc-netbsd) | NetBSD/sparc, any 32-bit SPARC (static) | `-mcpu=v7` | [Test (1.0)](https://github.com/danifunker/byte-unixbench/releases/tag/1.0) |
| [`ubench-sparc-netbsd-v8`](https://github.com/danifunker/byte-unixbench/releases/download/1.0/ubench-sparc-netbsd-v8) | NetBSD/sparc on SPARC V8 (SuperSPARC, microSPARC, hyperSPARC and later) | `-mcpu=supersparc` | [Test (1.0)](https://github.com/danifunker/byte-unixbench/releases/tag/1.0) |
| [`ubench-sparc-solaris`](https://github.com/danifunker/byte-unixbench/releases/download/1.0/ubench-sparc-solaris) | Solaris 8, any 32-bit SPARC (dynamic) | `-mcpu=v7` | [Test (1.0)](https://github.com/danifunker/byte-unixbench/releases/tag/1.0) |
| [`ubench-sparc-solaris-v8`](https://github.com/danifunker/byte-unixbench/releases/download/1.0/ubench-sparc-solaris-v8) | Solaris 8 on SPARC V8 | `-mcpu=supersparc` | [Test (1.0)](https://github.com/danifunker/byte-unixbench/releases/tag/1.0) |

**Tested on:** the Solaris builds ran on Solaris 8 under `qemu-system-sparc -M SS-20`, not yet on real hardware.

### Classic Mac OS (68k and PowerPC)

Built with Retro68 from commit `7613528`. These aren't in a GitHub release yet; the links are to the files on the `portable-harness` branch.

| File | What it is | Runs on |
|---|---|---|
| [`UnixBench.bin`](https://github.com/danifunker/byte-unixbench/raw/portable-harness/UnixBench/portable/release/UnixBench.bin) | fat application: 68020+FPU and PowerPC | 68020/030/040 Macs with an FPU; every PowerPC Mac |
| [`UnixBench-68k.bin`](https://github.com/danifunker/byte-unixbench/raw/portable-harness/UnixBench/portable/release/UnixBench-68k.bin) | 68020 + 68881/68882 code | the same 68k Macs |
| [`UnixBench-68k-nofpu.bin`](https://github.com/danifunker/byte-unixbench/raw/portable-harness/UnixBench/portable/release/UnixBench-68k-nofpu.bin) | 68000 code, software floating point | every 68k Mac from the Plus up, including 68LC040 models |
| [`UnixBench-PPC.bin`](https://github.com/danifunker/byte-unixbench/raw/portable-harness/UnixBench/portable/release/UnixBench-PPC.bin) | PowerPC only | every PowerPC Mac |
| [`UnixBench.dsk`](https://github.com/danifunker/byte-unixbench/raw/portable-harness/UnixBench/portable/release/UnixBench.dsk) | 1440K HFS floppy image with all four applications | emulators (Basilisk II, SheepShaver, Mini vMac) or a real floppy |
| [`UnixBench.hda`](https://github.com/danifunker/byte-unixbench/raw/portable-harness/UnixBench/portable/release/UnixBench.hda) | 4 MB SCSI disk image with the same files | QEMU `q800`, the MiSTer Quadra 800 core, BlueSCSI |

## Not published yet

- **Windows NT on Alpha** (`ubench.exe` plus the `ev4`/`ev5`/`ev56`/`ev6` variants): built, but not uploaded.
- **Windows NT on x86, x64 and MIPS**: `Makefile.nt` builds them, but no binaries have been published.
- **`ubench-sparc-linux`**: `build-sparc.sh` builds it, but it isn't published.

## Notes

- Only 2 of the 12 UnixBench index tests are ported, so the summary line is a *partial* index. It can't be compared with a full UnixBench score.
- Record the `System:` and `Build:` lines with any results. They name the CPU and the build variant.
- Checksums are in each release's notes, or in `SHA256SUMS.txt` for the Test release.
