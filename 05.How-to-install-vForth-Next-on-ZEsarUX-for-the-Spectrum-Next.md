# Introduction

You need to add the vForth to the SD card image used by ZEsarUX to run the Spectrum Next. ZEsarUX has an mmc file included in the application called “tbblue.mmc”. But we will create a new file for the Spectrum Next.

https://github.com/chernandezba/zesarux

https://github.com/mattsteeldue/vforth-next

# Start

The "tbblue.mmc" file is a disk image. On the Mac you can change the extension of the file name from .mmc to .iso and the Mac can mount this disk image. However this image does not have enough space to include the vForth folder without either expanding the image or using a new image. 

We therefore will download a bigger image and configure ZEsarUX to use this.

These note are based loosely on https://github.com/mattsteeldue/vforth-next/wiki/00.Home

Latest download for vForth is here: https://github.com/mattsteeldue/vforth-next/tree/master/download - Download the zip, and extract it to a local folder.

Download a new ZEsarUX (if you haven’t already) from here: https://github.com/chernandezba/zesarux/releases 

Download a new SD Card image. It’s possible to do this from https://zxspectrumnext.online/ … I suggest selecting the 128Mb image - that should be plenty of space. This should be tbbluemmc-128mb.zip. You can also get images https://www.specnext.com/latestdistro/ - but these need a bit of work to get going. 

# Update Directory

You should end up with a directory called tbbluemmc-128mb … and inside that should be a file called tbblue-128M.mmc. On a Mac I’m going rename this to `tbblue-128M.img` so that it will mount when double clicked. On Windows you can also mount it by right clicking with Open with Windows Explorer. On Linux you can use the `mount` - or even convince the GUI to mount it in a similar way to Windows and Mac.

We then copy the from zip file contents to SD image:

1. the whole "vForth" directory to C:/tools/vForth, and 
2. the dot command in C:/dot

After doing this you need to eject/unmount the image from the host operating system.


# Use SD/MMC Card in the Emulator

To get to the SD card / MMC settings and select a new MMC file. In my case this is `tbblue-128M.img`. The MMC menu is inside the menu system under -> **Storage** -> **MMC** and is the top menu item in that menu.

_NOTE:_ In ZEsarUX if you don’t name the img file extension `.mmc` then it won't appear in the File Browser (unless you change the filter to show all files). Use all file# ## #  to select a file with the `.img` extension.

# Run vForth

Forth System is loaded and activated by the Basic program C:/tools/vForth/forth17_loader.bas or via dot command `.vforth`.

* Using the browser: Navigate to C:/TOOLS/VFORTH and select “Forth17_loader.bas”. 

* Using dot comment: After this and restarting ZEsarUX then you should be able to launch vforth by typing .vforth in the “Command Line” of Spectrum Next. **NOTICE**: This feature is still under development, and at the time of writing causes a reset of the Next under ZEsarUX. 

