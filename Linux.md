### ***Linux***



It is a software program that acts as a mediator between the hardware and the user interface.



1964 - Bell Laboratory - New Jersey

&#x20;    -5 people

&#x20;    - multi tasking , multipurpose os

1969 - They withdraw



Dennis Ritchie( C lang. developer) and Ken Thompson



Unix - Uniplexed Information And Computing Services

&#x20;

1975 - Unix v6



UNIX        1 IBM 2 Solaris 3 Mac OS 4 HP-UX (Paid)

1983    Richard Stallman   ----- withdraw



1991 - LINUS TORVALDS

Freax - Linux   - ubuntu- kali- fedora - RHEL - Debian - Centos ( Free Source)



1.Open Source     https://github.com/torvalds/linux   https://kernel.org

2.Security

3.light weight

4.multi user

5.Portable

6.Community Support

7.Simplified updates for All



|Feature|Windows|Linux|
|-|-|-|
|RAM|4GB minimum|2GB minimum|
|Storage|64GB|20GB|
|Speed|Heavier|Lightweight|
|Hardware Need|High|Low|





Functions of an Operating System

An OS performs several important tasks:

&#x09;1. Process Management

&#x09;2. Memory Management

&#x09;3. File System Management

&#x09;4. Device Management

&#x09;5. Security and User Management

&#x20;



Operating System     1. CLI    2. GUI



Before learning Linux, we should know what operating system is. An Operating System or OS  is the program which provides an environment to run other applications. OS interacts with hardware which means it acts as mediator between hardware and user interface. on the basis of their utilization, OS can be classified as Desktop OS and Server OS. Following are some differences between them



&#x20;

|Key Differences|Desktop Operating System|Server Operating System|
|-|-|-|
|Primary Role|Runs Client apps like(browsers, office tools, media, games..etc) for one person|Server OS hosts shared resources-like websites, databases, file shares , email, and directory services -- for many clients at once|
|Interface|Relies on GUI (Graphical User Interface) for Human Interaction|Server OS relies on CLI (Command Line Interface) with minimal GUI to save resources and shrink the attack surface.|
|Uptime \& Updates|Desktop OS expects periodic reboots and frequent updates with minimal downtime|Server OS prioritizes non-stop uptime, multi-core throughput, and high memory limits with minimal downtime.|
|Management \& Security|Manages local settings and user accounts|Supports centralized administration, strict access controls|
|Licensing|Desktop OS is typically licensed per device or individual user.|Server OS is often licensed by CPU cores. client access licenses or is a open-source|



&#x20;

&#x20;

***History of Linux:***



**Evolution of Computer**



\-In earlier days, computers were as big as houses or parks. So, you can imagine how difficult it was to operate them.

\-Moreover, every computer has a different operating system which made it completely worse to operate on them.

\-Every software was designed for a specific purpose and was unable to operate on other computer.

\-It were extremely costly and normal people neither can afford it nor can understand it.



**Evolution of UNIX**



\-In 1969, a team of developers of Bell Labs started a project to make a common software for all the computers and named it as 'UNIX'.

\-It was simple and elegant, used 'C' language instead of assembly language and its code was recyclable.

\-As it was recyclable, a part of its code now commonly called 'kernel' was used to develop the operating system and other functions and could be used on different systems.

\-Also, its source code was open source. Initially, UNIX was only found in large organizations like government, university, or larger financial corporations with mainframes and minicomputers (PC is a microcomputer).



**UNIX Expansion**



\-In eighties, many organizations like IBM, HP and dozen other companies started creating their own UNIX.

\-It results in a mess of UNIX dialects. Then in 1983, Richard Stallman developed GNU project with the goal to make it freely available UNIX like operating system and to be used by everyone.

\-But his project failed in gaining popularity. Many other UNIX like operating system came into existence but none of them was able to gain popularity.



**Evolution of Linux**

&#x20;

\-In 1991, Linus Torvalds a student at the University Of Helsinki, Finland, thought to have a freely available academic version of UNIX started writing its own code.

\-Later this project became the Linux kernel. He wrote this program especially for his own PC as he wanted to use UNIX 386 Intel computer but couldn't afford it.

\-He did it on MINIX using GNU C compiler. GNU C compiler is still the main choice to compile Linux code but other compilers are also used like Intel C compiler.

\-He started it just for fun but ended up with such a large project.

\-Firstly, he wanted to name it as 'Freax' but later it became 'Linux'.

\-He published the Linux kernel under his own license and was restricted to use as commercially.

\-Linux uses most of its tools from GNU software and are under GNU copyright. In 1992, he released the kernel under GNU (General Public License).



**User Interface**



**GUI (Graphical User Interface):** Windows, macOS, Linux desktops



**CLI (Command Line Interface):** Linux, Unix (terminal-based)



Linux offers both GUI and CLI.





**Linux**

Today - supercomputers, smart phones, desktop, web servers, tablet, laptops and home

appliances like washing machines, DVD players, routers, modems, cars, refrigerators, etc. use Linux operating system.



|LINUX|UNIX|
|-|-|
|The Source Code of Linux is freely available to its Users.|The Source Code of UNIX is not available for the general public.|
|Linux uses GUI with an optional CLI.|UNIX primarily uses CLI.|
|Linux OS is portable and can executed in different hard drives.|UNIX is not portable.|
|Different Versions of Linux : RedHat, Debian, OpenSuse, Solaris, Ubuntu etc.|Different versions of UNIX : AIS, HP-UX, BSD, Iris etc.|
|Linux installation is economical and doesn't require much specific and high-end hardware.|UNIX installation has a rigid requirement of the hardware. Hence, cannot be installed on every other devices.|
|File System supported by Linux : xfs, nfs, vfat, ext4, ext3, ext2, ufs, devpts, ntfs|File System supported by UNIX : zfs, js, hfx, gps, xfs, vxfs|
|Linux is development by an active Linux Community Worldwide.|UNIX is developed by AT\&T Developers (Bell Lab)|





### ***ARCHITECTURE OF LINUX***



Linux Architecture consist of inner most Hardware layer, kernel, shell, and outer application layer. Each layer has different functionalities and different uses. 



Linux follows a layered architecture:



1\. Hardware – CPU, RAM, devices ,All the hardware components such as motherboard, CPU, hard disk, etc. are comes under this layer

&#x09;

2\. Kernel – Kernel is the program which actually communicates with the hardware. Combining shell and kernel forms Operating System. Core of Linux, manages hardware and resources

&#x09;

3\. Shell – \[Command interpreter (bash)]

Shell provides environment to run any application. It provides interface to the user to interact with hardware. We can say that it converts higher level language to lower level language. 

&#x09;

4\. System Libraries – Provide functions to applications

&#x09;

5\. Applications – User programs, Users interact with the system through varies applications such as office, games,etc.



These applications run in outer layer of architecture. 

&#x09;

The kernel is the heart of Linux and controls everything

Operating Systems are the backbone of all computing devices. Linux stands out for its security, flexibility, and open-source nature, making it widely used in servers and modern technology.



Q. What is Linux Boot Procedures?



The Linux boot procedure is the step-by-step sequence a computer follows to load the operating system into memory from the moment you press the power button until you reach the login screen.



Power on/off

&#x20;    |

BIOS/ UEFI   ( POST )

&#x20;    |

BOOTLOADER

&#x20;    |

&#x20;  GRUB

&#x20;    |

grub.cfg

&#x20;    |

Kernel (vmlinuz)

&#x20;    |                       initramfs

&#x20; Systemd

&#x20;    |

&#x20;Systemctl



**Linux Power On/Off**



* Power On: Pressing the power button sends an electrical signal to the power supply unit (PSU) to provide power to the motherboard and CPU.
* Power Off: When shutting down, the OS safely stops running applications, saves cached data to the disk (syncing), unmounts file systems to prevent data corruption, and sends an ACPI (Advanced Configuration and Power Interface) signal to cut power to the hardware.



**BIOS / UEFI (POST)**



* BIOS (Basic Input/Output System): This is the low-level firmware stored on a chip on the motherboard.
* UEFI (Unified Extensible Firmware Interface): UEFI is the modern replacement for legacy BIOS, offering faster boot times, support for larger drives (>2TB), and a graphical interface. 
* POST (Power-On Self-Test): As soon as the firmware wakes up, it runs POST to check that essential hardware components (RAM, CPU, storage drives, keyboard) are present and functioning properly. 



Bootloader



• A bootloader is a small program stored on the bootable drive's Master Boot Record (MBR) for BIOS, or the EFI System Partition (ESP) for UEFI.

• Because the motherboard firmware does not know how to read Linux file systems directly, its only job is to load the bootloader into memory and hand over control.



GRUB



• GRUB (GRand Unified Bootloader)—specifically GRUB2 in modern distributions—is the standard bootloader used by almost all Linux systems.

• It presents a boot menu allowing you to choose between different installed operating systems or different Linux kernel versions. It also lets you pass temporary boot parameters (like booting into single-user/recovery mode) before loading the kernel.



grub.cfg



• Located typically at /boot/grub/grub.cfg or /boot/grub2/grub.cfg, this is the main configuration file that GRUB reads to display the boot menu.

• It defines the menu timeout, the default OS to boot, the exact file path to the Linux kernel, and the path to the initramfs image. (Note: You should not edit this file directly; instead, you edit /etc/default/grub and run update-grub or grub2-mkconfig to regenerate it).



Kernel (vmlinuz)



• Once you select an OS in GRUB, it loads the compressed Linux kernel image—commonly named vmlinuz (Virtual Memory LINUx gZip)—into RAM and decompresses it.

• The kernel is the core of the operating system. Once active, it initializes hardware drivers, sets up memory management, and mounts the temporary root file system so the system can transition to user space.



initramfs



• initramfs (Initial RAM File System) is a temporary, compressed archive loaded into memory alongside the kernel.

• The kernel needs specific drivers (such as RAID, LVM, or disk encryption modules) to mount the actual hard drive, which are stored on the hard drive itself. initramfs solves this "chicken-and-egg" problem by providing a minimal root environment in RAM containing those essential drivers. Once the real root file system (/) is mounted, initramfs is discarded from memory.



Systemd



• After mounting the real root file system, the kernel starts the very first user-space process (with Process ID 1 or PID 1). In modern Linux distributions, this init system is Systemd.

• Systemd reads its configuration files (called "units") and brings the system up to a usable state by mounting remaining file systems, starting background services (networking, SSH, logging), and launching the display manager or login prompt.



systemctl



• systemctl is the primary command-line utility used by administrators to interact with and control Systemd.

• While not a separate boot stage itself, it manages the services and boot targets orchestrated by Systemd. For example, you use it to check why a service failed during boot (systemctl status <service>), start/stop daemons, or change the default boot target (e.g., switching between command-line multi-user.target and GUI graphical.target).


### ***Basic Commands***


1. Navigation & Directory Management

• pwd — Prints the full path of your current working directory.
• ls — Lists files and folders in the current directory. Use ls -la to view hidden files and detailed permissions.
• cd [directory] — Changes your current directory. Use cd .. to move up one level or cd ~ to return to your home folder.
• mkdir [folder] — Creates a new directory.
• rmdir [folder] — Deletes an empty directory.

2. File Operations

• touch [file] — Creates a new, empty file.
• cp [source] [destination] — Copies files. Add the -r flag (cp -r) to copy entire directories.
• mv [source] [destination] — Moves or renames files and directories.
• rm [file] — Permanently deletes a file. Use rm -r [folder] to delete a directory and all its contents.

3. Viewing & Searching Text

• cat [file] — Displays the entire contents of a file in the terminal.
• less [file] — Opens a file for page-by-page scrolling (press q to quit).
• head / tail — Displays the first 10 lines (head) or last 10 lines (tail) of a file.
• grep "[text]" [file] — Searches for a specific text pattern inside a file or command output.

4. System Info & Processes

• top — Displays a live, real-time view of running processes, CPU load, and memory usage.
• ps aux — Lists a snapshot of all currently running processes.
• kill [PID] — Terminates a running process using its Process ID (PID).
• df -h — Shows available disk space in human-readable format (GB/MB).
• free -h — Displays total and available RAM.

5. Permissions & Admin

• sudo [command] — Runs a command with superuser (administrator) privileges.
• chmod [permissions] [file] — Changes read, write, and execute permissions (e.g., chmod 755 script.sh).
• chown [user] [file] — Changes the owner of a file or directory.
• man [command] — Opens the built-in manual page explaining how a command works
























































