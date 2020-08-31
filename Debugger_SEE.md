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

    Nfa: 7159 84 
    Lfa: 715E COUNT 
    Cfa: 7160 6BB6
    OVER + SWAP (?DO) 12 I C@ EMIT (LOOP) -8 


The first line shows TYPE’s NFA (7159h in this case) followed by 84h, the counter byte, that indicates a 4-bytes length word name. The second line is TYPE’s LFA (715Eh) where is a pointer to COUNT’s NFA, that is the previous word defined in the dictionary. The third line is TYPE’s CFA: this is a pointer to the ;CODE machine code of : that it’s the entry-point of every “co-lon-definition”. The fourth line represents the PFA and is somehow the _de-compilation_ of the above definition.

Another example: the word NIP isn’t a colon-definition, instead it is coded directly in machine-code using the ASSEMBLER vocabulary available on Screens 100-160,  as follow:

    CODE nip  ( n1 n2 -- n2 )  \ Drop the second element on the stack.
            POP      HL| 
            EX(SP)HL 
            Next 
        C; 


and if you give

	SEE NIP
it will print 

    Nfa: 69DE 83 
    Lfa: 69E2 DROP 
    Cfa: 69E4 69E6 
    69E6 E1E3C334 64845455 acC4d TU 
    69EE 43CBDE69 F469E1D1 CK^itiaQ 
    ... 


In this case, since NIP is not a colon-definition, the PFA part is just a DUMP call you can stop at any time using [BREAK].
Again, the first line shows NIP’s CFA (69DEh in this case) followed by 83h, the counter byte, that indicates a 3-bytes length word name. The second line is NIP’s LFA (69E4h) that is a pointer to DROP’s NFA, that is the previous word defined in the dictionary. The third line is NIP’s CFA that points to the following cell address 69E6h, that is NIP’s PFA where the small piece of machine-code lies. We should be able to see *E1* for _POP HL_, *E3* for _EX (SP),HL_ and C3 for JP to _Next inner interpreter_ address 6434h. 

The following bytes 84 45 55 are the beginning of the next word in dictionary (TUCK in this case).

