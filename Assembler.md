# Forth ASSEMBLER vocabulary

Zilog Z80 also Z80N  ( Next extensions are available )

[Assembler reference page](Assembler-reference)

This is a tentative Z80 adaptation of Albert van der Horst's work available 
at  <https://github.com/albertvanderhorst/ciasdis>.
In particular I carefully studied the two Forth sources  as80.frt  and   asgen.frt  to get some clue to port his work to be effective within a "vintage" Sinclair ZX Spectrum system with a ZX-Microdrive.
As far I can see, I used an older version than these above.
You can recognize  asgen.frt   in screens between 100 and 119 and   as80.frt   in screens from 120.

The TASK involved here to modify Albert's 8080 assembler to be a Z80 assembler: my first aim was to build simply the assembler so I ignored the dis-assembler part and to reduce the overall size I also omit wide part of it.

Below, there is the edited dump of Microdrive blocks 100-170 where i keep the source of Z80 ASSEMBLER VOCABULARY.

First, I had to introduce some new _xFAMILY,_ creative words 
   * CBFAMILY,  for CB prefixed  opcodes (shift, rotation and bit manipulation)
   * EDFAMILY,  for ED prefixed  
   * DDFAMILY,  for IX index register specialized opcodes
   * FDFAMILY,  for IY index register specialized opcodes

Then, I modified the _COMMAER_s names to be
   * N,         for immediate single byte value
   * NN,        for immediate word value
   * AA,        for memory address value
   * P,         for port address value (16 bits)
   * D,         for displacement in relative jump JR.


Next, I renamed some single byte op-code to have a better _near-Z80_ notation.
To avoid some Forth-Assembler name clash, I preferred to use some peculiar notation for some op-codes,  for example   EXAFAF      EX(SP)HL     EXDEHL   instead of    EX AF, AF'  EX (SP),HL   EX DE,HL

Also, I preferred to explicitly say A for all arithmetic/logic opcodes, 
e.g.  ANDA r|  instead of  AND r  and so on.
IX and IY index-register caused the most trouble because they add both a
prefix and (often) a displacement and because they can be
used in conjunction with CB prefix. In this case I use some custom
late-compilation words to fix everything but then relaxing some of the syntax
check that the Albert's core provided.

Z80N extensions are all ED-prefixed, so I followed the same path
introducing two new _COMMAER_s to enforce a better syntax check.

    V,         used by NEXTREG 
    LH,        used by PUSHN to compile a big-endian argument
