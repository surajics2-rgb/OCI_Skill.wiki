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

**Login to instance in PuTTY and run lsblk command to check if volume size is updated but you will see only the physical volume's size is updated**







