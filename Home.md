Welcome to the kfs wiki!

# Project Overview

**Repository:** [github.com/Madasanya/kfs](https://github.com/Madasanya/kfs)

This project implements a kernel from scratch, following OS development best practices and educational resources.

# Key Resources

## Primary References
- [OSDev.org Bare Bones](https://wiki.osdev.org/Bare_Bones) - Minimal bootable kernel
- [OSDev.org Bare Bones with NASM](https://wiki.osdev.org/Bare_Bones_with_NASM) - Boot assembly implementation
- [Operating Systems: From 0 to 1](https://github.com/tuhdo/os01/blob/master/Operating_Systems_From_0_to_1.pdf) - Comprehensive OS development book
- [How to Create an Operating System](https://samypesse.gitbook.io/how-to-create-an-operating-system/chapter-6) - GDT and system programming guide

## Documentation
- [Linux Kernel printk basics](https://docs.kernel.org/core-api/printk-basics.html)
- [Linux Kernel printk format specifiers](https://docs.kernel.org/core-api/printk-formats.html#printk-specifiers)
- [GCC Common Function Attributes](https://gcc.gnu.org/onlinedocs/gcc/Common-Function-Attributes.html)

# Development Environment

## Cross Compiler Setup

### GCC Cross-Compiler
Building a cross-compiler prevents using host system libraries and ensures proper freestanding environment.

**Guide:** [OSDev GCC Cross-Compiler](https://wiki.osdev.org/GCC_Cross-Compiler)

**Key compiler flags for OS development:**
```bash
# Compilation flags
-std=gnu99          # C99 standard with GNU extensions
-ffreestanding      # Freestanding environment (no stdlib)
-O2                 # Optimization level 2
-Wall -Wextra       # All warnings
-fno-builtin        # Don't treat standard functions as built-ins
-fno-stack-protector # Disable stack protection (kernel manages its own)

# Linking flags
-T linker.ld        # Use custom linker script
-ffreestanding
-O2
-nostdlib           # Don't use standard system startup files or libraries
-nodefaultlibs      # Don't use standard system libraries
-lgcc               # Link against libgcc
```

### NASM Cross-Assembler
**Assembly syntax:** NASM (Netwide Assembler) for i386

**Resources:**
- [NASM Documentation PDF](https://issc.uj.ac.za/assembler/NASM.pdf)
- [NASM Appendix](https://www.nasm.us/doc/nasmad.html)

## Processor Architecture

### Target: i386
i386 is for extremely old CPU generation dating before Pentium.

i686 is post Pentium generation.

That being said, **i386 marks a 'compatibility' build and should work on ANY 32bit x86 CPU**. i686 may or may not use MMX, SSE and more extensions.

[More info on processor generations](https://superuser.com/questions/103204/whats-the-difference-between-i386-i686-etc-processors)

# Boot Process

## Bootloader: GRUB

GRUB (GRand Unified Bootloader) loads our kernel and passes control to it.

**Documentation:** [OSDev GRUB Guide](https://wiki.osdev.org/GRUB)

**Version check:**
```bash
grub-mkrescue --version
```

**Creating bootable image:**
```bash
grub-mkrescue -o bootdisk.img iso/
```

## Multiboot Specification

The Multiboot header makes the kernel GRUB-compatible.

**Specification:** [OSDev Multiboot](https://wiki.osdev.org/Multiboot)

**Verify multiboot compliance:**
```bash
if grub-file --is-x86-multiboot myos.bin; then
  echo "multiboot confirmed"
else
  echo "the file is not multiboot"
fi
```

## Linker Script

**GNU linker (ld)** with custom linker script (`kernel.ld`) controls memory layout:
- Defines kernel load address
- Organizes sections (.text, .data, .bss, .rodata)
- Ensures Multiboot header placement

# Running the Kernel

## QEMU Emulator

**With KVM acceleration:**
```bash
sudo qemu-system-i386 -drive file=bootdisk.img,format=raw -m 128M -enable-kvm
```

**Without KVM:**
```bash
qemu-system-i386 -drive file=bootdisk.img,format=raw -m 128M
```

## KVM (Kernel-based Virtual Machine)
KVM is a full virtualization solution for Linux on x86 hardware containing virtualization extensions. Using KVM, one can run multiple virtual machines running unmodified Linux or Windows images. After .iso creation of the kernel and boot code, this can be used to run it in a virtualized environment.

[KVM Documentation](https://linux-kvm.org/page/Main_Page)

# Kernel Components

## Boot Assembly (`boot.asm`)
Written in NASM assembly, sets up initial environment and calls kernel main function.

## Kernel Entry (`kernel.c`)
Main kernel initialization with includes:
```c
#include "screen.h"
#include "history.h"
#include "errlog.h"
#include "start.h"
#include "colors.h"
#include "io.h"
```

## Drivers

### Screen Driver
VGA text mode driver for display output.

**Cursor Control:** [OSDev Text Mode Cursor](https://wiki.osdev.org/Text_Mode_Cursor) - Hardware cursor positioning and configuration

### Keyboard Driver
PS/2 keyboard controller implementation.

**Reference:** [OSDev PS/2 Controller](https://wiki.osdev.org/I8042_PS/2_Controller)

### I/O Operations
Port I/O operations in assembly for hardware communication.

**Key operations:** `inb`, `outb`, `io_wait`

**Reference:** [OSDev Inline Assembly Examples](https://wiki.osdev.org/Inline_Assembly/Examples) - Port I/O and assembly integration

## Utility Functions

### printk
Kernel print function inspired by Linux kernel's printk.
- Format string support
- Multiple format specifiers
- Kernel logging levels

**Key differences from printf:**
- printk works in kernel space (no standard library)
- Includes log level support (KERN_INFO, KERN_ERR, etc.)
- Thread-safe and interrupt-safe
- Can work before console is initialized

**References:**
- [Linux Kernel printk basics](https://docs.kernel.org/core-api/printk-basics.html)
- [printk vs printf - GeeksforGeeks](https://www.geeksforgeeks.org/linux-unix/difference-between-printk-and-printf-in-linux/)
- [printk vs printf - Quora](https://www.quora.com/What-is-the-difference-between-Printk-and-Printf-in-Linux)

### Color Management
VGA color attribute handling for text display.

**VGA Color Reference:** [Color Tables](https://www.gaijin.at/en/infos/color-tables) - Complete VGA color codes and attributes

### Error Logging
Kernel error tracking and reporting.

### History
Command/input history management.

### String Utilities
String manipulation functions for freestanding environment.

# GCC Attributes Used

**Key attributes for kernel development:**
- `__attribute__((packed))` - No padding in structures (important for hardware structures)
- `__attribute__((format(printf, n, m)))` - Format string checking for printf-like functions
- `__attribute__((section("name")))` - Place code/data in specific sections

[Full GCC Attributes Documentation](https://gcc.gnu.org/onlinedocs/gcc/Common-Function-Attributes.html)

# Build System

Build orchestration handled via `Makefile` with scripts for:
- Cross-compiler building (`build_gcc_cross_compiler.sh`)
- Cross-assembler building (`build_nasm_cross_assembler.sh`)
- Image creation (`create_img.sh`)

# IDE Configuration

## VS Code C/C++ IntelliSense
```json
{
  "configurations": [
    {
      "name": "Linux",
      "includePath": [
        "${workspaceFolder}/src/main/inc",
        "${workspaceFolder}/src/drivers/inc",
        "${workspaceFolder}/src/tools/inc"
      ],
      "defines": [],
      "compilerPath": "/usr/bin/gcc",
      "cStandard": "gnu99",
      "intelliSenseMode": "linux-gcc-x86"
    }
  ]
}
```
