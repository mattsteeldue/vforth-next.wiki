# SEE debug word

Used in the form
			``SEE cccc`` 

it will print how the word cccc is defined along with NFA, CFA, PFA data. If cccc is a “colon-definition” the result will show a simplified de-compilation of it.

For example, the word  TYPE is a “colon-definition” and is defined as follow:


    : type   ( a n -- ) \ Send to current output channel n characters starting at address a. 
        over + swap 
        ?Do 
            i c@ emit 
        Loop 
    ; 


If you give

	SEE TYPE

it will print 

    Nfa: E74A 84
    Lfa: E74F 740 LEAVE
    Cfa: 6F72 6A2C
    BOUNDS (?DO) 12 I C@ EMIT (LOOP) -8 EXIT ok

The first line shows TYPE Name Field Address ($E74A) followed by $84 that is the counter byte of a 4-bytes length
name. The counter byte always has the most significant bit set, that is $80 added to $04 giving $84.
The second line is the Link Field Address ($E74F) which holds a heap-pointer $0740 to LEAVE’s NFA that in this case
happens to be the previous definition in the dictionary.
You will notice these two fields (NFA and LFA) are stored above address $E000 (i.e. MMU7) and they are effectively stored
in one of the extended 8K-RAM pages.
The third line is the Code Field Address ($6F72) that contains the actual machine code to be run which in this case is a
“CALL” to the ENTER routine of every colon-definition, located at $6A2C.

Another example: the word NIP isn’t a colon-definition, instead it is coded directly in machine-code using the ASSEMBLER vocabulary available on Screens 100-160,  as follow:

    CODE nip  ( n1 n2 -- n2 )  \ Drop the second element on the stack.
            POP      HL| 
            EX(SP)HL 
            Next 
        C; 


and if you give

	SEE NIP
it will print 

    Nfa: E2F7 83
    Lfa: E283 276 DROP
    Cfa: 6915 DDE3
    6915 E1 E3 DD E9 8E 02 E1 F1 ac]i aq 


In this case, since NIP is a low-level definition, the PFA part is shown as a hexadecimal DUMP that is it has no PFA part,
but it's the real machine-code routine.
Again, the first line shows NIP’s NFA ($E2F7 in this case) and $83, the counter byte, that indicates a 3-bytes length defi-
nition name.
The second line is NIP’s LFA ($E283) that contains a heap-pointer 0276 to DROP’s NFA, that is the previous definition
in dictionary.
The third line is NIP’s CFA ($6915) which content contains the machine-code routine itself.
Examining the subsequent DUMP you should be able to locate E1 for POP HL, E3 for EX(SP),HL and DD E9 for
JP(IX) to the inner interpreter address that is compiled by Next Assembler definition.
The bytes that follows – 8E 02 E1 F1 – are the beginning of the subsequent definition compiled in dictionary (TUCK in
this case).


Another example is the definition IF a colon-definition that compiles a conditional branching in the program flow,
defined as follows:

    : IF ( -- a 2 ) \ compile-time
    COMPILE 0BRANCH
    HERE 0 , 2
    ;
    IMMEDIATE

with the following output:

    Nfa: EBF5 C2
    Lfa: EBF8 BEC BACK
    Cfa: 7FEE 6A2C
    COMPILE 0BRANCH HERE 0 , 2 EXIT ok

In this case, since IF is an IMMEDIATE definition, the NFA length-byte is $C2 instead $82.

