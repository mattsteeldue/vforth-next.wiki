I am very fond of ZX Spectrum and Forth which is one of the first programming languages I used on it.

On April 27th 2020, I received my  ZX Spectrum Next  (Accelerated)  and immediately tried to port a Forth system to the Next environment. The purpose was to make Screens / BLOCKs system available using ZxNextOS APIs. Having done it in the past for ZX Microdrive and MGT Disciple floppy diskette  I really thought it was worth give a try on ZxNextOs.

Well, I did it, but all this come from 30 years ago, when in Spring 1990 I had the chance to work for a couple of months on a Sinclair ZX Spectrum 48K equipped with a Microdrive. Among the other things, I succeeded to disassemble an reassemble the machine code of a Forth for Spectrum (the famous White Lightning of the Oasis Software). I recently gave a Google search on my name and "forth" and with surprise I found [Marcos Cruz](http://programandala.net/en.program.afera.source.1.html) wrote the following reply at [The Sinclair QL Forum]( https://qlforum.co.uk/viewtopic.php?t=1426) "_Matteo Vitturi, author of vForth for ZX Spectrum, disassembled White Lightning many years ago, by hand! I asked him to publish the manuscript and he kindly accepted to scan the old papers_".

My purpose was to make effective the use of the Microdrive within the Forth environment. The result was satisfying, but due to the fragility of the Spectrum keyboard, I had to shelve everything. Later, in the 1992, G.A. Lunter developed his Spectrum Emulator but only in the 1996 with the release 3.05 that supported the Microdrive, I was able to revive that old Forth. 

For the very first code of this Forth I used GENS-3 directly on the real machine. Later I had to use those emulators which supported Microdrives. I had the chance, every so often, to review and improve this Forth version, without publishing on the site [...], that is the web site I kept online for some years. I had to leave it behind because I lost any grant due to the migration from geocities.com to its current location.

The microdrive cartridge offered a way to keep at hand some library utilities so the Forth core was kept small, under 8K or so.

During White Lightning disclosure I realized that the code was much more 8080 oriented than Z80 oriented, in that I noticed the lack of use of Z80 peculiar instructions (CB or FD prefix) in case it would have fitted better.

The porting phase was to rewrite from paper inside the ZX Spectrum using GENS-3 assembler, adding and testing the source as soon as possible still using Basic and small assembler routines.

This phase was very slow and tedious, but once I coded enough Forth words I was able to continue faster. Sadly enough the _compact-cassettes_ I thought contain the Assembler source code were inadvertently overvritten... and the original source code lost. So this Forth is still now capable of great run but has no real source code. I already did a recovery effort in Summer 2000, but I was not yet satisfied of the results.

Many years later I ported to MGT DISCiPLE disk system within the same emulator. I also integrated 64 columns display stystem. All this work produced some [versions](PreviousVersions).

The last porting, still working in progress, is to the new __Sinclair ZX Spectrum Next__.