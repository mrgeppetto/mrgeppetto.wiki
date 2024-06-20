# > Active Directory - Setup gMSA

&nbsp;&nbsp;&nbsp;&nbsp;_This probably does not happen to people too often, but I like to test stuff out. I have a forward facing Hyper-V server that I had locked down. The hyper-v server ran a test environment behind an OpnSense firewall. As I was testing stuff out, I found myself applying firewall rules that kicked me out. I had was now blocked by the OpnSense firewall and the Hyper-V firewall._

&nbsp;&nbsp;&nbsp;&nbsp;_This is an unmanaged server, rented from a hosting company that is not obligated to go further than proving the OS installation, their website panel has information about the server and it's access along with two controls, one to restart the server and one to install the OS. I had messaged support asking for IPMI access and was told that the server I was using was not allowed IPMI and I had to just use the systemrescue OS to recover data or try to fix the server._

&nbsp;&nbsp;&nbsp;&nbsp;_After some agressive sweaty googling, I finally figured out how to fix this, it was actually easier than expected and I ran into an old friend, Arch Linux._

&nbsp;&nbsp;&nbsp;&nbsp;_For the record, I love Arch Linux, it has a special place in my heart. I dabbled with it a couple years back and after climbing a mountain putting my whole system together (smooth brain me took 2 weeks), I couldn't help but realize how stable it was. Along with that, with the knowledge you pick up installing everything you wanted, any small hiccups you might encounter, you already have an idea on how to fix it, but believe me, that Arch package I had put together was crazy stable._


**Information**

Distribution: Arch

Method: Registry Key

Access: I used SSH through powershell in Windows terminal

**SSH Into your server**

After letting the SystemRescue CD boot, you should now have SSH access to your server
```
PS: ssh root@xxx.xxx.xxx.xxx 
```

**Install chntpw**
```
sudo pacman -Sy chntpw
```

**Check available drives**
```
[root@sysrescue ~]#: lsblk
```

**Mount data partition (dont mount boot partition)**
_You might need to repair partitions or remove hibernation files from going into read-only due to unsafe state (look further below for instructions)_

**CD into Window System32**
```
[root@sysrescue ~]#: cd /mnt/Windows/System32/config
```

**Mount extra filesystems**
```
[root@sysrescue ~]#: mount --bind /proc /mnt/proc

[root@sysrescue ~]#: mount --bind /sys /mnt/sys

[root@sysrescue ~]#: mount --bind /dev /mnt/dev
```

**Edit system hive repeat for StandardProfile, DomainProfile, PublicProfile**
```
[root@sysrescue ~]#: chntpw -e /mnt/Windows/System32/config/SYSTEM
```

**Access firewall policy and change firewall policy**
```
Simple registry editor. ? for help.

> cd ControlSet001\Services\SharedAccess\Parameters\FirewallPolicy\StandardProfile
ed EnableFirewall
```

**Enter: 0**
```
(...)\Parameters\FirewallPolicy\StandardProfile> EDIT: <EnableFirewall> of type REG_DWORD (4) with length 4 [0x4]
DWORD: Old value 1 [0x1], enter new value (prepend 0x if hex, empty to keep old value)
-> 0
DWORD: New value 0 [0x0],
```
**Enter "q" to quit and "y" to save**
```
# press q to quit
(...)\Parameters\FirewallPolicy\StandardProfile> q

Hives that have changed:
 #  Name
 0  </mnt/Windows/System32/config/SYSTEM>
 
 # Press y for write/save a
Write hive files? (y/n) [n] : y
 0  </mnt/Windows/System32/config/SYSTEM> - OK
```

**_Remember to repeat the registry steps for DomainProfile and PublicProfile, dont proceed until completed or at least open public profile_**




**Unmount everything (/mnt might still be busy you will have to force it)**
```
[root@sysrescue ~]#: umount /mnt/proc

[root@sysrescue ~]#: umount /mnt/sys

[root@sysrescue ~]#: umount /mnt/dev

[root@sysrescue ~]#: umount /mnt  
```

**Reboot**
```
[root@sysrescue ~]#: reboot 
```


**Troubleshoot**
Error 1: Improper shutdown causes unclean filesystem forcing read-only access
```
# The disk contains an unclean file system (0, 0).
# Metadata kept in Windows cache, refused to mount.
# Falling back to read-only mount because the NTFS partition is in an
# unsafe state. Please resume and shutdown Windows fully (no hibernation
# or fast restarting.)
# Could not mount read-write, trying read-only
```
**Solution 1: Mount boot and data drive, fix unsafe state, and unmount the partition to get back to a good starting point**
```
[root@sysrescue ~]#: mount /dev/sda1 /mnt

[root@sysrescue ~]#: ntfsfix /dev/sda1

[root@sysrescue ~]# umount /mnt

[root@sysrescue ~]#: mount /dev/sda2 /mnt

[root@sysrescue ~]#: ntfsfix /dev/sda2

[root@sysrescue ~]# umount /mnt
```

**Solution 2: Remove Hibernation file from partitions**
```
[root@sysrescue ~]#: mount /dev/sda1 /mnt

[root@sysrescue ~]#: mount -t ntfs-3g -o remove_hiberfile /dev/sda1 /mnt

[root@sysrescue ~]# umount /mnt

[root@sysrescue ~]#: mount /dev/sda2 /mnt

[root@sysrescue ~]#: mount -t ntfs-3g -o remove_hiberfile /dev/sda2 /mnt

[root@sysrescue ~]# umount /mnt
```



**Error 2: Cant unmount, target is too busy, my smooth brain forgot I was still in the directory that I was trying to unmount lol, you just leave the directory but if that does not work**
**Solution 1: Check to see who has the file open**
```
[root@sysrescue ~]# lsof +f -- /mnt
```
**End the process with fuser**
```
[root@sysrescue ~]# fuser -vm /mnt
```

**OR**

**Other options are force unmount**
```
[root@sysrescue ~]# umount -f /mnt
```

**OR**

**Lazy unmount**
```
[root@sysrescue ~]# umount -l /mnt
```



## **Extra Info**

[System Rescue](https://www.system-rescue.org/)

[Chntpw Wiki](https://en.wikipedia.org/wiki/Chntpw)



