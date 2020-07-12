# Next Forth features

This is a FIG-Forth implementation for Z80 with Next Extension. It is greatly influenced by Oasis's White Lightning, but the BLOCKs feature is totally mine.

## AUTOEXEC 
At the very first startup, the word AUTOEXEC is invoked. This in turn does a __1 LOAD__ Forth sequence execution. This eventually loads some useful screens such as Line-Editor, Case-Of structure and the Debugger. You are allowed to modify the content of block 1 to do whatever 

## BLOCK facility
In this implementation the  disk-access  __R/W__  word uses three NEXTZXOS API, namely DOS_SET_POSITION ($0136), DOS_READ ($0112) and DOS_WRITE ($0115). All read-write BLOCK's operations involve _the_ file attached on stream 4 via standard  NextBASIC OPEN#4 / CLOSE#4 commands. This is a legacy dependency I plan to remove some day.

## LOAD from large source file
Large source file can be OPEN# from Basic and made available to LOAD from within Forth System, but using the _negative_ steram number. E.g. you can give  
    ``OPEN # 12,"src/chomp.f"   ``
from BASIC an then use such file as a code-source giving
    ``-12 LOAD ``


