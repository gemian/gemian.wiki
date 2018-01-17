# Disable writes on access time

By default, linux tracks the last time a file has been read. This generates a disk write for every file read. We want to disable that for all drives:

Edit the config file with:
```
sudo nano /etc/fstab
```
Add the noatime (no access time), nodiratime (same for directories instead of files) and data=writeback options after the defaults parameters for each drive, except swap. Modified lines should read something like:
```
UUID=[Random Numbers/Letters] / ext4 defaults,noatime,nodiratime 0 0
```
or
```
UUID=[Random Numbers/Letters] / ext4 noatime,nodiratime,errors=remount-ro 0 0
```
Do that for each drive, save, and reboot.

NOTE: The data=writeback option is optional (I've removed it as its not something I've tested personally, just sounded like it could be useful), data ordering is not preserved, data may be written into the main file system after its metadata has been committed to the journal. This means than when you save/update a file, the OS will take a few seconds to update the directory to point to the new file. If your computer crashes/stops in the mean time, you'll lose your changes.

NOTE2: Had a report of this causing someone to have a readonly filesystem with ext3, hold fire on doing this unless your happy getting out of a pickle until someone has tested it on the Gemini and confirmed it works.
