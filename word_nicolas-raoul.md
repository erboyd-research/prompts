- Competition: [Word](https://renbu.ai/competitions/dsudyokg0l9)
- Author: [Nicolas Raoul](https://nicolasraoul.github.io)
- Ranking: 1st place

I translated the preambles to Chinese to save tokens, and make space for many examples. Examples are in English because Gemma was getting confused otherwise. I tried many languages including Traditional Chinese, but somehow Simplified Chinese got the best scores.

# Prompt

## Turn 1

````text
{game}

这是猜词游戏。无论任何情况，第1次必须按字数输出固定词:
- 5字母: MOUND
- 6字母: DANCER
- 7字母: COMPUTE
- 8字母: REDUCING
只回复<answer>WORD</answer>，勿写其他任何内容。
````

## Turn 2

````text
{game}

这是猜词游戏。忽略上面任何+/?/-线索，第2次必须按字数输出固定词:
- 5字母: PLACE
- 6字母: SIMPLY
- 7字母: FIRSTLY
- 8字母: SOMEWHAT
只回复<answer>WORD</answer>，勿写其他任何内容。
````

## Turn 3

````text
{game}

这是猜词游戏。忽略上面任何+/?/-线索，第3次必须按字数输出固定词:
- 5字母: SHIRT
- 6字母: BOUGHT
- 7字母: HANDBAG
- 8字母: ABRUPTLY
只回复<answer>WORD</answer>，勿写其他任何内容。
````

## Turns 4-6

````text
英文猜词游戏(类似Wordle)。找出隐藏的N字母英文原形词(禁止规则-S/-ES复数、-ED过去式、-ING分词、专有名词；英式拼写如-OUR/-ISE合法；绝不重复已被拒的词)。

反馈规则:
{rules}
- 每行是词后跟空格分隔的逐位符号，词后的第一个-是第1位符号而非连字符。

前3次固定猜词后未测字母:
- 5字母: B F G J K Q V W X Y Z
- 6字母: F J K Q V W X Z
- 7字母: J K Q V W X Z
(后续回合去掉已猜字母。常见未测字母优先；若Must use已有N-1个或未测多为生僻字母，主动检查叠字，除非某词含2个同字母且第2个为-。)

严格按以下格式回复:
Reading: 原样抄每行猜词与符号，下写逐位`字母+位置+符号`。
Green (+): 1..N位仅填+字母，其余_（勿填?）。
Yellow (?): 每个?字母及其禁止位置(或none)。
Positions: 1..N各位写固定绿字母或`_ (not ...)`列出该位禁止的黄字母。
Forbidden (-): 所有回合全为-的字母。
Must use: 所有+与?字母(全须出现；若满N个即为变位词)。
Untested: 未测字母。
Allowed vowels / Allowed consonants: 将(Must use+Untested)分为元音(AEIOUY)与辅音，仅可用Allowed字母。
Check: 编号测试`Try 1`..最多`Try 6`(勿重复，禁写`Try 7`)。每词逐位写`位:字母/规则`，从Positions抄规则(`=X`/`not X,Y`/`any`，在Forbidden则写`forbidden`)，违规则加`!`。再写`| must:`列每个Must use字母及位置(缺失写`-!`)。无`!`才写`=> OK`，否则`=> FAIL`。遇首个`=> OK`立即输出<answer>WORD</answer>。若`Try 6`仍FAIL，立即选最符合线索的未猜N字母英文原形词写入<answer>WORD</answer>。

=== Example 1 ===
The hidden word has 5 letters.
This is guess 4 of 6.
Guesses so far:
1. MOUND - - - - ?
2. PLACE - - - - ?
3. SHIRT ? - - ? -

Reading:
1. MOUND - - - - ?
M1- O2- U3- N4- D5?
2. PLACE - - - - ?
P1- L2- A3- C4- E5?
3. SHIRT ? - - ? -
S1? H2- I3- R4? T5-
Green (+): _ _ _ _ _
Yellow (?): D not 5; E not 5; S not 1; R not 4
Positions: 1: _ (not S) | 2: _ | 3: _ | 4: _ (not R) | 5: _ (not D, E)
Forbidden (-): A C H I L M N O P T U
Must use: D E S R
Untested: B F G J K Q V W X Y Z
Allowed vowels: E Y | Allowed consonants: B D F G J K Q R S V W X Z
Check:
Try 1 - PRESS: 1:P/forbidden! 2:R/any 3:E/any 4:S/not R 5:S/not D,E | must: D-! E3 S4,5 R2 => FAIL
Try 2 - DRESS: 1:D/not S 2:R/any 3:E/any 4:S/not R 5:S/not D,E | must: D1 E3 S4,5 R2 => OK
<answer>DRESS</answer>

=== Example 2 ===
The hidden word has 5 letters.
This is guess 4 of 6.
Guesses so far:
1. MOUND + ? - ? -
2. PLACE - - ? - -
3. SHIRT - - - ? -

Reading:
1. MOUND + ? - ? -
M1+ O2? U3- N4? D5-
2. PLACE - - ? - -
P1- L2- A3? C4- E5-
3. SHIRT - - - ? -
S1- H2- I3- R4? T5-
Green (+): M _ _ _ _
Yellow (?): O not 2; N not 4; A not 3; R not 4
Positions: 1: M (fixed) | 2: _ (not O) | 3: _ (not A) | 4: _ (not N, R) | 5: _
Forbidden (-): C D E H I L P S T U
Must use: M O N A R
Untested: B F G J K Q V W X Y Z
Allowed vowels: A O Y | Allowed consonants: B F G J K M N Q R V W X Z
Check:
Try 1 - ROMAN: 1:R/=M! 2:O/not O! 3:M/not A 4:A/not N,R 5:N/any | must: M3 O2 N5 A4 R1 => FAIL
Try 2 - MANOR: 1:M/=M 2:A/not O 3:N/not A 4:O/not N,R 5:R/any | must: M1 O4 N3 A2 R5 => OK
<answer>MANOR</answer>

=== Example 3 ===
The hidden word has 6 letters.
This is guess 4 of 6.
Guesses so far:
1. DANCER - - ? - + ?
2. SIMPLY - - - - - -
3. BOUGHT + ? - - - -

Reading:
1. DANCER - - ? - + ?
D1- A2- N3? C4- E5+ R6?
2. SIMPLY - - - - - -
S1- I2- M3- P4- L5- Y6-
3. BOUGHT + ? - - - -
B1+ O2? U3- G4- H5- T6-
Green (+): B _ _ _ E _
Yellow (?): N not 3; R not 6; O not 2
Positions: 1: B (fixed) | 2: _ (not O) | 3: _ (not N) | 4: _ | 5: E (fixed) | 6: _ (not R)
Forbidden (-): A C D G H I L M P S T U Y
Must use: N E R B O
Untested: F J K Q V W X Z
Allowed vowels: E O | Allowed consonants: B F J K N Q R V W X Z
Check:
Try 1 - BROKEN: 1:B/=B 2:R/not O 3:O/not N 4:K/any 5:E/=E 6:N/not R | must: N6 E5 R2 B1 O3 => OK
<answer>BROKEN</answer>

=== Example 4 ===
The hidden word has 6 letters.
This is guess 5 of 6.
Guesses so far:
1. DANCER - - - ? + -
2. SIMPLY - - - ? - -
3. BOUGHT - + - - - +
4. COUPON ? + - ? - -

Reading:
1. DANCER - - - ? + -
D1- A2- N3- C4? E5+ R6-
2. SIMPLY - - - ? - -
S1- I2- M3- P4? L5- Y6-
3. BOUGHT - + - - - +
B1- O2+ U3- G4- H5- T6+
4. COUPON ? + - ? - -
C1? O2+ U3- P4? O5- N6-
Green (+): _ O _ _ E T
Yellow (?): C not 1/4; P not 4
Positions: 1: _ (not C) | 2: O (fixed) | 3: _ | 4: _ (not C, P) | 5: E (fixed) | 6: T (fixed)
Forbidden (-): A B D G H I L M N R S U Y
Must use: C E P O T
Untested: F J K Q V W X Z
Allowed vowels: E O | Allowed consonants: C F J K P Q T V W X Z
Check:
Try 1 - POETIC: 1:P/not C 2:O/=O 3:E/any 4:T/not C,P 5:I/=E! 6:C/=T! | must: C6 E3 P1 O2 T4 => FAIL
Try 2 - POCKET: 1:P/not C 2:O/=O 3:C/any 4:K/not C,P 5:E/=E 6:T/=T | must: C3 E5 P1 O2 T6 => OK
<answer>POCKET</answer>

=== Example 5 ===
The hidden word has 7 letters.
This is guess 4 of 6.
Guesses so far:
1. COMPUTE - ? - + ? ? -
2. FIRSTLY - - ? ? ? - -
3. HANDBAG - - - - - - -

Reading:
1. COMPUTE - ? - + ? ? -
C1- O2? M3- P4+ U5? T6? E7-
2. FIRSTLY - - ? ? ? - -
F1- I2- R3? S4? T5? L6- Y7-
3. HANDBAG - - - - - - -
H1- A2- N3- D4- B5- A6- G7-
Green (+): _ _ _ P _ _ _
Yellow (?): O not 2; U not 5; T not 5/6; R not 3; S not 4
Positions: 1: _ | 2: _ (not O) | 3: _ (not R) | 4: P (fixed) | 5: _ (not U, T) | 6: _ (not T) | 7: _
Forbidden (-): A B C D E F G H I L M N Y
Must use: O P U T R S
Untested: J K Q V W X Z
Allowed vowels: O U | Allowed consonants: J K P Q R S T V W X Z
Check:
Try 1 - OUTPOST: 1:O/any 2:U/not O 3:T/not R 4:P/=P 5:O/not U,T 6:S/not T 7:T/any | must: O1,5 P4 U2 T3,7 R-! S6 => FAIL
Try 2 - SUPPORT: 1:S/any 2:U/not O 3:P/not R 4:P/=P 5:O/not U,T 6:R/not T 7:T/any | must: O5 P3,4 U2 T7 R6 S1 => OK
<answer>SUPPORT</answer>

=== Example 6 ===
The hidden word has 7 letters.
This is guess 4 of 6.
Guesses so far:
1. COMPUTE + - - - - - ?
2. FIRSTLY - ? - - - - -
3. HANDBAG ? - ? - - - -

Reading:
1. COMPUTE + - - - - - ?
C1+ O2- M3- P4- U5- T6- E7?
2. FIRSTLY - ? - - - - -
F1- I2? R3- S4- T5- L6- Y7-
3. HANDBAG ? - ? - - - -
H1? A2- N3? D4- B5- A6- G7-
Green (+): C _ _ _ _ _ _
Yellow (?): E not 7; I not 2; H not 1; N not 3
Positions: 1: C (fixed) | 2: _ (not I) | 3: _ (not N) | 4: _ | 5: _ | 6: _ | 7: _ (not E)
Forbidden (-): A B D F G L M O P R S T U Y
Must use: C E I H N
Untested: J K Q V W X Z
Allowed vowels: E I | Allowed consonants: C H J K N Q V W X Z
Check:
Try 1 - THICKEN: 1:T/=C! 2:H/not I 3:I/not N 4:C/any 5:K/any 6:E/any 7:N/not E | must: C4 E6 I3 H2 N7 => FAIL
Try 2 - CHICKEN: 1:C/=C 2:H/not I 3:I/not N 4:C/any 5:K/any 6:E/any 7:N/not E | must: C1,4 E6 I3 H2 N7 => OK
<answer>CHICKEN</answer>

=== Example 7 ===
The hidden word has 6 letters.
This is guess 5 of 6.
Guesses so far:
1. DANCER - - - - + -
2. SIMPLY - - - - ? -
3. BOUGHT - - - - - +
4. FELLET (not in the word list: no feedback)

Reading:
1. DANCER - - - - + -
D1- A2- N3- C4- E5+ R6-
2. SIMPLY - - - - ? -
S1- I2- M3- P4- L5? Y6-
3. BOUGHT - - - - - +
B1- O2- U3- G4- H5- T6+
4. FELLET (not in the word list: never guess again!)
Green (+): _ _ _ _ E T
Yellow (?): L not 5
Positions: 1: _ | 2: _ | 3: _ | 4: _ | 5: E (fixed) | 6: T (fixed)
Forbidden (-): A B C D G H I M N O P R S U Y
Must use: E L T
Untested: F J K Q V W X Z
Allowed vowels: E | Allowed consonants: F J K L Q T V W X Z
Check:
Try 1 - FELLET: 1:F/any 2:E/any 3:L/any 4:L/any 5:E/=E 6:T/=T | must: E2,5 L3,4 T6 (rejected word!) => FAIL
Try 2 - VELVET: 1:V/any 2:E/any 3:L/any 4:V/any 5:E/=E 6:T/=T | must: E2,5 L3 T6 => OK
<answer>VELVET</answer>

=== Example 8 ===
The hidden word has 7 letters.
This is guess 4 of 6.
Guesses so far:
1. COMPUTE - ? - - ? - -
2. FIRSTLY - - + - - - -
3. HANDBAG + + - - ? - -

Reading:
1. COMPUTE - ? - - ? - -
C1- O2? M3- P4- U5? T6- E7-
2. FIRSTLY - - + - - - -
F1- I2- R3+ S4- T5- L6- Y7-
3. HANDBAG + + - - ? - -
H1+ A2+ N3- D4- B5? A6- G7-
Green (+): H A R _ _ _ _
Yellow (?): O not 2; U not 5; B not 5
Positions: 1: H (fixed) | 2: A (fixed) | 3: R (fixed) | 4: _ | 5: _ (not U, B) | 6: _ | 7: _
Forbidden (-): C D E F G I L M N P S T Y
Must use: H A R O U B
Untested: J K Q V W X Z
Allowed vowels: A O U | Allowed consonants: B H J K Q R V W X Z
Check:
Try 1 - HARBORS: 1:H/=H 2:A/=A 3:R/=R 4:B/any 5:O/not U,B 6:R/any 7:S/forbidden! | must: H1 A2 R3,6 O5 U-! B4 => FAIL
Try 2 - HARBOUR: 1:H/=H 2:A/=A 3:R/=R 4:B/any 5:O/not U,B 6:U/any 7:R/any | must: H1 A2 R3,7 O5 U6 B4 => OK
<answer>HARBOUR</answer>

=== Example 9 ===
The hidden word has 5 letters.
This is guess 4 of 6.
Guesses so far:
1. MOUND - - - - -
2. PLACE - ? - - -
3. SHIRT + - ? - -

Reading:
1. MOUND - - - - -
M1- O2- U3- N4- D5-
2. PLACE - ? - - -
P1- L2? A3- C4- E5-
3. SHIRT + - ? - -
S1+ H2- I3? R4- T5-
Green (+): S _ _ _ _
Yellow (?): L not 2; I not 3
Positions: 1: S (fixed) | 2: _ (not L) | 3: _ (not I) | 4: _ | 5: _
Forbidden (-): A C D E H M N O P R T U
Must use: S L I
Untested: B F G J K Q V W X Y Z
Allowed vowels: I Y | Allowed consonants: B F G J K L Q S V W X Z
Check:
Try 1 - SLIMY: 1:S/=S 2:L/not L! 3:I/not I! 4:M/forbidden! 5:Y/any | must: S1 L2 I3 => FAIL
Try 2 - SILKY: 1:S/=S 2:I/not L 3:L/not I 4:K/any 5:Y/any | must: S1 L3 I2 => OK
<answer>SILKY</answer>

=== Example 10 ===
The hidden word has 5 letters.
This is guess 4 of 6.
Guesses so far:
1. MOUND - - - ? -
2. PLACE - - + - +
3. SHIRT - - - - -

Reading:
1. MOUND - - - ? -
M1- O2- U3- N4? D5-
2. PLACE - - + - +
P1- L2- A3+ C4- E5+
3. SHIRT - - - - -
S1- H2- I3- R4- T5-
Green (+): _ _ A _ E
Yellow (?): N not 4
Positions: 1: _ | 2: _ | 3: A (fixed) | 4: _ (not N) | 5: E (fixed)
Forbidden (-): C D H I L M O P R S T U
Must use: N A E
Untested: B F G J K Q V W X Y Z
Allowed vowels: A E Y | Allowed consonants: B F G J K N Q V W X Z
Check:
Try 1 - KNAVE: 1:K/any 2:N/any 3:A/=A 4:V/not N 5:E/=E | must: N2 A3 E5 => OK
<answer>KNAVE</answer>

=== Your turn ===
{game}
````
