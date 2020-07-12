# Next Forth features

This is a FIG-Forth implementation for Z80 with Next Extension. It is greatly influenced by Oasis's White Lightning, but the  ``BLOCK`` facility is from my own work. Many parts come from ideas I read from "Il Forth in pratica - D.Toppen - 1985 - McGraw-Hill" ("Forth: An Application Approach - D.Toppen - 1985"). Credits and thanks also must go to Marcos Cruz (programandala.net).


## Small core
The Forth core is less than 8K Bytes in length: you can give ``HERE 0 +ORIGIN - .`` to verify it. The built in __BLOCK facility__ provides access to a library you can use for your development.  At any moment, you can ``LOAD`` any part of that library and you can modify or improve it.


## AUTOEXEC facility
At the very first COLD startup, the word  ``AUTOEXEC`` is invoked and that in turn does a ``1 LOAD`` Forth execution. In this implementation, it eventually loads some useful utilities as __Line-Editor__ (10), __Case-Of structure__ (17) and the __Debugger__ (20). You are allowed to modify the content of block 1 to do whatever you wish


## BLOCK facility
In this implementation the  disk-access  __R/W__  word uses three NEXTZXOS API, namely DOS_SET_POSITION ($0136), DOS_READ ($0112) and DOS_WRITE ($0115). All read-write BLOCK's operations involve _the_ file attached on stream 4 via standard  NextBASIC OPEN#4 / CLOSE#4 commands. Also, it seems that #4 must be the _first OPEN#_ stream other than the Next system's ones. This is a legacy dependency I plan to remove some day. 
Anyway, this release comes with a file that keeps all blocks within a single large (16 MBytes) text/binary file: It simply is the straight concatenation of all available Screens/Blocks.
For historic reasons the first 254 blocks are already almost completely used by utilities and library tools I coded in many years and that are mostly described in this pace.


## LOAD from large source file
Large source file can be ``OPEN#`` from Basic and made available to ``LOAD`` from within Forth System, but using the _negative_ steram number. E.g. you can give   ``OPEN # 12,"src/chomp.f"   `` from BASIC an then use such file as a code-source loading the block "minus 12" i.e. ``-12 LOAD `` . Everything loaded in such way is also echoed to video via normal  ``EMIT``, so this kind of LOADing is slower than Screen/Block LOADing.


## Line-Editor
Screens/Blocks 10-15 provide a tiny _line oriented editor_ that can be used to explore and modify any BLOCK once you made it the _current one_ using the  ``LIST`` command. For example, you can give ``1000 LIST`` to show at video the content of Block/Screen# 1000. The line-editor itself is formed by a group of half-a-dozen words. See the dedicated Wiki-page for details.


## Debugger
Screens/Blocks 20-25 provide the simple debug word  ``SEE`` to inspect a word: if the word is a _colon definition_ SEE shows its peculiar addresses followed by the words used to define it. If the word is a _primitive_, i.e. a word define directly in Assembler, then a DUMP of the first 64 bytes is displayed. See the dedicated Wiki-page for details.


## Assembler vocabulary facility
Screens/Blocks 100-162 provide a complete __Z80N-Assembler__ that uses a peculiar post-fix notation close enough to the real Z80 Assembly you usually are familiar with.
I used it to __build and rebuild__ this Forth system for years. 
Lately, I also added the [Z80-Next extension opcodes](Assembler-reference).
See the [dedicated Assembler Wiki-page](Assembler)  for details.


## MMU memory management unit
This implementation provides a way to use the 8K RAM bank at address E000-FFFF (MMU7) as a _heap memory_ access facility. There are some screens still working in progress that provide the words that introduce the concept of _FAR address_ to automatically switch to the right bank and calculate the right offset from E000 onward.





