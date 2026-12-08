
Get a list of USB devices:
> lsusb

See the list of names in the file system:
> ls /dev

Linux as a VM
>sudo apt install open-vm-tools
>sudo systemctl enable --now open-vm-tools

Linux boot process
1. BIOS / UEFI - The start of the hardware. UEFI expects a FAT32
2. MBR / GPT - Finding the bootloader. Should be the first thing on the disk.
3. GRUB 2 - The bootloader
4. initrd / kernel - Kernel
5. systemd - Controls the services, first service to run on system.

Configuring GRUB
> sudoedit /etc/default/grub
>sudo grub2-mlconfig -o /boot/grub2/grub.cfg
>cd /etc/grub.d>


The LINUX Shell

In/Decrease size in terminal: Ctrl + shirt + plus / min

>which cmd






