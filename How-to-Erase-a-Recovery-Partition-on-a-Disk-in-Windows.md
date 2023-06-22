How to Erase a Recovery Partition on a Disk in Windows
Unfortunately, Windows won’t let you delete the recovery partition in Disk Manager as it provides us with no options when we right click on it as with other partitions.

Without further explanation here is how to delete a recovery partition in Windows 10 (instructions should also work on Windows 11, Windows 8 and Windows 7).

Open the Command Prompt by clicking the Start button (Windows Logo) at the bottom left of your screen.
Then type “cmd” (there might not be an input field, just start typing and one will automagically appear) and right mouse click on the Command Prompt app.
 
From the drop down select “Run as administrator“

Type “diskpart” and press Enter## 

Type “list disk” and press Enter. A list of available physical drives will appear.

Type “select disk #” where # is the number of the disk you want. The first disk is number 0. Press Enter.

Type “list partition” and press Enter. A list of available partitions on that selected disk will appear.

Type “select partition #” where # is the number of the recovery partition you wish to delete. Press Enter.

Again, before proceeding you should ensure that you have a full working system backup on an external drive so you can do a restore if you need to.
Type “delete partition override” and press Enter. That will erase the partition.

Thanks .. @Pisebharat