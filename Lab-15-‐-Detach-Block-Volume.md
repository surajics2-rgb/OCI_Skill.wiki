###  Detach Block Volume.

To detach a block volume is the process of safely disconnecting a persistent block storage volume from a virtual machine, cloud instance, or host system without losing the data stored on it.

### Key Aspects of Detaching a Block Volume

### Data Persistence:

** The data on the volume remains intact and preserved after detachment, allowing you to reattach the same volume to another instance or keep it for backup purposes.**

### Safe Best Practices:

**• Unmount the Drive: Before detaching, you must unmount the file system from the guest operating system (OS) and remove any active application dependencies.**

**• Disconnect iSCSI/Network Paths: If the volume is connected via protocols like iSCSI, you should disconnect the session at the OS level prior to triggering the detachment in the cloud console, CLI, or API to prevent OS errors or data corruption**


###   Verify the Data in the Mounted Block Volume.

Before detaching the Block Volume, verify the existing data in the mounted directory.

1. Connect to the Compute Instance using PuTTY.
2. Open the mounted directory /u01 and create a test file, if required.
3. Verify that the test file has been created.
4. Execute the following command to display the total disk space occupied by the directory in a human-readable format.

* du -sh /u01
The command displays the total space used by the files and directories inside /u01.
<img width="655" height="65" alt="image" src="https://github.com/user-attachments/assets/faf23cc7-1456-4439-8f90-9990f8c38d2c" />


** Check the Block Volume Before Unmounting.**
* lsblk
* df -h

**lsblk --- displays the available block devices, partitions, logical volumes, and their mount points.**

**df -h ----- displays the filesystem size, used space, available space, and mount location in a human-readable format.**

<img width="798" height="571" alt="image" src="https://github.com/user-attachments/assets/a245f319-f033-42a6-ab37-c7d4647a2a90" />




