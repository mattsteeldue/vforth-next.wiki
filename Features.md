# Main Features

This is a FIG-Forth implementation for Z80 with Next Extension. 
The core is built by compiling a single Forth source-file producing a less than 8K Bytes length binary. For historical reasons, this Forth is greatly influenced by Oasis's White Lightning, but many parts come from ideas I read in in ad old book "_Forth: An Application Approach_ - D.Toppen - __1985 - McGraw-Hill__" (Italian translation "_Il Forth in pratica_ - D.Toppen - __1985 - McGraw-Hill__" ). Credits and thanks also must go to Marcos Cruz (programandala.net) the first person who appreciated my ZX-Microdrive version of this Forth 

Also credits to Marcos Cruz's "Solo Forth" who gave me the idea of using IX register as NEXT address.

## Screen / BLOCK facility
The  __BLOCK__ disk access is completely my own work. In this implementation the disk-access  ``R/W``  word uses three NEXTZXOS API, namely DOS_SET_POSITION ($0136), DOS_READ ($0112) and DOS_WRITE ($0115). All read'n'write BLOCK operations involve _the file_ attached on stream # 4 via standard Basic (NextBASIC) OPEN#4 / CLOSE#4 statement. Also, it seems that this must be the _first OPEN#_ stream (other than the Next system's ones). This is a dependency I plan to remove some day. 

This release comes with a 16 MBytes file that is the straight concatenation of all Screens/BLOCKS. Despite of ZX-Microdrive version's legacy, each **Screen** is now 1024 Bytes in length; also the first 400 Screens or so are _almost completely_ used by utilities and library-tools I collected or coded in these years; most of them are described in these pages. 

In this implementation, a __Screen__ is formed by two __BLOCKs__: A Screen can be LOADed by ``LOAD`` using a _positive integer number_ to refer to the Screen and at any time, you can ``LOAD`` any part of that library and you can modify or improve it using the Line-Editor shown here below.

Also, this implementation provides seven BUFFERs where Screen's BLOCKs can be edited using [Line Editor Facility](LineEditor).


## AUTOEXEC facility
At the very first ``COLD`` startup, the word  ``AUTOEXEC`` is invoked and that in turn does a ``1 LOAD`` execution. In this implementation, it eventually loads some useful utilities such as the __Line-Editor__ (``10 LOAD``), the __Case-Of structure__ (``17 LOAD``) and the __Debugger__ (``20 LOAD``). You are also allowed to modify the content of Screen# 1.

Once the first ``AUTOEXEC`` is executed it won't be executed again in the subsequent ``COLD`` or ``WARM`` start. But, you can execute it giving directly ``AUTOEXEC``. 


## LOAD from large source file
Large source file can be ``OPEN#`` from Basic and made available to ``LOAD`` from within the Forth System using the _negative_ stream number instead of a positive . E.g. you can give   ``OPEN # 12,"src/chomp.f"   `` from BASIC an then use such file as a code-source loading the block "minus 12" i.e. ``-12 LOAD `` . For debugging purposes, the code LOADed this way is also echoed to video via normal  ``EMIT``, so this kind of LOADing is slower than Screen LOADing. Future enhancement should show only the erroneous line of code, the same way  ``WHERE`` works now while LOADing normal Screens.


## Output can be collected to file
A standard  ``OPEN #13,"o>output.txt"``  is performed from Basic before entering Forth environment. It is possible to redirect any emitted output to "output.txt" file by selecting stream # 13. See Screen #252 for an example.


## Line-Editor
Screens# 10-15 provide a tiny _Line Oriented Editor_ that can be used modify any Screen once you made it the _Current Screen_ using the  ``LIST`` word. For example, you can give ``1000 LIST`` to display the content of Screen# 1000. The Line-Editor itself is formed by a group of half-a-dozen words. See the dedicated Wiki-page for details.


## Debugger
Screens 20-25 provide the simple debug word  ``SEE`` to inspect a word: if the word is a _colon definition_ SEE shows its peculiar addresses followed by the words used to define it. If the word is a _primitive_, i.e. a word define directly in Assembler, then a DUMP of the first 64 bytes is displayed. See the dedicated Wiki-page for details.


## Assembler vocabulary facility
Screens 100-162 provide a quite complete __Z80-Assembler__ with __Z80N extensions__. It uses a peculiar post-fix notation close enough to the real Z80 Assembly you usually are familiar with. I used this ``ASSEMBLER`` to __rebuild__ this Forth system since years. 
Lately, I also added the __[Z80-Next extension](Assembler-reference)__ opcodes at Screen# 160.
See the [dedicated Assembler Wiki-page](Assembler)  for details.


## MMU memory management unit
This implementation provides a first experimental way to use the top 8K RAM bank at address E000-FFFF (MMU7) as a _heap memory_ access facility. There are some screens still working in progress that provide the words that introduce the concept of _FAR address_ to automatically switch to the right bank and calculate the right offset from E000 onward. See Screen# 80-85.







