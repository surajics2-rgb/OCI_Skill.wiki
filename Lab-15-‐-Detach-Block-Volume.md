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

<img width="740" height="555" alt="image" src="https://github.com/user-attachments/assets/03fca59e-84d1-4528-a550-5d6e283077dc" />

<img width="660" height="414" alt="image" src="https://github.com/user-attachments/assets/b1e99e9a-3c02-4c37-8242-4d296e7f1e72" />

<img width="1048" height="718" alt="image" src="https://github.com/user-attachments/assets/78b8fb2a-606e-4c2c-b3aa-3f51a95fda91" />


**Open the fstab file using the vi editor.**
**vi fstab**

**Remove the Block Volume entry.**

Navigate to the last line containing the /u01 mount configuration and delete that line.

Make sure to remove only the entry associated with the detached Block Volume. Do not modify entries belonging to the boot volume or other filesystems.

**Save and exit the file.**

Press Esc, type:

:wq

**Verify the updated file.**

cat fstab

Confirm that the /u01 mount entry has been removed.

The Linux-side detachment procedure is now complete.

**Detach the Block Volume from the OCI Console**

Return to the OCI Console and open the Attached block volumes section of the Compute Instance.

* Locate the Block Volume server1_bv.

* Click the three-dot menu (⋯) beside the volume.

* Select Detach.

### Navigation Menu → Compute → Instances → Select your instance → Storage

**For example, select hub-server1 if that is the instance you are using.**

<img width="1337" height="641" alt="image" src="https://github.com/user-attachments/assets/856af84e-a991-4241-b876-6c7db448ef4f" />


<img width="1345" height="623" alt="image" src="https://github.com/user-attachments/assets/5361f937-ab8d-4501-a9fc-d28b5e6811fd" />

<img width="1350" height="606" alt="image" src="https://github.com/user-attachments/assets/7a036c90-ea84-412c-91cd-cf0874d489c2" />




### Confirm the Block Volume Detachment

**After selecting Detach, a confirmation window titled Detach block volume appears.**

<img width="611" height="351" alt="image" src="https://github.com/user-attachments/assets/fa1b9dc9-9cc6-4c1b-8edf-dcc026c6e193" />

<img width="1340" height="596" alt="image" src="https://github.com/user-attachments/assets/0afccd32-1de0-43ca-90e9-bea1b04f0e75" />


**Once the operation completes successfully, the Block Volume attachment is removed from the instance's attached volumes list.**

**The Block Volume itself remains available under Storage → Block Volumes, where it can be attached to another compatible Compute Instance when required.**

* Verified the existing data in the mounted directory.
* Checked the Block Volume and filesystem information using lsblk and df -h.
* Unmounted the logical volume from /u01.
* Retrieved the iSCSI disconnect commands from the OCI Console.
* Executed the iSCSI disconnect commands and verified removal of the device.
* Removed the Block Volume mount entry from /etc/fstab.
* Initiated and confirmed the Block Volume detachment in OCI.
* Verified the Detaching status in the OCI Console.









