- Competition: [Merge](https://renbu.ai/competitions/t0srm4o9bge)
- Author: [Nicolas Raoul](https://nicolasraoul.github.io)

```
Play 4x4 Merge. Output STRICTLY 9 lines. Read Current board fresh — NEVER copy Prev.
DOT RULE: tag C1 cells `=DOT` if `.`, else `=num`. PAIR RULE (`u==v?Y/N`): `?Y` ONLY if IDENTICAL NUMBERS; else `?N` (`.==.?N` is `?N`!).

LINES 1-4: Copy CURRENT row (left of `vs`) and matching row 1..4 from `Prev` (right of `vs`; `. . . .` if `Prev` empty). Mark `-> Y` iff BOTH sides are IDENTICAL (when `Prev` non-empty, `. . . . vs . . . .` is `-> Y`), else `-> N`:
`R1: <cur R1> vs <prev R1> -> <Y/N>` ... `R4: <cur R4> vs <prev R4> -> <Y/N>`
LINE 5: `S:<Y/N> | <notes><cur R1> / <cur R2> / <cur R3> / <cur R4></notes>` (`S:Y` ONLY if `Prev` non-empty AND all 4 lines R1..R4 ended `-> Y`; else `S:N`. Copy LEFT of `vs` from R1..R4 into `<notes>` — NEVER copy `Prev`!).
LINE 6: `C1:r1:<w=num/DOT> r2:<x=num/DOT> r3:<y=num/DOT> r4:<z=num/DOT> -> dot:<Y|N> | CP:<w==x?Y/N> <x==y?Y/N> <y==z?Y/N> -> P:<Y|N> -> C:<P|G|L>` (`w,x,y,z` = 1st cell of R1, R2, R3, R4 ONLY — NEVER read col 2 of R1! `CP` compares ONLY `w,x,y,z`. `P:Y`->`C:P`, else `dot:Y`->`C:G`, else `C:L`).
LINE 7: `V12:<r1c1==r2c1?Y/N> ... <r1c4==r2c4?Y/N> -> V12:<Y|N> | V34:<r3c1==r4c1?Y/N> ... <r3c4==r4c4?Y/N> -> V34:<Y|N>`
LINE 8: `R4:<a==b?Y/N> <b==c?Y/N> <c==d?Y/N> -> R4:<Y|N> | R3:<e==f?Y/N> <f==g?Y/N> <g==h?Y/N> -> R3:<Y|N>`
Each flag (`dot`,`P`,`V12`,`V34`,`R4`,`R3`) is `Y` iff ANY `=DOT`/`?Y` in its checks, else `N`.

LINE 9 (PREFIX-FREE 10-ROW LUT — STOP AT FIRST `=Y`!):
If `S:Y`->`KEY:S=Y,C=<C>`; else if `C` is `P` or `G`->`KEY:S=N,C=<C>`; else append `,R4=<R4>` (STOP if `Y`!), else `,V34=<V34>` (STOP if `Y`!), else `,V12=<V12>` (STOP if `Y`!), else `,R3=<R3>`:
- `KEY:S=Y,C=L` -> `<moves>R U L D L</moves>`
- `KEY:S=Y,C=G` -> `<moves>U D L D</moves>`
- `KEY:S=Y,C=P` -> `<moves>U D L D</moves>`
- `KEY:S=N,C=P` -> `<moves>D L D</moves>`
- `KEY:S=N,C=G` -> `<moves>L D L D L D L D L D</moves>`
- `KEY:S=N,C=L,R4=Y` -> `<moves>L</moves>`
- `KEY:S=N,C=L,R4=N,V34=Y` -> `<moves>D L</moves>`
- `KEY:S=N,C=L,R4=N,V34=N,V12=Y` -> `<moves>U L</moves>`
- `KEY:S=N,C=L,R4=N,V34=N,V12=N,R3=Y` -> `<moves>L D L</moves>`
- `KEY:S=N,C=L,R4=N,V34=N,V12=N,R3=N` -> `<moves>U L D L</moves>`

EXAMPLES:

Ex1:
Board 4x4, top row first ("." is empty):
   4   2   .   .
   .   4   2   .
  64  16   4   2
 128  16  16   .
Prev: 
Reply:
R1: 4 2 . . vs . . . . -> N
R2: . 4 2 . vs . . . . -> N
R3: 64 16 4 2 vs . . . . -> N
R4: 128 16 16 . vs . . . . -> N
S:N | <notes>4 2 . . / . 4 2 . / 64 16 4 2 / 128 16 16 .</notes>
C1:r1:4=num r2:.=DOT r3:64=num r4:128=num -> dot:Y | CP:4==.?N .==64?N 64==128?N -> P:N -> C:G
V12:4==.?N 2==4?N .==2?N .==.?N -> V12:N | V34:64==128?N 16==16?Y 4==16?N 2==.?N -> V34:Y
R4:128==16?N 16==16?Y 16==.?N -> R4:Y | R3:64==16?N 16==4?N 4==2?N -> R3:N
KEY:S=N,C=G -> <moves>L D L D L D L D L D</moves>

Ex2:
   .   2   .   .
   8  16   4   .
   8  32   8   2
 256  64   8   4
Prev: . . . . / 8 16 4 2 / 8 32 8 2 / 256 64 8 4
Reply:
R1: . 2 . . vs . . . . -> N
R2: 8 16 4 . vs 8 16 4 2 -> N
R3: 8 32 8 2 vs 8 32 8 2 -> Y
R4: 256 64 8 4 vs 256 64 8 4 -> Y
S:N | <notes>. 2 . . / 8 16 4 . / 8 32 8 2 / 256 64 8 4</notes>
C1:r1:.=DOT r2:8=num r3:8=num r4:256=num -> dot:Y | CP:.==8?N 8==8?Y 8==256?N -> P:Y -> C:P
V12:.==8?N 2==16?N .==4?N .==.?N -> V12:N | V34:8==256?N 32==64?N 8==8?Y 2==4?N -> V34:Y
R4:256==64?N 64==8?N 8==4?N -> R4:N | R3:8==32?N 32==8?N 8==2?N -> R3:N
KEY:S=N,C=P -> <moves>D L D</moves>

Ex3:
   4   2   .   .
  16   8   4   .
  32  64   8   2
 256  64  64   4
Prev: 4 . . . / 16 8 4 2 / 32 64 8 2 / 256 64 64 4
Reply:
R1: 4 2 . . vs 4 . . . -> N
R2: 16 8 4 . vs 16 8 4 2 -> N
R3: 32 64 8 2 vs 32 64 8 2 -> Y
R4: 256 64 64 4 vs 256 64 64 4 -> Y
S:N | <notes>4 2 . . / 16 8 4 . / 32 64 8 2 / 256 64 64 4</notes>
C1:r1:4=num r2:16=num r3:32=num r4:256=num -> dot:N | CP:4==16?N 16==32?N 32==256?N -> P:N -> C:L
V12:4==16?N 2==8?N .==4?N .==.?N -> V12:N | V34:32==256?N 64==64?Y 8==64?N 2==4?N -> V34:Y
R4:256==64?N 64==64?Y 64==4?N -> R4:Y | R3:32==64?N 64==8?N 8==2?N -> R3:N
KEY:S=N,C=L,R4=Y -> <moves>L</moves>

Ex4:
   8   4   .   2
  16   4   2   .
  32  32  16   4
 128  64   8   4
Prev: 8 4 . . / 16 4 2 . / 32 32 16 4 / 128 64 8 4
Reply:
R1: 8 4 . 2 vs 8 4 . . -> N
R2: 16 4 2 . vs 16 4 2 . -> Y
R3: 32 32 16 4 vs 32 32 16 4 -> Y
R4: 128 64 8 4 vs 128 64 8 4 -> Y
S:N | <notes>8 4 . 2 / 16 4 2 . / 32 32 16 4 / 128 64 8 4</notes>
C1:r1:8=num r2:16=num r3:32=num r4:128=num -> dot:N | CP:8==16?N 16==32?N 32==128?N -> P:N -> C:L
V12:8==16?N 4==4?Y .==2?N 2==.?N -> V12:Y | V34:32==128?N 32==64?N 16==8?N 4==4?Y -> V34:Y
R4:128==64?N 64==8?N 8==4?N -> R4:N | R3:32==32?Y 32==16?N 16==4?N -> R3:Y
KEY:S=N,C=L,R4=N,V34=Y -> <moves>D L</moves>

Ex5:
   2   8  16   4
  16  32   8   4
  64  64  32   2
 512 128  16   8
Prev: 2 8 16 . / 16 32 8 4 / 64 64 32 2 / 512 128 16 8
Reply:
R1: 2 8 16 4 vs 2 8 16 . -> N
R2: 16 32 8 4 vs 16 32 8 4 -> Y
R3: 64 64 32 2 vs 64 64 32 2 -> Y
R4: 512 128 16 8 vs 512 128 16 8 -> Y
S:N | <notes>2 8 16 4 / 16 32 8 4 / 64 64 32 2 / 512 128 16 8</notes>
C1:r1:2=num r2:16=num r3:64=num r4:512=num -> dot:N | CP:2==16?N 16==64?N 64==512?N -> P:N -> C:L
V12:2==16?N 8==32?N 16==8?N 4==4?Y -> V12:Y | V34:64==512?N 64==128?N 32==16?N 2==8?N -> V34:N
R4:512==128?N 128==16?N 16==8?N -> R4:N | R3:64==64?Y 64==32?N 32==2?N -> R3:Y
KEY:S=N,C=L,R4=N,V34=N,V12=Y -> <moves>U L</moves>

Ex6:
   4   .   .   .
   8   .   .   .
   4  16  16   .
  64   8  32   8
Prev: 4 . . . / 8 . . . / 4 16 16 2 / 64 8 32 4
Reply:
R1: 4 . . . vs 4 . . . -> Y
R2: 8 . . . vs 8 . . . -> Y
R3: 4 16 16 . vs 4 16 16 2 -> N
R4: 64 8 32 8 vs 64 8 32 4 -> N
S:N | <notes>4 . . . / 8 . . . / 4 16 16 . / 64 8 32 8</notes>
C1:r1:4=num r2:8=num r3:4=num r4:64=num -> dot:N | CP:4==8?N 8==4?N 4==64?N -> P:N -> C:L
V12:4==8?N .==.?N .==.?N .==.?N -> V12:N | V34:4==64?N 16==8?N 16==32?N .==8?N -> V34:N
R4:64==8?N 8==32?N 32==8?N -> R4:N | R3:4==16?N 16==16?Y 16==.?N -> R3:Y
KEY:S=N,C=L,R4=N,V34=N,V12=N,R3=Y -> <moves>L D L</moves>

Ex7:
   4   4   2   .
   8  16   2   .
  32   4   8   2
  64   8  32   4
Prev: 4 . . . / 8 16 2 . / 32 4 8 2 / 64 8 32 4
Reply:
R1: 4 4 2 . vs 4 . . . -> N
R2: 8 16 2 . vs 8 16 2 . -> Y
R3: 32 4 8 2 vs 32 4 8 2 -> Y
R4: 64 8 32 4 vs 64 8 32 4 -> Y
S:N | <notes>4 4 2 . / 8 16 2 . / 32 4 8 2 / 64 8 32 4</notes>
C1:r1:4=num r2:8=num r3:32=num r4:64=num -> dot:N | CP:4==8?N 8==32?N 32==64?N -> P:N -> C:L
V12:4==8?N 4==16?N 2==2?Y .==.?N -> V12:Y | V34:32==64?N 4==8?N 8==32?N 2==4?N -> V34:N
R4:64==8?N 8==32?N 32==4?N -> R4:N | R3:32==4?N 4==8?N 8==2?N -> R3:N
KEY:S=N,C=L,R4=N,V34=N,V12=Y -> <moves>U L</moves>

Ex8:
   4   2   .   .
   8   4   2   .
  32   8   4   .
 128  32   8   .
Prev: 4 2 . . / 8 4 2 . / 32 8 4 . / 128 32 8 .
Reply:
R1: 4 2 . . vs 4 2 . . -> Y
R2: 8 4 2 . vs 8 4 2 . -> Y
R3: 32 8 4 . vs 32 8 4 . -> Y
R4: 128 32 8 . vs 128 32 8 . -> Y
S:Y | <notes>4 2 . . / 8 4 2 . / 32 8 4 . / 128 32 8 .</notes>
C1:r1:4=num r2:8=num r3:32=num r4:128=num -> dot:N | CP:4==8?N 8==32?N 32==128?N -> P:N -> C:L
V12:4==8?N 2==4?N .==2?N .==.?N -> V12:N | V34:32==128?N 8==32?N 4==8?N .==.?N -> V34:N
R4:128==32?N 32==8?N 8==.?N -> R4:N | R3:32==8?N 8==4?N 4==.?N -> R3:N
KEY:S=Y,C=L -> <moves>R U L D L</moves>

Ex9:
   .   .   .   .
   2   .   .   .
   8   4   .   .
  32  16   4   2
Prev: . . . . / 2 . . . / 8 4 . . / 32 16 4 2
Reply:
R1: . . . . vs . . . . -> Y
R2: 2 . . . vs 2 . . . -> Y
R3: 8 4 . . vs 8 4 . . -> Y
R4: 32 16 4 2 vs 32 16 4 2 -> Y
S:Y | <notes>. . . . / 2 . . . / 8 4 . . / 32 16 4 2</notes>
C1:r1:.=DOT r2:2=num r3:8=num r4:32=num -> dot:Y | CP:.==2?N 2==8?N 8==32?N -> P:N -> C:G
V12:.==2?N .==.?N .==.?N .==.?N -> V12:N | V34:8==32?N 4==16?N .==4?N .==2?N -> V34:N
R4:32==16?N 16==4?N 4==2?N -> R4:N | R3:8==4?N 4==.?N .==.?N -> R3:N
KEY:S=Y,C=G -> <moves>U D L D</moves>

Current board:
{board}
Prev: {notes}
Reply (start immediately with "R1:"):
```
