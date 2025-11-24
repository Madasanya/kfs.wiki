Welcome to the kfs wiki!

# Project Overview

**Repository:** [github.com/Madasanya/kfs](https://github.com/Madasanya/kfs)

This project implements a kernel from scratch, following OS development best practices and educational resources.

# Key Resources

## Primary References
- [OSDev.org Bare Bones](https://wiki.osdev.org/Bare_Bones) - Minimal bootable kernel tutorial
  - Cross-compiler setup for i686-elf target
  - Multiboot header implementation
  - Bootstrap assembly with stack setup
  - Freestanding C environment (no stdlib)
  - VGA text mode buffer at `0xB8000`
  - Linker script for kernel memory layout
  - GRUB bootloader integration
  - QEMU testing and ISO creation
  
- [OSDev.org Bare Bones with NASM](https://wiki.osdev.org/Bare_Bones_with_NASM) - Boot assembly implementation

- [OSDev.org Text Mode Cursor](https://wiki.osdev.org/Text_Mode_Cursor) - VGA cursor control without BIOS
  
- [Operating Systems: From 0 to 1](https://github.com/tuhdo/os01/blob/master/Operating_Systems_From_0_to_1.pdf) - Comprehensive OS development book

- [How to Create an Operating System](https://samypesse.gitbook.io/how-to-create-an-operating-system/chapter-6) - GDT and system programming guide

## Documentation
- [Linux Kernel printk basics](https://docs.kernel.org/core-api/printk-basics.html)
- [Linux Kernel printk format specifiers](https://docs.kernel.org/core-api/printk-formats.html#printk-specifiers)
- [GCC Common Function Attributes](https://gcc.gnu.org/onlinedocs/gcc/Common-Function-Attributes.html)

## VGA Hardware References
- [FreeVGA Text Mode Operations](http://www.osdever.net/FreeVGA/vga/vgatext.htm) - VGA text mode technical details
- [FreeVGA Text Mode Cursor](http://www.osdever.net/FreeVGA/vga/textcur.htm) - Cursor manipulation guide
- [FreeVGA CRT Controller Registers](http://www.osdever.net/FreeVGA/vga/crtcreg.htm) - CRTC register reference
- [Wikipedia VGA Text Mode](https://en.wikipedia.org/wiki/VGA_text_mode) - Historical and technical overview

# Development Environment

## Cross Compiler Setup

### GCC Cross-Compiler
Building a cross-compiler prevents using host system libraries and ensures proper freestanding environment.

**Why Cross-Compilers Are Necessary:**
- Your system's GCC produces executables for your host OS (Linux, Windows, etc.)
- Your kernel is NOT your host OS - it needs different conventions
- Without a cross-compiler: linking against wrong libraries, wrong startup code, unpredictable failures
- Host compiler assumes hosted environment (with libc, OS services)
- Cross-compiler provides freestanding environment (no assumptions about OS)

**Target Platform:**
- **i686-elf** - Generic 32-bit x86 target (recommended for beginners)
- **x86_64-elf** - 64-bit x86 target (advanced, GRUB multiboot v1 only supports 32-bit)
- Target triplet format: `<architecture>-<vendor>-<os>` or `<architecture>-<os>`

**Build Process Overview:**
1. Build Binutils (assembler, linker, other tools)
2. Build GCC (compiler with libgcc support)
3. Optionally build GDB (debugger)

**Key Dependencies:**
- GMP (arbitrary precision arithmetic)
- MPFR (multiple-precision floating-point computations)
- MPC (complex number library)
- Texinfo (documentation system)
- Bison & Flex (parser generators)

**Resources:**
- [OSDev GCC Cross-Compiler](https://wiki.osdev.org/GCC_Cross-Compiler) - Complete build tutorial
- [Linux from scratch GCC Cross-Compiler](https://www.linuxfromscratch.org/lfs/view/stable/chapter05/gcc-pass1.html)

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

**NASM Features:**
- Intel syntax (more readable than AT&T syntax)
- Powerful macro system
- Multiple output formats (bin, elf, coff, etc.)
- Active development and extensive documentation

**Resources:**
- [NASM Documentation PDF](https://issc.uj.ac.za/assembler/NASM.pdf)
- [NASM Appendix](https://www.nasm.us/doc/nasmad.html) - Complete reference
- [NASM Official Website](https://www.nasm.us/)
- [NASM Releases](https://www.nasm.us/pub/nasm/releasebuilds/)
- [OSDev Bare Bones with NASM](https://wiki.osdev.org/Bare_Bones_with_NASM)

## Processor Architecture

### Target: i386
i386 is for extremely old CPU generation dating before Pentium.

i686 is post Pentium generation.

That being said, **i386 marks a 'compatibility' build and should work on ANY 32bit x86 CPU**. i686 may or may not use MMX, SSE and more extensions.

[More info on processor generations](https://superuser.com/questions/103204/whats-the-difference-between-i386-i686-etc-processors)

# Boot Process

## What is a Bootloader?

A bootloader is a program that loads a more complex kernel into memory. It bridges the gap between the BIOS/UEFI and your operating system.

**Bootloader Responsibilities:**
1. **Load the kernel** - Bring kernel and required files into memory
2. **Provide information** - Pass memory maps, boot device info, command line to kernel
3. **Set up environment** - Enable A20 line, load GDT, switch to protected mode
4. **Transfer control** - Jump to kernel entry point

**Common Bootloader Designs:**
- **Single Stage** - One file loaded entirely by BIOS (limited to 512 bytes)
- **Two Stage** - Small first stage loads larger second stage (GRUB approach)
- **Chainloading** - One bootloader loads another (for multi-OS setups)

**Resources:**
- [OSDev Bootloader](https://wiki.osdev.org/Bootloader) - Bootloader theory and design
- [OSDev Introduction](https://wiki.osdev.org/Introduction) - OS development fundamentals

## Bootloader: GRUB

GRUB (GRand Unified Bootloader) loads our kernel and passes control to it.

**GRUB Overview:**
- Reference implementation of Multiboot Specification
- Supports multiple operating systems (multi-booting)
- Can boot kernels from various filesystems (FAT, ext2/3/4, etc.)
- Provides scripting support and GUI menu
- Available as GRUB Legacy (0.97) and GRUB 2 (current version)

**Resources:** 
- [OSDev GRUB Guide](https://wiki.osdev.org/GRUB)
- [GNU GRUB Homepage](https://www.gnu.org/software/grub/)
- [Wikipedia GNU GRUB](https://en.wikipedia.org/wiki/GNU_GRUB)

**GRUB 2 Boot Process (BIOS):**
1. **boot.img** (Stage 1) - Written to MBR (first 440 bytes)
2. **core.img** (Stage 1.5) - Stored in empty sectors between MBR and first partition
   - Contains filesystem drivers
   - Can load modules from any known location
3. **normal.mod** (Stage 2) - Loads from /boot/grub/ and displays menu

**Version check:**
```bash
grub-mkrescue --version
```

**Creating bootable image:**
```bash
grub-mkrescue -o bootdisk.img iso/
```

**Important:** grub-mkrescue requires xorriso version 0.5.6 or higher to create ISO images.

## Multiboot Specification

The Multiboot header makes the kernel GRUB-compatible.

**Resources:** [OSDev Multiboot](https://wiki.osdev.org/Multiboot)

**Multiboot Header Requirements:**
- Must be within first 8 KiB of kernel file
- Must be aligned to 32-bit (4-byte) boundary
- Contains magic values: `0x1BADB002` (magic), flags, and checksum
- Checksum = -(magic + flags)

**What Multiboot Provides:**
- Boot information structure passed to kernel
- Memory map
- Boot device information
- Kernel command line
- Loaded modules information
- Sets up 32-bit protected mode
- Disables interrupts initially
- No paging enabled at boot

**Verify multiboot compliance:**
```bash
if grub-file --is-x86-multiboot myos.bin; then
  echo "multiboot confirmed"
else
  echo "the file is not multiboot"
fi
```

**Machine State at Kernel Entry:**
- EAX: Contains magic value `0x2BADB002`
- EBX: Contains physical address of Multiboot information structure
- CS: 32-bit read/execute code segment with offset 0 and limit 0xFFFFFFFF
- DS, ES, FS, GS, SS: 32-bit read/write data segment with offset 0 and limit 0xFFFFFFFF
- A20 gate: Enabled
- CR0: Bit 31 (PG) cleared, Bit 0 (PE) set
- EFLAGS: Bit 17 (VM) cleared, Bit 9 (IF) cleared (interrupts disabled)
- ESP: Kernel must create own stack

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

## Drivers

### Screen Driver
VGA text mode driver for display output.

**VGA Text Mode Overview:**
- VGA text mode introduced in 1987 with IBM PS/2 computers
- Standard 80×25 characters with 16-color palette
- Each character represented by 2 bytes (character + attribute byte)
- Text buffer located at physical memory address `0xB8000`
- Character size: 8×16 pixels (9×16 for 80-column modes)

**Text Buffer Structure:**
```
Offset 0: Character code (ASCII/extended ASCII)
Offset 1: Attribute byte (4-bit background, 4-bit foreground color)
```

**Attribute Byte Format:**
```
Bit 7:   Blink (or background intensity)
Bit 6-4: Background color (RGB)
Bit 3:   Foreground intensity
Bit 2-0: Foreground color (RGB)
```

**Cursor Control:**
The VGA hardware cursor is controlled via CRT Controller (CRTC) registers accessed through ports `0x3D4` (index) and `0x3D5` (data):

**Cursor Position Registers:**
- Index `0x0E`: Cursor Location High (bits 15-8)
- Index `0x0F`: Cursor Location Low (bits 7-0)
- Position = Y * VGA_WIDTH + X

**Cursor Shape Registers:**
- Index `0x0A`: Cursor Start (bits 4-0 = start scanline, bit 5 = disable cursor)
- Index `0x0B`: Cursor End (bits 4-0 = end scanline)
- Scanlines range from 0 (top) to Maximum Scan Line (usually 15)

**Cursor Features:**
- Blink rate: Fixed at ~1.875 blinks/sec (16 vertical frames at 60Hz)
- Color: Derived from foreground color of character at cursor position
- Shape: Rectangle spanning full character width, configurable height
- Can be disabled by setting bit 5 of Cursor Start register to 1

**Resources:**
- [OSDev Text Mode Cursor](https://wiki.osdev.org/Text_Mode_Cursor) - Hardware cursor positioning and configuration
- [FreeVGA Text Mode Cursor](http://www.osdever.net/FreeVGA/vga/textcur.htm) - Detailed cursor manipulation guide
- [VGA CRT Controller Registers](http://www.osdever.net/FreeVGA/vga/crtcreg.htm) - Complete register documentation
- [Wikipedia VGA Text Mode](https://en.wikipedia.org/wiki/VGA_text_mode) - Comprehensive VGA text mode reference

### Keyboard Driver
PS/2 keyboard controller implementation.

**Resources:** [OSDev PS/2 Controller](https://wiki.osdev.org/I8042_PS/2_Controller)

### I/O Operations
Port I/O operations in assembly for hardware communication.

**Key operations:** `inb`, `outb`, `io_wait`

**Resources:** [OSDev Inline Assembly Examples](https://wiki.osdev.org/Inline_Assembly/Examples) - Port I/O and assembly integration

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

**16-Color Palette:**
```
0 = Black           8 = Dark Grey
1 = Blue            9 = Light Blue
2 = Green          10 = Light Green
3 = Cyan           11 = Light Cyan
4 = Red            12 = Light Red
5 = Magenta        13 = Light Magenta
6 = Brown          14 = Yellow (Light Brown)
7 = Light Grey     15 = White
```

**Creating VGA Attribute Byte:**
```c
uint8_t vga_entry_color(uint8_t fg, uint8_t bg) {
    return fg | (bg << 4);
}

uint16_t vga_entry(unsigned char ch, uint8_t color) {
    return (uint16_t)ch | ((uint16_t)color << 8);
}
```

**Memory Layout Example:**
```
Address 0xB8000: 'H'  (character)
Address 0xB8001: 0x0F (white on black)
Address 0xB8002: 'i'  (character)
Address 0xB8003: 0x0F (white on black)
```

**VGA Color Reference:** [Color Tables](https://www.gaijin.at/en/infos/color-tables) - Complete VGA color codes and attributes

# GCC Attributes Used

**Key attributes for kernel development:**
- `__attribute__((packed))` - No padding in structures (important for hardware structures)
- `__attribute__((format(printf, n, m)))` - Format string checking for printf-like functions
- `__attribute__((section("name")))` - Place code/data in specific sections

[Full GCC Attributes Documentation](https://gcc.gnu.org/onlinedocs/gcc/Common-Function-Attributes.html)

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

# Common Issues & Troubleshooting

## Multiboot Errors

**"Error 13: Invalid or unsupported executable format"**
- Multiboot header may be missing or not in first 8 KiB
- Header not aligned to 4-byte boundary
- Using ELF object file instead of executable (unresolved symbols)
- Wrong executable format (e.g., PE without AOUT kludge)
- Use `grub-file --is-x86-multiboot myos.bin` to verify
- Check with `objdump -h myos.bin` to see section layout

**"Boot failed: Could not read from CD-ROM (code 0009)"**
- On EFI systems, may need PC-BIOS GRUB binaries
- Ubuntu/Debian: `apt-get install grub-pc-bin`
- Creates hybrid ISO that works in QEMU and real hardware

## Cross-Compiler Issues

**Why you NEED a cross-compiler:**
- Your system's GCC produces programs for your OS (Linux, Windows, etc.)
- Your kernel is NOT Linux - it has different conventions
- Without cross-compiler: Unpredictable failures and bugs
- Target should be `i686-elf` for 32-bit x86 kernel

**x86_64 vs i686:**
- GRUB can only load 32-bit multiboot kernels
- Don't use x86_64-elf cross-compiler for first OS project
- Start with 32-bit i686 kernel first

## Stack Alignment

**System V ABI requirement:**
- Stack must be 16-byte aligned
- Compiler assumes proper alignment
- Failure to align = undefined behavior
- Boot assembly must set up properly aligned stack

## Linking

**Always link with libgcc:**
- `-lgcc` flag required
- Provides runtime routines compiler depends on
- Omitting it will cause problems later
- Never link with system libraries (`-nostdlib` flag)

**Linker flags:**
```bash
-T linker.ld     # Custom linker script
-ffreestanding   # Freestanding environment
-nostdlib        # No standard libraries
-lgcc           # Link libgcc
```

## Memory Layout

**Kernel load address:**
- Historically: 1M (0x100000)
- Modern recommendation: 2M (0x200000) - safer for UEFI
- Multiboot2 supports relocatable kernels
- Virtual memory not enabled at boot

**Section alignment:**
- Align sections to 4K pages
- Important for future paging implementation
- Specified in linker script with `ALIGN(4K)`
