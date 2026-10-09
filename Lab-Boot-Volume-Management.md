# Introduction to Boot Volume

A Boot Volume is a block storage volume that contains the operating system and other files required to start an instance. When we create a Compute Instance, OCI automatically creates and attaches a boot volume to it. The boot volume is used to boot the operating system of the instance. Boot volumes can be managed independently from the Compute Instance, which provides flexibility for backup, restoration, cloning, resizing, and migration.

A Boot Volume is a persistent block storage device that contains:

 ###  1.System files, 2.Boot files,3.Installed software, 4. System configurations,5.Operating System


... Directory Name and his works,


**. /Root Directory** :A root directory is the top-most or highest-level folder in a computer's file system hierarchy from which all other folders, subdirectories, and files branch out. 


**. /sbin — System Binary Files** : The term sbin in Linux operating systems stands for system binaries. It refers to a fundamental directory (/sbin) that contains essential administrative programs and commands used for system maintenance, repair, and booting


**. /proc — Process Information** :active instance of a program that is currently being executed by the operating system kernel. While a program is a passive entity (like an executable file sitting on a disk), a process is a dynamic entity that is loaded into memory, running instructions, and utilizing system resources.


**. /boot — Boot-Related Files** : the essential system, configuration, and kernel files required by a computer's firmware to locate, load, and initialize an operating system during startup


**. /dev — Device Files** s an interface to a kernel device driver that appears in the filesystem as if it were an ordinary file


**. /mnt — Mount Directory** In Linux, mounting is the process of attaching a storage device or file system (like a hard drive, USB stick, network share, or CD-ROM) to a specific directory in the system's directory tree.


**. /media — Removable Media**he /media directory is generally used by Linux to provide temporary mount points for removable storage devices.
For example, when a removable storage device is connected, the operating system may automatically mount it under /media.When the device is removed, its mount point is normally released.


**. /etc — System Configuration**


**. /sys — System Information**


**. /lib — Library Files**


**. /tmp — Temporary Files**


**. /usr — System Resources**


**. etc/passwd**



