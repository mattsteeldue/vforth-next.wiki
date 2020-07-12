# Next Forth features

This is a FIG-Forth implementation for Z80 with Next Extension. It is greatly influenced by Oasis's White Lightning, but the BLOCKs feature is totally mine.

# AUTOEXEC
At the very first startup, the word AUTOEXEC is invoked. This in turn does a __1 LOAD__ Forth sequence execution. This eventually loads some useful screens such as Line-Editor, Case-Of structure and the Debugger. You are allowed to modify the content of block 1 to do whatever 

# BLOCKs
In this implementation the  disk-access  __R/W__  word uses three NEXTZXOS API, namely DOS_SET_POSITION ($0136), DOS_READ ($0112) and DOS_WRITE ($0115). All read-write BLOCK's operation involved the file attached on stream 4 via standard  NextBASIC OPEN#4 / CLOSE#4 commands.
