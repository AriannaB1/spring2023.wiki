Welcome to the spring2023 wiki!

![tableofcontents](https://user-images.githubusercontent.com/122931092/213001382-220b6ea1-9b02-48a2-9eb3-8e59f1628a11.PNG)

Reading Journal #1
Section: Numbers Systems-Decimal, Binary, Octal and Hexadecimal

In this reading the author is telling/showing us how to build a number system. Then the author tells us how to make a number system with binary. The binary number system is based on two digits and each position is worth two times more than the previous position (Athapathu, 2017, para. 13). Reading binary is like reading decimals, the right digit says what it means, then the next one means two times the one before it, and it continues. Binary 101 is equal to 5 in decimal. These rules also apply to octal and hexadecimal number systems. I am confused on how the octal system works, I can't figure out how it continues even with the visual aid in the reading. 

This article made me a bit confused because of the language used. The author wrote in broken English so it made it a bit difficult to follow along with what they were saying and understanding some of the ideas written. I believe I still learned something from the article though and I did manage to figure out what it was about. Building and being able to read number systems are important because computers are made up of these codes and it is important to learn these systems if you want a job that has to do with working with computers on a deeper level. This did help refresh my memory from last semester on how to read binary. I feel like I would probably not recommend this specific text to others because of how confusing it is for me.

Section: Hexadecimal Notation

Hexadecimal uses digits 0-9 and characters starting from ‘A’ to ‘F’ which altogether contains 16 different values. A single hexadecimal digit can be represented by 4 binary digits (Athapathu, 2018, para. 1). If you are converting binary into hexadecimal, you have to split up the binary into four digit chunks. If there are leftover numbers that are less than a group of four add zeros to the left of the numbers to make it into a group of four. Then convert the groups into binary. 

This article was easier to read than the first one and I understood it right away. This article helped me refresh my memory on hexadecimal and how it is written out and how to convert it to binary. I would recommend this article to others as a quick way to learn the basics of what hexadecimal is or to help relearn what it is.

Section: Signed and Unsigned numbers

Computers use binary digits to store and process information (Athapathu, 2018, para. 1). Computer word is a unit of data with a defined bit length that a CPU can process at one go (Athapathu, 2018, para. 3). 

This image shows binary code and points to the most significant bit and the least significant bit. Because there are 32 bits, we can represent numbers from 0 to 2^32-1.  
Computer programs use negative and positive numbers. Computers use two's complement encoding to represent negative values. The most significant bit would be negative with this encoding. All negative numbers will have 1 in the most significant bit, also known as the sign bit. When the sign bit is 1 it is negative and when it is 0 it is positive. 
This screenshot is an example of how to take a binary number, do the math, and find the value of the encoded number. Zero extension is when you convert an unsigned number with w-bits to a number with more than w-bits. You add zeros to the left of the binary code. If you had a binary code that was 16 bits and you wanted it to be 32 bits, you fill the bits with zeros till you have 32. The sign extension is very confusing to me, I don't understand what you are supposed to do.

This reading wasn't too difficult for me. The sign extension part has me confused but the rest of it I understood. I would recommend this text to others because I feel like the author does a good job explaining everything except for the sign extension part. I feel like the steps are not detailed enough to really grasp the concept of what you are supposed to do.

Section: Binary Numbers and base systems as fast as possible

There are ten symbols we use for all of our numbers. With the use of two symbols, there needs to be digits that are two times greater than the digit to the right. The reason we use the base ten system is likely because we have ten fingers, which are also known as digits. In other systems that have digits higher than ten, it is standard to use letters to represent numerals that are higher than nine. 

This video was pretty easy to understand and I felt like it was good for quick information. The information in this video was good and important because it tells you the basics about the binary code and a little bit of history behind it. I would recommend this video to someone to learn the basics about binary numbers and about the other symbols that can be used like letters.

Tech Journal 1
Creating A Windows Virtual Machine
Arianna Belliveau

In this lab I had to create a new windows 10 virtual machine. I didn't run into any problems while doing this assignment. I saw all of the information about my computer, and both of the VMs I set up. There was no mistakes when I set up the Linux VM. 

Tech Journal 2
Data Types and Representations
Arianna Belliveau

In this lab I learned how to open a file in a hex editor and look at the hexadecimal symbols that make up the files. I also saw how you can see the information about what programs are used to create images or files. I ran into no problems while doing this lab.

abelliveau_ReadingJournal2

Processor Overview
The processor is what determines the power of a computer. Can also be called the CPU (central processing unit) or microprocessor. The processor has functions that include executing instructions, it performs calculations, and coordinates input and output operations. Intel, Motorola, VIA, Samsung, NVIDIA, Apple Inc., Qualcomm, and AMD are the major processor manufacturers. 
Processor Basics
There are a variety of speeds that processors come in and that speed is measured in gigahertz (GHz). A processor's register size is the number of bits processed at one time. Since processors operate on 1s and 0s, there are things called buses that move those 1s and 0s around inside and outside of the processor. There are internal and external data buses. The internal data bus is the electronic lines inside of a processor. While the external data bus connected the processor to things like keyboards or mouses. All of the calculations that a computer needs are done by a component called the arithmetic logic unit (ALU) in the processor. Pipelines are what allows multiple things to happen at once inside of a processor. 
Cache
It is a place where data is stored in a processor. Cache memory was designed to speed up the operations of a processor. If a system has more cache memory, it usually performs better. There is a cache controller which is the chip that manages the caches’ memory. 
Clocking
A clock signal is generated by the motherboard of a computer that is used to control the transfer of 1s and 0s to and from the processor. During a single clock cycle, data is sent four times.

Graphics Processing Unit (GPU)
A GPU is what gives your computer good graphics. You can buy separate GPUs if you want  better graphics on your computer. Some computers come with built in GPUs or multiple of them. 
Processor Cooling
Keeping the processor cool is very important. Some computers have built in cooling technologies like fans or the computer will turn off parts of the processor that are not being used. Things that are used to keep the processor cool are heat sink, fans, thermal paste or pad, liquid cooling, phase-change cooling, heat pipe, or passive cooling. 
Chipsets
The chips on the motherboard that work together are known as a chipset. They allow certain features on a computer. The chipset looks similar to the processor. A chipset usually goes with certain processors and it determines which memory chips a motherboard can have. 

Tech Journal 3

In this lab we were using a CPU simulator to see the steps processors take to move data. I learned how to use the move command to put values into a register and move values from one register to another. I also used comparison instructions to compare values in registers and add commands to add values in different registers to each other. I did not run into any problems with this lab.

Tech Journal 4

In this lab I saw the CPU of my computer and I tested the performance of my CPU using the website cpux.net. I did have some trouble figuring out how to properly work the website for a while but I eventually realized I was supposed to click the run CPU stress test button. I also learned what threads are in this lab. 

abelliveau_ReadingJournal3

There are two main types of memory, there is random-access or RAM and read-only memory or ROM. There are two major types of RAM—dynamic RAM and static RAM. Dynamic RAM is slower than static RAM, but it is less expensive. Most memory on a motherboard is DRAM, but SRAM can be found in the processor, in the processor housing, and sometimes on the motherboard. SRAM can also be called cache memory. Heat spreaders are used to dissipate heat away from the memory, they are usually made of aluminum or copper. 

Virtual memory is using hard drive space as RAM. It allows the operating system to run larger applications and it manages multiple applications that are loaded at the same time. A swap file is a chunk of hard drive space that applications use like RAM. There are other names for it such as page file and paging file. 

You can monitor your device's memory storage in the task manager under the performance tab. You can see what memory is in use, what is free, what is modified and what is on standby. If your operating system is having problems with the memory, it can cause errors. If this happens you should check to see how much memory your computer has left.

Flash memory is a solid state memory that holds data even if the computer is shut off. As a replacement for the BIOS chip, PCs use flash memory. Flash memory is used on smartphones, network devices, tablets, and digital cameras. 

Tech Journal 5

In this lab I used the process explorer to examine programs and their processes. I learned more about threads and I also learned about stacks. I didnt run into any problems with this lab. 

Tech Journal 6

In this lab I downloaded files and ran commands to see the contents of memory in them. Some commands to remember are vol.exe -f filename.extension pslist, vol.exe -f filename.extension imageinfo, vol.exe -f filename.extension procdump -D name/ -p PID#, vol.exe -f filename.extension hashdump, vol.exe -f filename.extension cmdline. The only problem I ran into with this lab is when I downloaded a file of my choice, I didn't know I was supposed to put it in the folder that was given to us at the start of the lab.

Reading Journal 4

Storage is stored on optical media, flash media, and magnetic media like hard drives. Data can also be stored "in the cloud", which means you can store and access data through the internet. 

Hard drives are one of the most popular devices for storing data. The drives can either be mounted inside of a computer case or attached to a USB, eSATA, IEEE 1394, or eSATAp port. Hard drives come in different sizes, for small server models and desktop computers 5.25 inch and 3.5 inch drives are used. For laptops and ultrabooks there is the 2.5 inch form factor. There is also a 1.8 inch form factor which can be used and can be found in SSDs, Ultrabooks, and ultraportable devices like MP3 players. 

SSDs are another type of storage device that used DRAM technologies instead of hard drive technologies. SSDs do not have any moving parts because they store memory on chips while hard drives store memory on spinning disks. SSDs use flash memory so they are reliable, low heat producing, quiet, fast, and long lasting. They are installed on laptops and desktops as internal and external units. SSDs are more expensive than hard drives.

Hard drive systems need a set of rules to operate. These rules are what specifies the number of heads on the drive, what commands the drive responds to, the cables used with the drive, the number of devices supported, the number of data bits transferred at one time, and more. These rules are called an interface, which is what governs communication with the hard drive. The tow major interfaces of a hard drive are integrated drive electronics (IDE) and small computer system interface (SCSI). The most common in home and office computers is IDE. SCSI is found more commonly in network servers. 

"A cluster is the smallest amount of space reserved for one file and is made up of a specific number of sectors" (Schmidt 2016). A sector is a specific section of a disk that has a specific amount of data stored on it. A cylinder is all of the disks in one hard drive.

Fault tolerance is what allows a hard drive to keep working even if there is a hardware or software failure. 


abelliveau_TechJournal7

What is the largest capacity single hard drive you can find for sale on the internet(newegg.com or amazon.com are good options)? What is the capacity? How much does it cost?

20 TB, $379.99

What is the largest capacity single SSD you can find for sale on the internet(newegg.com or amazon.com are good options)?   

30.72 TB, $4,675.00

Find and compare 2 hard drives of the same capacity from the website newegg.com that have a significant price difference.  What may be the reason for this, include one specification to back up your thoughts.

The Seagate IronWolf Pro hard drive costs $2790.99 and the Refurbished
WP Arsenal costs $179.99. They are both hard drives that have 16 TB of capacity on them. The reason the IronWolf one is more expensive is because it comes with lots of warranties for things like data recovery. 

Compare an SSD to a Hard Drive. Do a feature-to-feature comparison for at least 2 features other than size. 

Hard drives have disks inside that are written on to store data. SSDs store data on memory chips. SSDs are faster than hard drives and quieter. Hard drives are cheaper than SSDs and they have more storage capacity. 

Briefly describe the difference between SAN and NAS. Storage Area Network vs. Network-attached storage.

NAS is a single storage device while SAN is a network of multiple devices. NAS provides data storage that is file-based to devices on a network. SAN is a storage system that is in blocks. This system allows everyone on one network to access files at the same time and even access the same files at once.

Tech Journal 8

Define:

file system: it is what disks use to keep data stored 

physical disk: they are the storage device where data is stored

volume: it is a part of a disk that you interact with to access data 

partition: it is a section of the disk with a specific set of data written on it

Reading Journal 5

Computer-aided design (CAD) and computer-aided manufacturing (CAM) systems are used by engineers in manufacturing plants to create things, and graphic design personnel use a similar type of system. Studio/video editing workstations are used to manipulate sounds or video. These systems require a lot of RAM and hard drive space. There are two things a virtualization workstation can be, a workstation with at least one operating system in its own virtual machine, separate from the host system. Or its a workstation that uses hardware and software virtualization techniques to give an end user a controlled workstation environment. "A thin client workstation is a desktop or laptop that has a display, mouse, keyboard, and network connectivity and runs applications from a server" (Schmidt 2016). These are less expensive than a normal workstation. Storage on these is usually cloud-based or on remote storge media. The most common type of desktop or laptop in the work environment is a thick client computer. "A home server computer is used to store data, function as a web server, print server, or file server, control media streaming, be accessible from outside the home, control devices, and manage backups of other computers" (Schmidt 2016). "The motherboard, chipset, and CPU are all directly related to one another and should be designed in conjunction with one another" (Schmidt 2016). "When selecting a power supply, it is all about the size (form factor), total wattage for specific voltage levels, number of connectors, and power efficiency" (Schmidt 2016). "The storage subsystem consists of magnetic or flash technologies for internal or external hard drives, flash storage (including SSDs), or optical drives." (Schmidt 2016). 

Tech Journal 9

In this lab I used the website pcpartpicker.com to create different pc's that would support different applications and saw what the price of these pc's would be. I did not run in to any issues during this lab.

Tech Journal 10
In this lab I used a bunch of different commands to run different tools that windows has. The tools I ran were psinfo, pslist, pslist > %userprofile%\desktop\processes.txt, du /?, du “c:\Program Files\*”, du -v “c:\Program Files\*”, hex2dec, diskext, and contig. 

Tech Journal 11
Explain how someone might use the Task Scheduler maliciously. 
You could schedule a malware to start at a certain time without anyone knowing about it.

How might the Event Viewer be useful when investigating a security incident?
It can show if there are any warnings or critical problems going on with the security on your device(s).

Tech Journal 12
In this lab I used the performance monitor to see how windows can monitor disk and process I/0. I added counters to the performance monitor to look at the percent processor time and the average disk/bytes read. I also got a performance report for my entire system that showed me everything that is happening within my computer and all of the equipment in it.

Reading Journal 6

Between the OSI and TCP/IP Model, which one seems more useful for describing networks? 
Because there are less layers in the TCP/IP Model, it makes it easier to follow and remember the steps.
Suppose a colleague came to you and said that they could not connect to a website. How might you use some or all of the network tools from this chapter to diagnose the problem?
You can check to see if the website is down, you can restart your router, you can try to access the website from a different device to see if ti is just your device that isnt working or other devices.
How would you classify Champlain's network (for example, is it a PAN, LAN, or WAN)?
I believe Champlain's network is a MAN type. I think it is this type because our campus has multiple buildings that are all connected to each other.

Tech Journal 13

In this lab I used Linux to install tools that allowed me to check various information related to I/0. The commands used to install each tool were sudo apt install htop iotop, sudo apt install sysstat -y, sudo apt install ioping, and sudo apt install sysbench. The iotop command allows you to see if a system is struggling with disk throughput. It is a common way for a system administrator to troubleshoot performance on a server because you can see which users are impacting I/0 performance and by how much. The command iostat shows you a CPU report and a device utilization report. The output of this command can help administrators determine how much time the system has spent idle or waiting. The command ioping -c 12 . tests the hard drive I/0 performance from the current directory. "." tells it to use the current directory, the 12 tells it 12 times using the "-c" count switch. This can be helpful when troubleshooting system performance because it shows you how the hard drive is currently doing which allows you to see if it is properly working. The command sysbench --test=memory --memory-block-size=1M --memory-total-size=10G run tests the memory and latency of the RAM on a computer. 


Tech Journal 14

In this lab I used commands in the command prompt to see things about my computer and the network its on. The commands I used were ping, tracert, ipconfig /all, getmac, hostname, netstat, netstat -s -p tcp -f, netstat -e -t 5. The ping command allows me to see IP addresses. Tracert allows me to trace the route of network traffic between devices. getmac showed me my computers mac address. hostname shows me the name of my computer. ipconfig /all shows me all of the network configurations my computer has. netstat shows me different statistics of my computers network.

Tech Journal 15

In this lab I learned how to use commands and scripts in Microsoft PowerShell. The command "Get-Command" shows you all of the commands available on your system. "Get-Filehash" followed by the path to a file gets you the SHA256 hash of that file. "test-path" shows you if all of the elements of a file path work. You can make scripts in the notepad, in this lab I made a script that said "get-date", and saved it as getdate.ps1. The ps1 is the extension for PowerShell scripts. You run the script the same way you run the other commands. i also learned how to create a script for scraping a webpage for data.
 
![7](https://user-images.githubusercontent.com/122931092/228345035-d7f31f3d-9de5-4d98-ad12-eddddc3f24f1.PNG)

This picture shows the lines that I put into a note file to create a script that would scrape google.com. the file name was "scrape.ps1". 

![8](https://user-images.githubusercontent.com/122931092/228345509-108f9364-e891-4e89-8fa2-697632d3f10e.PNG)

In this picture is the script to be able to scrape any website that will let you scrape it.

Reading Journal 7

Operating system (OS)- “software that coordinates the interaction between hardware and any software applications, as well as the interaction between a user and the computer.” (Schmidt 2016). Command prompts are where you can use commands specific to an OS to do different things. Sometimes you need to be an administrator to run certain commands. You can run it as administrator by right clicking the command prompt icon and selecting run as administrator. When a computer boots, each hardware device is assigned a drive letter. These letters are important because they are used by a command prompt to see what drive you want to run the commands through. Commands are not capitalization sensitive, but they must be typed in a specific way for them to work. The starting point for all directories is called the root directory, from here you can create and access all other directories. Files are kept in directories and there can be an infinite amount of files in a directory.

Tech Journal 16

In this lab I used kali to learn about scripting. I ran different scripts that executed different things. I ran a script that said hello to me when I typed in my name and a script that showed me the forecast for the next few days. 

#!/bin/bash

echo -e "Please enter your name: "
read name
echo "Nice to meet you $name"

This script is the script that said hello to me. It is a bash script, all bash scripts are saved with .sh file extensions. You also need to go the the permissions of the file to allow it to run. to do this you right click the file, go to properties, go to permissions, and then check the box at the bottom. I also ran a python script which showed me my name in pig Latin. Scripts that are python are saved with .py file extensions. Since python is not the default I had to type python3 before the path to the script.

Tech Journal 17

In this lab I used Linux to compile and run a text editor called vim. The first command I used was to check to see if I needed any updates 'sudo apt update'. The next command was to install git, which allows users to download and post source code 'sudo apt install git'. I then used git to copy the source code of github.com with the command 'git clone https://github.com/vim/vim'. After its cloned I used the command 'cd vim' to go to the source code folder. then I used the command 'ls' to list the contents of the folder. Then I used the command 'sudo apt install build-essential' to turn the source code into an executable program. Then I used the command './configure' to check to see if there are any updates that are needed. It said there was an error and that there was no terminal library so I used the command 'sudo apt-get install libncurses-dev' which installs 'ncurses' which will seek out the missing components online and download and install them. After that I typed './configure' again to check to see if there was still things missing. There was nothing missing. Then I ran the command 'make' to compile all of the source code to make binaries. Then I used the command 'sudo make install' which installs the binaries and configuration files to their appropriate places. After that I used the command 'vim' to run vim and it worked.

Reading Journal 8

Security Policy: "One or more documents that provide rules and guidelines related to computer and network security" (Schmidt 2016). A lot of corporate security polices are implemented by user profiles. Mandatory requirements such as password length and frequency of password changes are dictated and enforced within each profile. Things like keycards, door readers and software to control and monitor systems physical security that are used by companies to protect devices and information. There things that can be used to get rid of things like important documents that needed to be printed out. Shredders are a good way to get ride of documents but are not the most ideal option for a company because the pieces of a shredded document can be put back together. There is multifactor authentication which is more secure than a password. There is biometrics which are more secure than most systems because you need the person to be present to access whatever information is locked within that system. It is also very specific because its usually things like fingers prints which are unique or facial recognition. 
There are many types of security threats and vulnerabilities. There is malware which is software code that is made to damage computer systems. You can avoid malware attacks by using an antivirus application. Other security threats are social engineering which is a technique used to trick people into giving away information. There is phishing which is a type of social engineering that usually comes from and email that looks like its sent from a legitimate company or source. There are also security attacks which can happen many different ways. Some of the different types of attacks are backdoor, brute force, DoS, and man-in-the-middle. 
"Permissions control what can or cannot be done to files, folders, and devices from an= remote connection" (Schmidt 2016). The users who can set permissions on folders are network administrators and end users. In windows there are two different types of permissions that can be set, share permissions and NTFS permissions. Share permissions only apply to folders shared over a network, it manages the access to the folders. NTFS permissions are used to manage access to data kept in NTFS file systems.
Backups are important because it keeps your data stored so you cant lose it. CDs, DVDs, BDs, thumb drives, external hard drives and cloud storage are all methods used to back up data today. There are full backups, incremental backups, and differential backups. Full backups back up all selected files and sets the archive bit to off, backups use the file archive bit. Incremental backups buck up files that have changed since the last backup. Differential backups back up files that changed since the last full backup. 

Tech Journal 18

In this lab I had to create a password that was strong enough that it could not be cracked by a program in kali Linux called zip2john. The command was zip2john ‘zip file name’ > hashfile.txt. I also had to use a zip file that could be cracked to get a password using the same command. Using john -show hashfile.txt you can see the password again if you close out of it.