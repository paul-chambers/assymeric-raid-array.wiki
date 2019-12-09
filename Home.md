# Creating a RAID-5 or RAID-6 array from drives of dissimilar size

Normally creating a RAID-5 or RAID-6 array on a collection of drives of dissimilar sizes will result in a RAID drive that's a multiple of the size of the smallest drive. For example, if there are four drives of 8TB and one of 2TB, the array will be created from 5 partitions of 2TB each, leaving 6TB unused on the four largest drives.

However, it is possible to get some resilience to drive failures whilst still making use of most of the capacity of dissimilarly-sized drives. This is not a new technique - Synology uses it for their 'Synology Hybrid RAID' (SHR and SHR-2) volume formats.

The twist here is to partition up the drives into equally-sized partitions, so that multiple RAID-5 or 6 arrays can be built across those equally-sized partitions. The multiple RAID arrays can then be pooled together by using them as LVM2 physical volumes, and adding them all to the same LVM2 volume group.

***
# Further Reading
* [sgdisk](http://www.rodsbooks.com/gdisk/) - used to partition the individual hard drives using the GPT partition table format.
* [lvm2](https://sourceware.org/lvm2/) - used to combine the multiple RAID arrays into a volume group, a single large pool of storage blocks. Logical volumes can then be created using storage from the pool provided by the volume group.