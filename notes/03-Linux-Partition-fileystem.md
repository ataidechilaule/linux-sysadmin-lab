- Partition a dedicated subsection of the physical media.
- Filesystem is the logical struture that stores and accessses files on the pyhical boundaries of the storage.
- By formating we specify the filesystem, ext4, XFS to organize the space.
- Filesystem can use simbolic links to span more than one partition. 
- On mounting for example the partition /dev/sdb1 can be mount to /home directory
- Linux integrates all partition into a single file, unified tree.
- The FGS (Filesystem Hierarchy Standart) defines names, locations and intended proporses across directories across Linux system. (FreeDesktop.org in 2025) "estabilish practices not mandating them in avance"

# Top-level directories
- / root of the filesystem tree.
- /home personal directories for each user
- /root the home directory for superuser
- /etc System-wide configuration files, settings that affect all users.
- /bin e /usr/bin user-facing programs and comands
- /sbin and /usr/sbin system administratio programas for root user.
- /lib and /usr/lib shared libraries required by programs in /bin and /sbin
- /var variable data changes during normal operation, example "/var/logs"
- /tmp temprary files by applications - no guarantee after reboot
- /dev devices files. Hardware (HD, terminal, USB).
- /proc virtual filesystem that exposes real-time information about running process and the kernel.
- /sys a virtual filesystem providing a strutured interface to kernel and hardware information.
- /boot files required at system start, includes kernel.
- /run runtime data for process started since last boot, process ID files and lock files.


# Removable Media
everthing is a directory, so /run/media/user/disklabel.

# Case Sensitivity
Linux is key-sensitive

# General pruporse software layer
The diretory under / contain files necessary to boot the system and perform basic recovery tasks.
Everthing else the broather collection of programs, libraries, resources lives under /usr.(Unix System Resource)
- /usr/share - archt. independent including documentation and icons.
- /usr/local - software installed manually by system administrator, outside distribution package manager.
- /usr/bin, /usr/sbin, /usr/lib - mentioned on Top-level

# Installing and Updating Software
- High level packages managers work by downloading metadata - using update command.
- apt High-level, dpkg as low-level package managers.
- dnf high-level, RPM as low-level package managers.
- YaST software manager module, includes network config, user management and system services.


