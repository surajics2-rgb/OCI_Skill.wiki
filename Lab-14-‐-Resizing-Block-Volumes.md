Resizing Block Volumes

**In OCI, we cannot directly reduce or shrink the size of a block volume. We can only increase its size.**

**In OCI, compute shapes and block storage are managed separately. So, we do not need to select a Flex shape to resize a block volume.**

**To resize a block volume, we first increase its size in the OCI Console and then update it using the PuTTY terminal.**

Steps:1

<img width="1361" height="638" alt="image" src="https://github.com/user-attachments/assets/90899b78-e97c-4718-ba7b-829b4aa48e2e" />

Click on the Block Volume created (server_bv).

and go to edit button.
<img width="1357" height="617" alt="image" src="https://github.com/user-attachments/assets/0e73934f-b69f-41cc-a518-71b955279d44" />



increase the size then click on update button.

<img width="1350" height="607" alt="image" src="https://github.com/user-attachments/assets/c1948d15-16ae-462a-9284-f10cbccf3023" />

* when you click update button then you get one pop-up dialogue message box.
* you copy rescan commands.

<img width="1364" height="605" alt="image" src="https://github.com/user-attachments/assets/9b281f79-ee07-44ed-a048-6c5fe3b7aec9" />

****Login to instance in PuTTY and run lsblk command to check if volume size is updated but you will see only the physical volume's size is updated****

 **Switch to the root account**

**Connect to hub_server1 through PuTTY and sign in with the opc user. Switch to the administrator (root) account so storage-management commands can be executed.**

**sudo su - root**

**A prompt similar to [root@hub-server1 ~]# confirms root access. This changes the user privileges in the Linux terminal; the operating system itself is not being changed.**

** command line by line for resizing step.**
 
**sudo su - root**

<img width="654" height="396" alt="image" src="https://github.com/user-attachments/assets/a89f2d07-7c62-422a-b27f-6c6b60e3beff" />

**lsblk**

**This command lists disks, partitions, logical volumes, and their mount points. In the screenshot, sdb is 60G, but sdb1 is 50G and vg_u01-lv_u01 remains 50G, mounted at /u01.**

**This difference is expected at this stage: OCI has increased the disk capacity, but the partition and logical volume have not yet been extended.**

<img width="895" height="275" alt="image" src="https://github.com/user-attachments/assets/996d6f03-0231-4182-819d-ab34e28ff71b" />


**lsblk -ap /dev/sdb | head -2**


<img width="559" height="68" alt="image" src="https://github.com/user-attachments/assets/9d93361e-9632-49f9-9288-47517612567c" />

The original OCI commands contain /dev/oracleoci/oraclevd<paste device suffix here>. Since the Linux device identified in this lab is /dev/sdb, 

substitute that device path before running the commands.

**sudo dd iflag=direct if=/dev/sdb of=/dev/null count=1**

<img width="640" height="176" alt="image" src="https://github.com/user-attachments/assets/b2df1960-7d18-4375-8a0e-95ac8aba73d4" />


**lsblk**

Verify the disk size after the rescan

<img width="660" height="419" alt="image" src="https://github.com/user-attachments/assets/1cdfaa97-d9ca-4f76-ae46-4032b408f5d7" />


**sudo parted /dev/sdb print **
Check whether the disk partition exists

<img width="504" height="179" alt="image" src="https://github.com/user-attachments/assets/763a2ea5-9fc0-4e7b-9b65-e3d330af0548" />


**sudo growpart /dev/sdb 1**
Increase partition 1 to the new disk size

<img width="647" height="83" alt="image" src="https://github.com/user-attachments/assets/5427e595-1f0e-499d-8d20-28f2c092d5cb" />


**sudo growpart /dev/sdb 1**
Check the partition growth again

<img width="639" height="403" alt="image" src="https://github.com/user-attachments/assets/2871e8ba-f62b-4787-a009-d9f819443956" />


**lsblk**
Compare these three values in the attached screenshot:

* Disk /dev/sdb: 70G — enlarged.
* Partition /dev/sdb1: 70G — enlarged.
* Logical volume vg_u01-lv_u01: 50G — still the old size, mounted at /u01.

<img width="644" height="410" alt="image" src="https://github.com/user-attachments/assets/3c10f3af-2225-4ee1-825d-ec8d456652be" />



**lvdisplay -am /dev/mapper/vg_u01-lv_u01**
 Inspect the logical volume before resizing.

<img width="613" height="398" alt="image" src="https://github.com/user-attachments/assets/2b45d902-d59b-4b5a-a25d-67ee1c3f5c5d" />


**pvresize /dev/sdb1**
Resize the Physical Volume


A Physical Volume (PV) is the disk or partition used by Linux Logical Volume Manager (LVM). Here, /dev/sdb1 is the PV associated with vg_u01. pvresize makes LVM recognize the additional capacity of the expanded partition. The screenshot reports 1 physical volume(s) resized or updated. This creates free space within the volume group; it does not automatically increase lv_u01.

<img width="659" height="82" alt="image" src="https://github.com/user-attachments/assets/dd8f95c3-1d83-40fb-bbef-98dbdb29bd7f" />



**pvdisplay /dev/sdb1**
Verify the Physical Volume after resizing


The screenshot shows PV Size <70.00 GiB, Allocated PE 12799, and Free PE 2560. An extent (PE) is a unit of storage allocation in LVM; here each PE is 4 MiB. The allocated extents still correspond to roughly 50 GiB, while the new free extents correspond to 10 GiB. This is why the PV is larger but the logical volume has not yet increased.

<img width="659" height="404" alt="image" src="https://github.com/user-attachments/assets/ee99e6fb-2c2c-4dad-a3d7-08b339d1ac0d" />


**vgdisplay vg_u01**
A Volume Group (VG) is the storage pool from which LVM logical volumes receive their space. The screenshot displays VG Size <70.00 GiB, Alloc PE / Size 12799 / <50.00 GiB, and Free PE / Size 2560 / 10.00 GiB. Therefore, the volume group recognizes the new 70G capacity, but 10G remains free and has not yet been assigned to the logical volume. The next step allocates this available space.

<img width="648" height="410" alt="image" src="https://github.com/user-attachments/assets/d6ba0886-3db6-4826-8c84-34e5865bcfb6" />


**lvextend -l +100%FREE /dev/mapper/vg_u01-lv_u01.**
Extend the Logical Volume

A Logical Volume (LV) is the usable logical block device created from a volume group. In the command, -l +100%FREE means use all currently unallocated extents in vg_u01 for lv_u01. The screenshot confirms that the LV changes from less than 50 GiB to less than 70 GiB, followed by successfully resized. This resizes the logical volume, but the filesystem may still report its old usable size. Do not use +100%FREE when free space needs to be reserved for other LVs.

<img width="646" height="96" alt="image" src="https://github.com/user-attachments/assets/f3f0d90f-2c8c-43b2-b863-b73554eb516d" />


** Confirm the logical volume is now 70G**
**lsblk**

<img width="656" height="262" alt="image" src="https://github.com/user-attachments/assets/796062d1-56ce-42d6-b8c1-ea5cd80c69f3" />


**Check the filesystem size before extending it.**
**df -h**

<img width="637" height="224" alt="image" src="https://github.com/user-attachments/assets/a8bc5d17-0f69-4e4c-8d3f-ab906b49b703" />


** Resize the filesystem**
**resize2fs /dev/mapper/vg_u01-lv_u01**

<img width="649" height="131" alt="image" src="https://github.com/user-attachments/assets/5fe0739e-30ba-41f5-9214-83ecdbe1b2ed" />


** Verify the final filesystem capacity**
**df -h**
The screenshot now shows 69G for /u01, instead of the previous 49G. This confirms the additional capacity is now reflected in the filesystem. It can display slightly less than the 70G block device due to filesystem overhead and reserved space. The lab is complete: the disk, partition, PV, VG, LV, and filesystem have been expanded to use the increased block volume capacity.


<img width="665" height="233" alt="image" src="https://github.com/user-attachments/assets/a66a9552-999b-4ee9-9365-34cdc850407a" />






























