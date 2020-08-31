# SEE debug word

Used in the form
			``SEE cccc`` 

it will print how the word cccc is defined along with NFA, CFA, PFA data. If cccc is a “colon-definition” the result will show a simplified de-compilation of it.

For example, the word  TYPE is a “colon-definition” and is defined as follow:

``
: type   ( a n -- ) <br>
    over + swap <br>
    ?Do <br>
        i c@ emit <br>
    Loop <br>
; <br>
``

If you give

	``SEE TYPE``

it will print 
``
Nfa: 7153 84 <br>
Lfa: 7158 COUNT <br>
Cfa: 715A 6BB0 <br>
OVER + SWAP (?DO) 12 I C@ EMIT (LOOP) -8 <br> 
``

The first line shows TYPE’s CFA (7153h in this case) followed by 84h, the counter byte, that indicates a 4-bytes length word name. The second line is TYPE’s LFA (7158h) that is a pointer to COUNT’s NFA, that is the previous word defined in the dic-tionary. The third line is TYPE’s CFA: this is a pointer to the ;CODE machine code of : that it’s the entry-point of every “co-lon-definition”. The fourth line represents the PFA and is somehow the “decompilation” of the above definition.
Another example the word CODE isn’t a colon-definition, instead it is coded directly in machine-code using the ASSEMBLER vocabulary available on Screens 100-160,  as follow:

``
CODE nip  ( n1 n2 -- n2 ) <br>
        POP     HL| <br>
        EX(SP)HL <br>
        Next <br>
        C; <br>
``

and if you give

	``SEE NIP`` 
it will print 

``
Nfa: 69D8 83 <br>
Lfa: 69DC DROP <br>
Cfa: 69DE 69E0 <br>
69E0 E1E3C334 64845455 acC4d TU <br>
69E8 43CBD869 EE69E1D1 CKXiniaQ <br>
... <br>
``

In this case, since NIP is not a colon-definition, the PFA part is just a DUMP call you can BREAK at any time.
Again, the first line shows NIP’s CFA (69D8h in this case) followed by 83h, the counter byte, that indicates a 3-bytes length word name. The second line is NIP’s LFA (69DCh) that is a pointer to DROP’s NFA, that is the previous word defined in the dictionary. The third line is NIP’s CFA that points to the following cell address 69E0h, that is NIP’s PFA where the small piece of machine-code lies. We should be able to see E1 for POP HL, E3 for EX (SP),HL and C3 for JP to “Next” inner inter-preter address 6434h. 

The following bytes 84 45 55 are the beginning of the next word in dictionary (TUCK in this case).

