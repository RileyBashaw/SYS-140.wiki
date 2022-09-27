**Storage Methods Handout:**



Contiguous Allocation - Fixed Allocation where the file cannot grow in size and is based on a certain limit set at its creation.

Linked-List Allocation - Each file is associated with a pointer that points to the next file block. Files can grow with the use of the blocks, however, it is unreliable since missing pointers can create issues with missing files.

Segment-Based Allocation - The file points to the blocks beginning and ends in pairs. Due to the increased amount of fragmentation, it can cause slowdowns compared to other methods.

Indexed Allocation - Uses an index to track the location of blocks. The user can declare the maximum size of the files created. It's a faster method of storage, however, file blocks will be all over the disk without any order.

Multilevel Indexed Allocation - Same thing as Indexed Allocation, however, it's optimized for both large and small files. 

Inverted Allocation - Best for a device being used as a backup, because it may be slower in speed, but it keeps all versions of any modified file without replacing the original. Content shares the same disk blocks used for storage.




**Secondary Storage Management Handout:**


The main purpose of a computer is to execute programs/commands. RAM is ideal to run these programs, however, given their size, it cannot hold it permanently.

Disk Structure - The platters on disks are separated into tracks, and each track has different sectors. Each of these platters has two surfaces.
To access these parts of the drive, these factors must be known to the computer, it must know the path.

Disk performance is based on the operating system using the given hardware efficiently. 

Access time is calculated via the seek time, latency time, and transfer time.

Disk space management is done by utilizing the space efficiently and having a good speed to access said files. Knowing where the free space is via having the free space list, bit map, free sequence list, or the linked list is necessary.



**Chapter 7 Reading:**

Storage Devices Overview

People use physical devices for storing data locally as well as in the cloud for those that need a lot of space on the go or need to be able to backup their storage for redundancy. 

HDD Overview

HDDs can be hooked up via USB, Firewire, eSATA or eSATAp. HDDs are more commonly used for bulk storage given the price of SSDs. Form factor sizes are 5.25, 3.5, and 2.5. A 1.8 inch size can be found in very small devices.

SSD Overview

SSDs use either DRAM or flash memory and eliminate mechanical failure that HDDs have due to the moving parts. They produce low heat, they're quiet, reliable, and much faster than HDDs due to the fact that they use chipsets rather than a disk. They use a NAND structure to retain memory even after power is removed. Hybrid SSDs have both mechanical and flash technology, and allow for higher amounts of memory at a faster speed than traditional HDDs.

Hard Drive Interfaces Overview

Hard drives use rules in order to operate, IDE (integrated drive electronics), and EIDE, the enhanced variant. SCSI is used in network servers, and IDE is used in must consumer computers. SATA is the older standard for connecting HDDs and SSDs, however, M.2 is slowly replacing it, which is used by M.2 SSDs.

Hard Drive Preparation Overview:

A cluster is a cluster of data on a drive that takes up a certain amount of disk space. It is the smallest amount of space meant for one file.

A cylinder is a part of the disk where tracks are equal in distance from the center of the hard drive. It is a cylindrical space around the disk.

A track is a division of the disk within the HDD.


Fault Tolerance Overview

Fault Tolerance can be achieved by using a system such as RAID. RAID arrays are configured via the BIOS and are meant to use multiple drives to improve redundancy. You can use RAID software to adjust the volumes on your disks. RAID comes in different variants, 0, 1, and 5. RAID 0 doesn't protect data, but it increases performance. RAID 1 is basic HDD protection and mirrors the data to the additional drive. 

0+1 adds both benefits of 0 and 1, at a slightly slower write speed. 1+0 (Also known as RAID 10) is the same thing but has a striped set of mirrored drives as well.

RAID 5 uses 3 drives, so if one drive fails it has two backups.

Given that RAID drives are usually hot-swappable, it makes it easier to replace them while the system is running, which makes it convenient for datacenters and businesses.


