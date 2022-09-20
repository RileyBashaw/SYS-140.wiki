Memory Management Handout- 

It is the Operating System's responsibility to determine how memory is used.

The Memory Management Modules keep track of the memory on your computer. It can do memory partitioning where it breaks up information into different sections, fixed partitioning where it splits it into equal sizes, and variable partitioning which allows for the size of the partition to be changed after creation.

Virtual memory is used by the system for running applications, and overflow from the virtual memory can go onto the system's storage temporarily to help store temporary files. The Operating System and CPU work together to manage it.

Paging is when the physical memory is divided into equally sized spaces and is used to load temporary information via the RAM.

**Memory Management Requirements**

Relocation is when programs are in multiple areas and aren't in a specific space.

Protection is where the processes are protected from interference from other processes.

Sharing is where the system allows for multiple programs to run and access the same memory.

Contiguous Organization is where programs are organized into modules that are both modifiable and not.

Non-contiguous Organization is where information is stored in locations based on need rather than available space. 

Segmentation is where programs can pull data by referring to its location via a segment.



**Process Management Handout**

The CPU is responsible for executing programs and other system activities. Process management is done by the operating system and it figures out where the data needs to go. 

The Operating system on a computer manages processes by using it's hardware to do so. It also tracks all of the active processes to helps manage system resources so the system can perform optimally.

Computers have different process states, which would be executing, waiting, blocked, suspended, and ready. 

Operating Systems use a process to identify information along with other processes.

Threads from the CPU are used by programs to help optimize, switch between processes to help the programs, and during heavyweight tasks they are scheduled based on first come first serve.

Process Scheduling

Computer resources are scheduled before it executes them. Scheduling is necessary because it tells the system what to do based on a specific ruleset that the operating system sets.


**Memory Overview**

RAN is Random Access Memory (Found on components and is changeable, but doesn't stay when power is removed), ROM is read only memory (Cannot be changed and data stays on it when power is removed).

SRAM is faster than DRAM, but more expensive, and the 1's and 0's inside of DRAM must be refreshed.
SRAM is cache memory, so it is used in components such as the CPU. It holds the most used data.

Cache, RAM, and then Hard Drive are the places information can be found. They also go in descending order in terms of perfomance when information is needing to be pulled.

**Planning A Memory Installation**

Installed memory has to be the right size for your needs, and support your system type.

Memory goes by DRAM (Cache Memoru), DDR, DDR2, DDR3, DDR3L, DDR4, DDR4L. L series RAM is at 1.35 Volts rather than 1.5V. Rambus DRAM is used in pairs on dual and quad channel motherboards. All slots have to be filled to use the RAM!

Heatspreaders are used outside of RAM to help dissipate the heat.

DDR2 starts at 1066MHz, and DDR4 starts at 3200MHz.

There are different features that help the memory check for errors, data accuracy, and additional stuff such as thermals and clock accuracy. All of these are used to ensure that the RAM is functioning correctly and the data is being written accurately. The XMP profile also helps the BIOS overclock the system using voltage and timing settings.

Parity is where binary checks itself for accuracy, and if it detects 2 bits of error, it won't fix the issue, but if it's one then it will fix it.
ECC (Error Correcting Code) memory is used in servers, and non-parity RAM don't fix these issues.

Depending upon the Operating System you are using, you may want more RAM. Older Operating Systems use less RAM, newer ones generally require more depending on how demanding they are. Windows 10 absolute minimum is 1gb.

Windows 10 Home supports a max of 128gb of RAM in the 64 bit version, and the Enterprise/Pro version supports up to 2tb in 64 bit.

You can check the amount of memory by going to your system information in your settings on Windows 10.

Channel A is Single channel memory, Channel A and B is using dual channel memory.

**Virtual Memory Caching**

Virual memory uses Hard Drive space like it would use RAM, as temporary storage. A swap file does the same kind of thing as RAM, however it is a dedicated space for putting this temporary data.

**Monitoring Memory Usage under Windows**

To utilize Task Manager you can either press ctrl+alt+delete, or even going to Task Manager by right clicking the taskbar. 
The Task Manager shows multiple things, such as the total amount of RAM installed, the total amount of Cached memory on the HDD,and the total amount of threads on the processor, and more. It can even show the amount of uptime your system has without shutting down. 

The task manager can also show the speed of the RAM you are using, as well as the number of slots being used for the RAM. This also refers to the type of RAM being used, SODIMM for a laptop and DIMM for a desktop.

**Flash Memory**

Flash memory is a solid state memory that holds data externally when the computer is powered off. They are often form factors that are easy to carry around and travel with. Modern computers use flash memory to hold the BIOS, and modern devices like smartphones, network devices, tablets, and more use flash memory to keep their stored data when they don't have power. 

USB Flash drives are one of the biggest reasons for data loss, mostly due to people removing them when they are writing/reading data, hence why they need to be removed properly by clicking the "eject" button within whatever OS is being used.

Given flash drives are so cheap, they are a viable solution for working with a team and sharing data.



Have you ever had issues with a program using excessive amounts of memory or disk space and slowing down your computer? If so, how did you identify and solve the problem?

Yes! I had an older laptop running Linux Mint, and it only had 4gb of RAM. While this is technically sufficient, it was struggling with some tasks and maxing out the RAM, so I decided to upgrade it to 8gb, which fixed the issue immediately!

Talk about your experience with using flash memory (for example, USB flash drives) in the past. Do you think making hard drives out of flash memory rather than spinning disks would be a good decision? (We'll be discussing drives like this in more detail in a couple of weeks!)

My experience with flash drives has been quite good, however, I have had some data corruption happen to me. Flash drives are more prone to data corruption than HDDs or SSDs, so utilizing flash storage would not be as stable as spinning disk drives.

