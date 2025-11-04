Welcome to the kfs wiki!

# Basics

https://wiki.osdev.org/Bare_Bones#Booting_the_Operating_System
## KVM
KVM (for Kernel-based Virtual Machine) is a full virtualization solution for Linux on x86 hardware containing virtualization extensions. Using KVM, one can run multiple virtual machines running unmodified Linux or Windows images. -> after.iso creation of the kernel, boot code, etc this can be used to run it on an virtualized environment
https://linux-kvm.org/page/Main_Page  
## Bootloader
## GRUB
``grub-mkrescue --version``
## Multiboot Header
## Linker
## GNU linker ld
## Compiler (gcc/nasm)

## Processor


i386 is for extremely old CPU generation dating before Pentium.

i686 is post Pentium generation.

That being said, i386 marks a 'compatibility' build and should work on ANY 32bit x86 CPU. i686 may or may not use MMX, SSE and more extensions.

https://superuser.com/questions/103204/whats-the-difference-between-i386-i686-etc-processors