The Linux boot process
- BIOS
    - Basic input/output stystem (BIOS) small program stored on ROM chip, the first software executed even before OS.
    - Checks and initializations (POST - Power-on Self-Test) - hardware components. Once finished, the next step is managed by OS.

- Master Boot Record (MBR) or EFI Partition
    - Tradictional BIOS/MBR the loader resides in boot sector, nowadays UFI (UNified Extensible Firmware Interface) is widely used.

- Boot loader 
    - System retireves current date, time and hardware config from CMOS. 
        - GRUB (Grand Unified Boot LOader) most common boot loader for Linux distributions
        - ISOLINUX - used for removable media (USB drive)
        - DAS U-BOOT - used on embedded systems and appiances
    - Boot loader provides a menu or user interface (Choose systems or linux versions)
    - If Linux choosed, boot loader main job load the Kernel image and Initial RAM disk (initrd or unitramfs)
   
    - Boot loader have 2 stages
        - For MBR, sector with 512 bytes with minimal code
            - examine the partition table to locate bootable partition
            - loads the second stage (GRUB) into Random Memory Access
        - For UEFI, more complex, the firmware reads boot Manager data, and firmware app is launched...
            - Splash screen to choose OS
            - boot loader loads the kernel into RAM
- Kernel
    - Uncompress it self, check and analyse hardware, initializes any built-in device drivers.
    - The inicialization is driven by start_kernel() and initcalls sequence (Memory management, process setup, I/O and Storage)
    - The Kernel start the user space (where programs are executed) 

- Initial Ram disc - initramfs
    - a temporary bridge, a samall and compressed filesystem image that the boot loader pulls into memeory with Kernel.
        - driver loader via udev (hardware scan)
        - Filesystem Supoort used on root partition
        - Validation and Mounting, perform error check, prepare initial mounting process
        - hand-off to mode from temporary RAM env to actual OS
        - mount - program attaches the physical storage, notifying the OS that the filesystem is alive
        - swicht root - to real root fs (initramfs)
        - Control is handed to init program (sbin/init) (Parent off all processes)


- /sbin/init (parent process)
    - always prompt a username and password
    - link of lib/systemd/systemd
    - Manages everthing from usable state to poweroff (Process initiation, System Management, Ongoing Maintenance, System Shutdown)
    - Nowadays systemd is the standard for system inialization. Modern systems still provide old system v utilities.


- comand Shell using getty
- Graphical User Interface (X Window or Wayland)


# systemd

The need for avoid sequentail bottlkeneck om startup process, need for speed, and a standardized startup script in 2011 systemd become the
standard.
- the primary tool to interact with systemd is systemctl. may commands com omit .service extension.

## Core advantages
- Parallelization 
- Declarative configurantion 
- very first process to start (PID 1 and manage others)

## commans
- sudo systemctl start httpd
- sudo systemctl stop httpd
- sudo systemctl restart httpd
- sudo systemctl status httpd (monitor)
- sudo systemctl enable httpd (Boot-time config)
- sudo systemctl disable httpd (Boot-time config)