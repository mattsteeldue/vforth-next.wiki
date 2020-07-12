# Next Forth features

This is a FIG-Forth implementation for Z80 with Next Extension. It is greatly influenced by Oasis's White Lightning, but the  ``BLOCK`` facility is from my own work.

## AUTOEXEC 
At the very first startup, the word  ``AUTOEXEC`` is invoked that in turn does a ``1 LOAD`` Forth sequence execution. This eventually loads some useful screens such as Line-Editor (10), Case-Of structure (17) and the Debugger (20). You are allowed to modify the content of block 1 to do whatever you wish

## BLOCK facility
In this implementation the  disk-access  __R/W__  word uses three NEXTZXOS API, namely DOS_SET_POSITION ($0136), DOS_READ ($0112) and DOS_WRITE ($0115). All read-write BLOCK's operations involve _the_ file attached on stream 4 via standard  NextBASIC OPEN#4 / CLOSE#4 commands. Also, it seems that #4 must be the _first OPEN#_ stream other than the Next system's ones. This is a legacy dependency I plan to remove some day. 

## LOAD from large source file
Large source file can be ``OPEN#`` from Basic and made available to ``LOAD`` from within Forth System, but using the _negative_ steram number. E.g. you can give   ``OPEN # 12,"src/chomp.f"   `` from BASIC an then use such file as a code-source giving   ``-12 LOAD `` . Everything loaded in such way is also echoed to video via normal  ``EMIT``.



