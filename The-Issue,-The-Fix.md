## **Welcome to the Hackintosh-Boot-Error wiki!**

The most common mistake anyone can make while playing around with their hackintosh is editing the 'congif.plist' file without making a backup of it first.

It is very easy to break your machine by editing something in the file without knowledge of the outcome. I will post an easy solution to those who DO HAVE a backup of the config file. For those without the backup there is not a single solution that can help. A fix will require lots of google searches and lots of tries. 

**Here is the easiest solution to restoring your config file without booting into your mac drive(because that's most likely impossible right now).**

1. Everyone with a hackintosh surely has another OS on the same computer. Most commonly, Windows. For educational purposes I will use Windows 8/8.1 as it is most common.
2. Boot into your windows OS.
3. Run cmd as an administrator, and type in the following after step 4.
4. Follow these instructions if you have 2 Drives, one for Mac one for Windows, if on 1 drive skip to step:

* 'diskpart'
* 'list disk'
* 'select disk 0' (if not 0, choose disk # that corresponds to whichever hard drive mac is on, so maybe 1)
* 'list partition'
* 'select partition 1' (again if EFI partition, which is usually not the largest in size, is part 2 or 3, replace 1 with whichever number that represents the EFI partition'
* 'assign letter=b'
* exit
* taskkill /im explorer.exe /f
* explorer.exe

5. Now that you have mounted the EFI Partition

