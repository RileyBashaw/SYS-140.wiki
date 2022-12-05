Video Notes

Binary is represented by 1's and 0's, 1 is on, 0 is off.

Positional notation is adding additional digits from the Base 10.

Alphanumeric characters are used in URLs and URL Shorteners.

Number Systems: Decimal, Binary, Octal and Hexadecimal - Medium.com Notes

Base 10 (Decimal) Base 2 (Binary) Base 8 (Octal) Base 16 (Hexadecimal) - Uses 10 digits and 6 Characters to show any number

0 is a very important number in these values, because it helps us understand the size of a number.

Add a digit to the left to make right 0 when you have used all symbols, then add 1 to the digit on the left to the last symbol. When you utilize all symbols on both left and right, make both 0 and add 1 to the left.

Once you reach 9, make closest right digit 0, add 1 to the left to make the value 10. Continue to add further value (20,100, etc)

To read numbers, look at the symbol that represents the quantity (0 through 9) and the value of the digit based on it's spot in the number.

Example: 8 means 8, 24 is [4 is 4, 2 is 20], 564 is 6+(104)+(5100)=546

Binary: 01 is 1, switch around it becomes 10. 0,1,10,11,100,101,110,111,1000 - Continue changing 0's to 1's, and add additional digits as you go on.

101 is the number 5 because 101 represents 5 changes from 01.

Given this, there are 10 digits and 6 in Hexadecimal, so once you reach past 9, the next number represented becomes A, B, C, and so forth, all the way to F, and then it starts again at 10.

Hexadecimal Notation - Medium.com

1001101110011110110101 Binary to Hex: 10=2 0110=6 1110=E 0111=7 10011=B 0101=5

0x39A7F8 Hex to Binary: 3=0011 9=1001 A=1010 7=0111 F=1111 8=1000

Signed and Unsigned Numbers - Medium.com

111011 = 2^5 2^4 2^3 2^2 2^1 2^0

When 111011 is shown as a 32-bit computer word (0000 0000 0000 0000 0000 0000 0011 1011) The least significant bit is on the right, and the most significant is on the left.

Unsigned coding is when every number has different encoding, so with w bits the number range is 0 to 2^w-1

Two's Completement Coding is used to represent negative values, so the most significant bit is negative. All negative numbers in this scenario have a 1 in the most significant bit (A sign bit, 1 is negative and 0 is positive).

1011's value calculated = (-1*2^3)+(0x2^2)+(1x2^1)+(1x2^0)=-8+0+2+1=-5 W bit number range = -2^w-1 to 2^w-1-(1)

To convert between 16 bit and 32 bit, just add more 0's, hence why it's called a Zero Extension!

Sign Extension is essentially inverse, converting 0's to 1's and vice versa. (0100 becomes 1011)


The Computer Processor, also known as the CPU, (Central Processing Unit) is essentially the determining factor of a computers processing power. It follows instruction, does calculation, and determines input and output functionality.

Major manufactures for processors include Intel, Nvidia, AMD, Motorola, VIA, Apple Inc., Samsung, and Qualcomm. AMD and Intel are the leading manufacturers in the laptop and desktop CPU market, and others handle mobile processors for smartphones, tablets, etc.

Processor speed is measured in hertz, by todays standards in gigahertz (GHz) and original PC processors were measured in hertz, Todays CPUs run around 5GHz,one of the originals (the 8088) ran at 4.77MHz. One hertz is equal to one cycle per second, so one gigahertz (GHz) is 1 billion cycles per second.

Old CPUs used to process 2-16 bits at a time, todays CPUs can do either 64-128.

Buses

Given that processors function using binary (1’s and 0’s) that code has to travel within the processor, as well as to other chips outside the processor. Electronic lines are referred to as buses, which are what move these 1’s and 0’s, and internal data buses are within the CPU.

Bus lines refer to the bits, hence 16 bit processor has 16 internal data buses. Todays processors have 64-128 internal data bus lines.

CPUs have the external data bus to connect the CPU to the keyboard, mouse, hard drive, and etc. it’s essentially an external data path. Todays PCs have 64-128bit paths.

ALU=Arithmetic Logic Unit Does all calculations for the computer.

Having a larger bus (more bits) can increase performance, similar to having more lanes on a highway.

Processors have pipelines to do multiple tasks. You can either make it work faster, distribute the load, break into smaller tasks, or repeat the task multiple times.

CPUs, whether they be 32 or 64 bit, have separate paths for different tasks.

Speed of a CPU can be determined by the model number of the chip.

When a CPU turbo boosts it allows for it to handle processes faster.

CPU throttling happens when the CPU can't handle itself, temperature and power-wise.

A CPU's cache is used for handling the processors tasks. When data isn't in the cache, it then utilizes the ram, and lastly the storage device (HDD or SSD) As you go through descending order, the CPU cache is the fastest and the HDD is the slowest.

The clock speed is determined default by the manufacturer, however you can overclock or underclock yourself. It determines the speed at which the 1's and 0's go in and out of the processor. Nowadays, processors send data four times in one clock cycle.

Threading is a way of handling tasks, and the operating system will allocate information for the threads to handle. Multithreading can assist with multiple tasks to prevent the PC from slowing down.

Older systems were bottlenecked by the L2 cache because it was used ram and additional components as well as L2 and the motherboards cache. AMD's direct connect allows for the all of the CPU cores to connect straight to the memory, expansion slots on the motherboard, and other processor cores.

Multi-core processors started with dual-core, went to tri-core, and we are now onto quad-core, hexa-core, and octa-core for consumer computers. Today's processors have their own memory controllers, while some older models did not, and had a separate memory controller outside the CPU.

Intel and AMD both have GPUs within the CPUs of some of their processors. They call them IGPUs or IGP, or in some cases, an APU. Integrated GPUs in CPUs utilize the systems ram as virtual memory.

Multicore processors can utilize virtualization by running virtual machines on the computer.

When purchasing Virtualization software, they may charge per processor, socket, or per core.

Tier list of Intel processors: i7, i5, i3, Pentium, Celeron, Atom.

Tier List AMD processors: FX, Phenom II, Athlon II (Mobile and APU), Sempron APU/Mobile, A-Series/Mobile, and Turion.

CPU sockets on processors vary between generations, and between AMD and Intel.

Processor cooling is done via heatsink, fan, thermal paste or a pad, liquid cooling, phase charge cooling (used in refrigerators), heat pipes, or passive cooling. Cooling touches the top of the CPU and thermal conductivity takes the heat from the CPU to the used method of cooling.

Installing a processor is as easy as pulling up the retention lever, lining up the processor with the rectangle in the corner of the socket, and pulling down the lever once it's in. An anti-static wrist strap is recommended for doing this to prevent static charge, as it can damage the components.

While upgrading a processor you want to make sure that your system meets the power requirements and that the socket type is the same.

While Overclocking a processor, you want to make sure that you do so carefully, as it can damage components, crash programs and cause the system to blue screen, and voids the warranty on some processors. It also can cause thermal throttling if the heating is not up to par.

The chapter portrays pipelines as a unquestioned benefit, but can you think of any downsides to pipelining, or any scenarios where pipelining may not be effective? Pipeling can be an issue when you want to want to take care of tasks without shifting between productivity methods. I can imagine that if the system interprets how to handle a load wrong, it can cause slowdowns in the process of doing so.

Consider the tasks you typically use your personal computer for. Would you benefit more from increasing the amount of cache/RAM (faster access, but more expensive) or disk storage (slower, but cheaper)?

I would benefit from using higher capacity SSDs rather than HDDs because I do a lot of data transferring between my PC and my FTP Server, so I can see it being a faster method of storage for both accessing the data and transferring it.

Memory Management Handout-

It is the Operating System's responsibility to determine how memory is used.

The Memory Management Modules keep track of the memory on your computer. It can do memory partitioning where it breaks up information into different sections, fixed partitioning where it splits it into equal sizes, and variable partitioning which allows for the size of the partition to be changed after creation.

Virtual memory is used by the system for running applications, and overflow from the virtual memory can go onto the system's storage temporarily to help store temporary files. The Operating System and CPU work together to manage it.

Paging is when the physical memory is divided into equally sized spaces and is used to load temporary information via the RAM.

Memory Management Requirements

Relocation is when programs are in multiple areas and aren't in a specific space.

Protection is where the processes are protected from interference from other processes.

Sharing is where the system allows for multiple programs to run and access the same memory.

Contiguous Organization is where programs are organized into modules that are both modifiable and not.

Non-contiguous Organization is where information is stored in locations based on need rather than available space.

Segmentation is where programs can pull data by referring to its location via a segment.

Process Management Handout

The CPU is responsible for executing programs and other system activities. Process management is done by the operating system and it figures out where the data needs to go.

The Operating system on a computer manages processes by using it's hardware to do so. It also tracks all of the active processes to helps manage system resources so the system can perform optimally.

Computers have different process states, which would be executing, waiting, blocked, suspended, and ready.

Operating Systems use a process to identify information along with other processes.

Threads from the CPU are used by programs to help optimize, switch between processes to help the programs, and during heavyweight tasks they are scheduled based on first come first serve.

Process Scheduling

Computer resources are scheduled before it executes them. Scheduling is necessary because it tells the system what to do based on a specific ruleset that the operating system sets.

Memory Overview

RAN is Random Access Memory (Found on components and is changeable, but doesn't stay when power is removed), ROM is read only memory (Cannot be changed and data stays on it when power is removed).

SRAM is faster than DRAM, but more expensive, and the 1's and 0's inside of DRAM must be refreshed. SRAM is cache memory, so it is used in components such as the CPU. It holds the most used data.

Cache, RAM, and then Hard Drive are the places information can be found. They also go in descending order in terms of perfomance when information is needing to be pulled.

Planning A Memory Installation

Installed memory has to be the right size for your needs, and support your system type.

Memory goes by DRAM (Cache Memoru), DDR, DDR2, DDR3, DDR3L, DDR4, DDR4L. L series RAM is at 1.35 Volts rather than 1.5V. Rambus DRAM is used in pairs on dual and quad channel motherboards. All slots have to be filled to use the RAM!

Heatspreaders are used outside of RAM to help dissipate the heat.

DDR2 starts at 1066MHz, and DDR4 starts at 3200MHz.

There are different features that help the memory check for errors, data accuracy, and additional stuff such as thermals and clock accuracy. All of these are used to ensure that the RAM is functioning correctly and the data is being written accurately. The XMP profile also helps the BIOS overclock the system using voltage and timing settings.

Parity is where binary checks itself for accuracy, and if it detects 2 bits of error, it won't fix the issue, but if it's one then it will fix it. ECC (Error Correcting Code) memory is used in servers, and non-parity RAM don't fix these issues.

Depending upon the Operating System you are using, you may want more RAM. Older Operating Systems use less RAM, newer ones generally require more depending on how demanding they are. Windows 10 absolute minimum is 1gb.

Windows 10 Home supports a max of 128gb of RAM in the 64 bit version, and the Enterprise/Pro version supports up to 2tb in 64 bit.

You can check the amount of memory by going to your system information in your settings on Windows 10.

Channel A is Single channel memory, Channel A and B is using dual channel memory.

Virtual Memory Caching

Virual memory uses Hard Drive space like it would use RAM, as temporary storage. A swap file does the same kind of thing as RAM, however it is a dedicated space for putting this temporary data.

Monitoring Memory Usage under Windows

To utilize Task Manager you can either press ctrl+alt+delete, or even going to Task Manager by right clicking the taskbar. The Task Manager shows multiple things, such as the total amount of RAM installed, the total amount of Cached memory on the HDD,and the total amount of threads on the processor, and more. It can even show the amount of uptime your system has without shutting down.

The task manager can also show the speed of the RAM you are using, as well as the number of slots being used for the RAM. This also refers to the type of RAM being used, SODIMM for a laptop and DIMM for a desktop.

Flash Memory

Flash memory is a solid state memory that holds data externally when the computer is powered off. They are often form factors that are easy to carry around and travel with. Modern computers use flash memory to hold the BIOS, and modern devices like smartphones, network devices, tablets, and more use flash memory to keep their stored data when they don't have power.

USB Flash drives are one of the biggest reasons for data loss, mostly due to people removing them when they are writing/reading data, hence why they need to be removed properly by clicking the "eject" button within whatever OS is being used.

Given flash drives are so cheap, they are a viable solution for working with a team and sharing data.

Have you ever had issues with a program using excessive amounts of memory or disk space and slowing down your computer? If so, how did you identify and solve the problem?

Yes! I had an older laptop running Linux Mint, and it only had 4gb of RAM. While this is technically sufficient, it was struggling with some tasks and maxing out the RAM, so I decided to upgrade it to 8gb, which fixed the issue immediately!

Talk about your experience with using flash memory (for example, USB flash drives) in the past. Do you think making hard drives out of flash memory rather than spinning disks would be a good decision? (We'll be discussing drives like this in more detail in a couple of weeks!)

My experience with flash drives has been quite good, however, I have had some data corruption happen to me. Flash drives are more prone to data corruption than HDDs or SSDs, so utilizing flash storage would not be as stable as spinning disk drives.

Storage Methods Handout:

Contiguous Allocation - Fixed Allocation where the file cannot grow in size and is based on a certain limit set at its creation.

Linked-List Allocation - Each file is associated with a pointer that points to the next file block. Files can grow with the use of the blocks, however, it is unreliable since missing pointers can create issues with missing files.

Segment-Based Allocation - The file points to the blocks beginning and ends in pairs. Due to the increased amount of fragmentation, it can cause slowdowns compared to other methods.

Indexed Allocation - Uses an index to track the location of blocks. The user can declare the maximum size of the files created. It's a faster method of storage, however, file blocks will be all over the disk without any order.

Multilevel Indexed Allocation - Same thing as Indexed Allocation, however, it's optimized for both large and small files.

Inverted Allocation - Best for a device being used as a backup, because it may be slower in speed, but it keeps all versions of any modified file without replacing the original. Content shares the same disk blocks used for storage.

Secondary Storage Management Handout:

The main purpose of a computer is to execute programs/commands. RAM is ideal to run these programs, however, given their size, it cannot hold it permanently.

Disk Structure - The platters on disks are separated into tracks, and each track has different sectors. Each of these platters has two surfaces. To access these parts of the drive, these factors must be known to the computer, it must know the path.

Disk performance is based on the operating system using the given hardware efficiently.

Access time is calculated via the seek time, latency time, and transfer time.

Disk space management is done by utilizing the space efficiently and having a good speed to access said files. Knowing where the free space is via having the free space list, bit map, free sequence list, or the linked list is necessary.

Chapter 7 Reading:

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

Chapter 12 Reading Overview

Design Overview: Benjamin Bloom created a model for learning objectives, and this can be applied to learning about computers. Bloom's Taxonomy from top to bottom: Creating, Evaluating, Analyzing, Applying, Understanding, Remembering.

Computer System Design:

CAD and CAM are software both used by manufacturing and design engineers, and they require beefy systems to run smoothly, often using enterprise-grade gear.

Gaming PCs can use a variety of different parts based on the user's budget and what games they want to play, and what settings.

Audio/Video Editing Workstations use a lot of HDD space and RAM, given they need to be able to handle a lot of different edits at once on the system, as well as holding raw footage and audio files. They also can require high-end systems if they want top-of-the-line equipment.

Virtualization Workstations either have at least one operating system or use provide the user with their own stable environment along with other users. These systems specifically have the storage set up so users can either access it regardless of the user and share it, or individual storage amounts if the users are working independently. A NAS would be an applicable storage solution here.

Thin Client Workstations are very low end machines that are just utilized for streaming a virtualized environment to the user. Having a fast network connection is a very important factor for this kind of workstation.

A Thick Client Workstation is the most common type of computer, often used by most consumers where they just want most of their storage local and for the computers to be running individually for the users as opposed to running on a virtualization server.

A Home Theatre PC is used for multimedia streaming within a server, and often have parts that would be associated with a home theatre, such as expanded audio or video ports, TV tuners for receiving video via COAX, a DVR, or may even be running a linux-based operating system. Another important factor is they are usually compact so they can fit within a media cabinet.

Home Servers are used to store data, media consumption, device control, web server hosting, or even managing backups for devices. There are plenty of uses given that home servers can be used as the owner sees fit.

Industrial Computers are specifically used for a particular job. For instance, used for car repair shops, store displays, kiosks, and more. Depending on the use case, they can be customized for outdoor use, indoor use, or any sort of conditions required.

Mobile Computers are thing such as laptops, tablets, and ultrabooks, which are used for travel and meant to be lightweight and easy to move with. Having mobile connectivity such as cell service via providers like Verizon and AT&T may be useful, and depending on the use case, expanded ports, as well as additional peripherals, may be desired.

Motherboard And Associated Component Design:

Depending on the CPU and motherboard you decide on, you will get different ports to choose. For instance at the time of the textbooks publishing, you can get six USB ports with an Intel Haswell Chipset, as well as a PCIE 3 slot and a built-in GPU with the CPU. The AMD 990FX would get you to support for 4 video cards but no PCIE 3 expansion slot.

When purchasing a motherboard, it is important to consider the form factor, available I/O ports, and the CPU socket type to make sure it will work with your desired processor, along with how much RAM it supports and more.

Storage Subsystem Design:

Current storage uses either SATA or M.2 connectivity for data transfer, Molex or data power for traditional storage, and power via the motherboard for M.2. Storage comes in 1.8, 2.5, 3.5, 5.25 inches. Storage uses USB, Firewire, eSATA or eSATAp for external connectivity. External power can be given the same way. RAID is used for redundancy and speed for drives. Drives will either be HDDs, SSDs, hybrid drives (a crossover between HDD and SSD) or flash media. Storage device speeds are better for SSDs than HDDs due to the difference between HDDs having moving parts and SSDs being all memory modules.

Troubleshooting Overview:

When troubleshooting, staying dedicated to finding a solution is key. This is important because having a system results in a loss of profit and productivity. Using any resources you can to fix the problem is also an important factor because the internet is your best friend when it comes to problem-solving. Your own experience and other technicians are also very valuable resources. When problem-solving, using a structure such as what the textbook lists are very helpful.

Step 1. Identify the problem. Step 2. Establish a theory of probable cause (question the obvious). Step 3. Test the theory to determine the cause. Step 4. Establish a plan of action to resolve the problem and implement the solution. Step 5. Verify full system functionality and, if applicable, implement preventive measures. Step 6. Document findings, actions, and outcomes.

Reading Questions

Based on the chapter, what are the three most important components to think about if you were building a computer for yourself? How about if you were building a computer for another family member?

When building a computer for myself, I would be looking at CPU, RAM, and storage, because I strive for performance. When building a PC for a family member, I would honestly be looking at the same components.

Think back to the last time you had to troubleshoot a problem with your computer. What steps did you follow? Did you follow a different set of steps than the book recommends, and if so, do you think following the book's steps would have worked out better or worse?

The last time I had to troubleshoot an issue with a computer, I followed a very similar set of instructions to what the book recommends. I ran into this issue when my computer was having FTP server connectivity issues. I identified the issue, tested my theory, and went through all of the steps aside from step 6.







**Week 6 Readings:**


**System Utilities Handout**

A utility allows for the user to perform maintenance on the system being used. It can allow the user to browse and edit files, images, and programs, defrag and clean disks, backup files, apply screen savers, set up administrative privileges, remove viruses and add antivirus, filter content from the internet, burn discs, and general Maintainance.

File Manager allows the system to browse and edit files.

Search Utility allows for you to search files based on properties you can filter.

Image Viewer allows the user to work with images and view them.

Disk Cleanup allows you to remove files from your drives.

The Uninstaller allows you to remove programs and files from your system.

The Disk Defragmenter allows for you to organize and optimize unused space from removed files and blank spaces on the disk.

Backup and Restore Utilities allow you to manage additional copies of files on your system, if not your system as a whole.

The Screensaver is a utility that allows for an image or animation to show when a system has been untouched or inactive for a certain amount of time.

A personal Firewall allows for the user to protect their computer from any connection it may have to the network outside their PC.

Antivirus Programs prevent unwanted and potentially harmful files from making their way into the systems files, and if they do, it eliminates them with a system scan.

File Compression is when you shrink files to a different size, making them smaller and easier to transport and/or store. Compressing files can improve a system's speed.

Media Players allow for you to view any media files on your computer in a variety of different formats, whether they be video and/or audio based.


**Chapter 16 from A++ Textbook**



**Microsoft Management Console**

The Microsoft Management Console holds tools that are used to maintain the PC. The console can be accessed via the System and Security Control Panel, and making your way to Computer Management. You can start the console by typing in the mmc path\filename.msc.

This console provides many of the necessary tools for IT technicians.


**Managing Services and Applications**

Services and Applications contain many different features based on the computer and what it has loaded on it. In order to access these settings, being a system admin is necessary given they change system settings.


**Overview of the Windows Boot Process**

BIOS and UEFI configurations will make an impact on boot times and how the system boots. You can boot from a drive partition, CD or another disc, USB device, hot-swappable drive, netboot from Apple computers, or PX, which is a computer image on a network device.

startup files are pulled from the boot device and you can find the boot partition by looking for %systemroot% .


**Advanced Boot Options/Startup Settings Menu**

Boot options include Safe Mode, Safe Mode with Networking, Safe Mode with Command Prompt, enabling Low-Resolution video, Last know config mode, debugging mode, enabling boot logging, disabling automatic restart on system failure, disabling driver signature enforcement, starting windows normally, repair your computer, reboot, and disable the early launch of antimalware protection.

Using Safe Mode is one of the first best ways to determine what is slowing down your computer or if it is having blue screens, or generally most issues.
Safe Mode starts with minimal applications and startup processes, so the system can boot safely without too much strain or too many processes, so you can troubleshoot. 

Last known good configuration is also a good tool because especially after Windows Updates, it can be good to see what problems may occur after updates.

**System Configuration Utility**

The System Configuration Utility is accessed via the msconfig command by hitting the windows key + R and typing msconfig. 

The System Configuration Utility is used as a more simple way of making changes to your system without the increased risk of errors in typing, deleting files accidentally, or other things that can happen when working from a command prompt with no graphical interface.

The Diagnostic startup within the System Configuration Utility allows for those who use it to create an environment for troubleshooting so when you start up using it, only basic drivers and services are used.

The Boot Tab allows for easy access to how the system boots.

Safe Boot offers multiple options: Minimal, Alternate Shell, Active Directory Repair, Network, No GUI, Boot log, Base Video, OS boot information, and Timeout.

The Windows 10 System Configuration Utility allows for you to change what services are activated on startup and allowed to run while the system is running.


**Task Manager**

Task Manager is used to displaying applications that are running on the system and the number of resources they are using. It is also used to display system resource usage, application history, the startup menu for applications, along with users, details, services.


**Guiding Questions**

Pick one of these tools available in the System Management Console (Task Scheduler, Event Viewer, Shared Folders). Do you think you would find it useful when doing your day-to-day computing tasks? Why or why not?

Shared Folders would be a very useful thing tool for my day-to-day tasks, because between all of my computers at home, it would be nice to not push all of my file sharing through one computer.

What is the usefulness of a tool like Windows Task Manager? Have you ever used this tool in the past, and for what purposes?

Tools like Task Manager are very helpful because in the past I've used it to force close applications that are having issues closing.






**Week 7 Readings**


Command Prompt is the most well-known command line, and Powershell is used for automation on Windows.

Windows Server is an instance where you would want to use PowerShell because you use it on Server Core.

Windows Preinstall Environment and Recovery Environment are places to use the command prompt, however, using PowerShell with Preinstall Environment it's better to use PowerShell.

PowerShell is often better because it has more capabilities than the command prompt, due to the fact that the command prompt is an interpreter, and can handle most Microsoft-made products.

Running commands in PowerShell vs command prompt allows for quicker processing of commands.

Given PowerShell is object-oriented, you get an Event log that can allow you to record command outputs in things such as excel or sort them using the Sort-Object command.


**Week 7 Readings**


**Basic Operating Systems Overview**
Computers run using an Operating System (OS). It is software that allows the computer to talk between software and hardware.

Examples of OS's are Linux, Mac OS, Android, Chrome OS, Windows 11, 10, 8, 7, Vista, XP, etc.

An OS can be either command based or provide a Graphical user interface, also known as a GUI.

Files are containers that hold computer information and are readily available for the system to access.

To access the command prompt on windows you can search for it in the search bar or go the start menu and access all programs, go to accessories, and choose the Command Prompt option.

Given the Command Prompts importance in an OS, it is important that technicians know how to use it since it may be the only tool capable of fixing some problems.


**Basic Windows Usage Overview**

The Windows Desktop and Start Screen show any pinned applications, readily accessible programs or files on the desktop, the date and time, network connectivity, and additional utilities and functions. Depending on the OS these can vary, especially with how the user customizes it.

Some OS's such as Windows 8 show live tiles, that switch periodically, to show things such as photos within your photo album.

Hitting the Windows key on your keyboard brings up the start menu on Windows 10, and allows you to scroll the applications and see your utilities.


**Windows 10 Desktop Components**

Shortcuts and Tiles can be added to the desktop and start screen based on your own personal preference and default ones are often set for you.

The recycling bin is an icon that allows the user to permanently delete unwanted files, otherwise, they stay there until the recycling bin is emptied.

Cortana, the virtual assistant, can fulfill requests asked of it such as playing music and showing the news.

The Task view allows you to see all active applications and desktops so you can view and manage specific applications if you have many open at once.


**Managing Windows Files and Folders**

Working with folders is an important skill on Windows, since in order to be a technician you need to be able to do it quickly and without making mistakes.

All files have names and file types, and searching files is not case-sensitive.

Files are usually organized within folders on your computer, whether it be by file type, size, or name. 

Windows will normally hide the file extension (What type of file you are working with) This can be turned on within the file manager settings.
Doing this is the same on both Windows 8 and 10.

The most common different file extensions are AAX, AI, BAT, BMP, CAB, COM, DLL, DOC or DOCX, DRV, EPS, EXE, GIF, HLP, INF, and INI.

When using Windows File Explorer, it will always tell you the file path at the top of the Explorer. This helps you find your way to the file if you need to look for it again, and you can copy and paste the path in the search bar to find it again as well.

The Windows Explorer display options allow for you to choose what you want to see within file explorer, whether it be turning off or on file size info, file icons on thumbnails, etc.


**Searching and Indexing**

You can use the folder option in File Explorer to aid in file searches. In Windows 10 you can also use either Cortana or the search bar to find files.

Within the search tab you find both online searches as well as searches within your computer, and for Windows 7 it's only local files that it will search.


**Editing the Windows Registry**

Changes to Windows are done through Control Panels and the system registry. 
regedit and regedt32 are two ways to access the registry via the command prompt.

For 64 bit versions of Windows the registry 32 and 64 bit.





**Week 8 Readings**


**I/O Interface Reading**

Mode of Transfer is any way that binary is transported from an external storage device to another storage device. These methods include programmed I/O, interrupt - initiated I/O and direct memory access (DMA).

Programmed I/O is where instructions from the computer's programming tell the data where to go and how it will be managed.

Initiated I/O is where a signal requesting data can be prevented to allow for an I/O transfer.

Direct Memory Access is where a data transfer will occur between a SSD or HDD and is only limited to the speed of the memory buses, eliminating the need to use the CPU.

A Bus request is where the DMA controller is used to force the CPU to give up control of any buses. A bus grant allows the CPU to tell the DMA to take control of the buses.

A burst transfer is where the DMA will return the bus after a data transfer, and the CPU is stopped in the process.

Cyclic stealing is where the DMA controller will move one word at a time and afterwards will return the bus control to the CPU. In this time the CPU will delay operating for a memory cycle to allow the direct memory I/O transfer to take a memory cycle.

Interleaved code is where the DMA controller will control the bus while processor is not utilizing it.



**Difference between Serial and Parallel Transmission Reading**

Two methods are used for transferring data between PCs, Serial and Parallel transmission.

Serial transmission allows for data-bits to go from PC to PC in both directions at 8 bits per clock pulse. In Parallel transmission bits move at the same time between PCs, and is faster at transmitting bits over short distances.



**Difference between Programmed and Interrupt Initiated I/O**

Programmed I/O - Controlled by the PCs programs, and the CPU is utilized for transfers. This is not as efficient given the CPU is constantly on standby and cycles are wasted. This is the easier of the two to understand, however, the performance is the biggest tradeoff.

Interrupted I/O - Controlled by commands given by the CPU, however, the CPU is not utilized for transfers. Given the CPU is not used, this is the most efficient means of binary transport, making it the faster of the two methods. It may be more difficult to understand given if the user uses low-level coding languages, but it is the most efficient method given its performance.




**Linux Lab: Using Command-Line Programs**

What options makes ls not ignore entries starting with a period?
-a and --all.

What option will specify the maximum number of iterations the top program goes through before ending?
-n

Unlike Windows, the ping command will run forever by default. What option allows you to specify the number of packets ping will send before stopping?
-c



**Week 12 Readings-2**


**Security Policy**
BYOD, or bring your own device, can be difficult given IT has to be clear as to what is acceptable to have on the company network. Having a security policy is very important given they need to have documentation describing what is acceptable and not to make sure confidential information is not at risk.

This can include guidelines regarding physical access, virtual access, antivirus, acceptable use on the network, passwords, email usage, and emergency procedures if anything bad happens within the workplace.


**Physical Security**
Making sure things are locked up and secure is a big part of making sure that hardware is safe when it comes to security. Using keys, locks, and more of course can help keep things protected. Using things such as electronic keycards can also be very helpful, given all information regarding them can be stored on a database, they're easy to program and recover, whoever accesses a room requiring them can be monitored, and the keys can be reprogrammed and old codes can be deactivated in order to let people in.

These cards are usually programmed via RFID.

One of the things that are used for documentation that is on-hand (Via printed on paper) can be shredded and have a certificate of destruction or proof of incineration made for them, so the company has reassurance that the files have been destroyed.

Multifactor Authentication is great because it provides an extra layer of security for a given account, since if someone manages to get through the first layer of security (usually the username and password) they then have to get through using biometrics such as fingerprints, retina scan, etc, or additional cards, USB security keys, etc.

Biometrics are used for login for things such as rooms and devices, and phones are a great example of it. It's harder to lose and harder to bypass given it's using someone's physical being. This can include your fingerprints, facial recognition, hand scanning, eye scanning, or even voice recognition.



**User Education**


**Security Threats and Vulnerabilities**
There are a few different types of Malware:
Spyware, which collects your personal information without you knowing it's there.

A virus, which makes itself known by doing something harsh to the computer, such as displaying messages, prevents it from booting or making it run slow, 
or even changes your computers properties/permissions and can log keystrokes on the PC.

A worm spreads between devices while being quite and may not make itself noticeable.

A Trojan will disguise itself until it's on your system and gain access to your device that you don't intend to give it.

A Rootkit will gain access to administrative powers on your PC.

Ransomware will lock up parts of your device and try to force you to pay money in order to release it.

There are many symptoms of a virus on your computer, however, taking action on anything out of the blue on your computer is often the safest measure for those who do not know much about computers.


**Social Engineering**
Tricks people into giving out information, such as scam calls, emails, and online surveys that try to get you to give personal information, and more.


**Phishing**
Phishing is done by trying to get someone to believe information sent to them and get personal information out of the person who is tricked.


**Security Attacks**
Access is where you use dictionaries to access accounts, databases, and more on devices.

A backdoor allows for access to something by bypassing security measures.

A botnet spreads from device to device and essentially takes them over.

Brute force is trying over and over to get into someones account via using all key combos.

DoS is overloading network device to cut off internet to other devices on the network.

DDoS is attacking a device on a network and taking it offline by overwhelming it with network packets.

A man-in-the-middle attack is  getting between the sender and receiver on the network and using it to access the information.

Reconnaissance is where you try to get information about a network before doing additional attacks, such as checking packets, pinging, etc.

A replay is resending network login information to try to get into a network.

A smurf is used to ping a lot of network traffic and cut off internet access to the devices.

Spoofing is faking an ethernet device ID in order to gain the redirected traffic on your spoofed device.

TCP and IP hijacking is stealing an IP address in order to get into a network.

Using a Vulnerability scanner allows for you to see weaknesses in the network, like open ports, out of date software, and unpatched Operating Systems.

Zero Day attacks are when a vulnerability is found in software but fixed immediately.

A Zombie is a device controlled by someone or just meant to complete tasks that cause harm.




**Permissions**


**Share Permissions**
Share permissions allow for you to share the folder with other users if attached to a network, and for you to change whether or not it requires administrative privileges.


**NTFS Permissions**
On an NTFS partition for a drive, you can allow for sharing a folder. You can allow for full control, modify capabilities, read and execute, list folder contents, read, and write. This allows for a variety of different permissions, so you can add them to users accordingly.

Inherited permissions are ones that are taken from the previous folder permissions. For instance, if someone creates a folder within a folder with write-only permissions, the new folder inherits those permissions.

Effective permissions are where you can combine permissions, both personal permissions permitted to specific users, and group permissions.




**Protecting The Operating System And Data**


**Introduction Section**
Some things that are important to protect the OS and data are using the NTFS file system, making sure that Windows is up to date, having additional boot devices, installing antivirus, encrypting data, and putting OS files on additional partitions. More things include updating firmware and drivers, providing adequate Virtual Machine protection, and creating restore points for the OS.

**Backups**
Backing up your drives is very crucial especially if you don't want to lose important data. Backing up your data consistently is very important to allow for recent info to be backed up. Can be backed up to multiple types of media.

Good in case of hard drive failures.



**Guiding Questions**
When it comes to security policies, if an organization doesn't have any in place, which would you put in place in order from most urgent to least urgent in Table 18.1.  Please provide a brief explanation why.

I would implement them in this order: physical access, password, antivirus, remote access, email usage, acceptable use, and then emergency procedures. This is because having physical access on top of additional stuff such as having passwords and antivirus, due to the importance of having the security in place before teaching how to prevent security threats and what to do in the case of them.


Which form of multifactor authentication could be implemented on Skiff 100 computers to prevent someone from being able to log in if they stole credentials?  (Refer back to Table 18.1) Why did you choose those options?

I would recommend using both a password and keycard use, because we could use our preassigned Student ID Cards to get into our systems, assuming the system admins can implement this into the school computers, to verify the students are who they log in as.




**Week 12 Tech Journal Entry**


**CIA Triad Document**
There are three parts of the information security model: Information States, Information Security Properties, and Security Measures.

Information security properties have three different properties: Availability, Confidentiality, and Integrity, which different organizations will have different desires for.

Information States are where information will exist in ram or through a wire temporarily, where the information can only be captured while the data still exists.

Security measures are where companies/organizations secure their information to prevent potential security breaches.

Information Security Properties are confidentiality, where there's the reassurance that the information is safe and only accessible via verified viewers, Integrity, where the information is secure and remains true to its original/actual meaning, and Availability, which determines that it's available to those that need to access it have that access.

Information states are where information systems are protected within multiple states, like being in a system RAM, on a file server, while being sent over a network or via mail servers/routers, etc. Making sure that the data is safely discarded is very important to maintain safety/privacy.



**Chapter 18 Textbook Readings**


**Malware Removal**
Removing malware from a system can help speed it up, and prevent it from crashing and locking up. Malware can cause a multitude of different issues with your PC, removing files, changing its behavior, etc. Ideally to remove malware, what you want to do is identify the problems, remove the device's access to the internet/network, and disable system restore so the malware won't end up on the restore point of the system. After this, you want to update the antivirus/malware, rescan the system for issues, and manually delete anything suspicious on the PC.


**Digital Security Certificates**
A digital security certificate is something that allows for access to restricted information. Something like this is usually generated with a public and private key, so the information can be unencrypted.


**Firewalls**
When a computer connects to the internet, it connects behind a firewall, which helps prevent attacks on the computer, whether it's blocking unpermitted access to the network or packets. It allows only for certain traffic to go through that the firewall allows via ports.


**Whitelists and Blacklists**
Whitelists and blacklists are created to either allow certain people or prevent certain people from accessing information. Blacklists prevent certain people from accessing information, and whitelists allow for people with certain permissions to view information.

**DMZ**
A DMZ is a demilitarized zone that allows the general public to access their public servers/information and only shows what the organization wants the public to have access to. 

**NAT/PAT**
NAT is used for converting private IPs into public ones that can be seen by things such as websites, and any network outside of your own. PAT (Also known as Port address translation) happens in a similar manner where the private IP is converted to the public IP but makes it with a corresponding port number.


**Remote Access To Network Devices**
Remote Access to Network Devices allows people to work on computers remotely, whether it be desktop access to a full fledge computer, NAS storage for files, a dedicated server, and more. Remote access must be secured in a way that gives a proper authentication process, so the information being accessed remotely is seen by those that have authentication.

**Wireless Network Security Overview**
Wireless security was originally insecure, however over time it gained more security as it grew. SAFER+ is used for the security of Bluetooth, another wireless network type, and depending on the type of hardware you have to pick up signals from stuff like wireless network signals, it can be read very easily.


**Guiding Questions**

_Why would you boot into Safe Mode to run an antivirus scan?_

You would boot into safe mode to run an antivirus scan to make sure no unnecessary or additional programs are running, and that Windows is running in its most dumbed down and simple form, therefore it is able to find viruses easier and faster.


_Based on what you’ve learned about processes and how programs are managed in memory, is it a good idea or bad idea to restart a computer after a suspected infection?_

This would be a bad idea because ideally, you want to find the issue before it potentially causes your PC to boot-loop or behaves differently. A virus/malware could also cause changes upon the next bootup of your PC, so isolating the issue as soon as you notice something off is ideal.


_What is the native antivirus tool for Windows?  How does it compare to other antivirus products?_

The native "Antivirus tool" for Windows is Windows Defender, and it does nothing by comparison to most antivirus programs. By comparison, it's a sheet of wax paper and something like Macafee would be a sheet of metal.