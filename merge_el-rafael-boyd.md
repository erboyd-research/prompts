# Merge: El Rafael Boyd (3rd place)

My best submission, #23, scored **5,828.1** in the qualifier (4th of 17) and **5,830.9** on the final set, which placed it 3rd. It is a decision list: Gemma answers a fixed series of yes/no questions about a few cells of the board, stops at the first "yes", and plays the move sequence tied to that line.

## The prompt (#23, 5,828.1)

```text
Previous notes (the board as it was before your last moves):
{notes}

The board now:
{board}

You are playing 2048. Do not plan. Fill in these lines exactly, one at a time, in this order. STOP at the first line that says yes: write no more lines, and play the moves for that line.
Same: compare the 4 rows of the board now with the 4 rows of the previous notes. "yes" only if all 4 rows are exactly the same, otherwise (or with no previous notes) "no". If Same is yes, the moves are DOWN UP RIGHT DOWN LEFT LEFT whatever the other lines say.
Row 1 second cell and Row 2 second cell: those two cells of the board above ("." or the number), as "A and B".
Row 1 second cell same as Row 2 second cell: if either cell is ".", write "no" (an empty cell is never the same). Otherwise "yes" only if both are the same number (like 8 and 8).
Row 2 second cell: the second row of the board above, its second cell ("." or its number).
Row 2 second cell 8 or less: "yes" only if that cell is ".", 2, 4 or 8. If it is 16, 32, 64, 128, 256, 512, 1024 or 2048, write "no".
Row 3 third cell: the third row of the board above, its third cell ("." or its number).
Row 3 third cell 32 or more: "yes" only if that cell is 32, 64, 128, 256, 512, 1024 or 2048. If it is ".", 2, 4, 8 or 16, write "no" (these are less than 32).
Row 2 second cell and Row 3 second cell: those two cells of the board above ("." or the number), as "A and B".
Row 2 second cell same as Row 3 second cell: if either cell is ".", write "no" (an empty cell is never the same). Otherwise "yes" only if both are the same number (like 8 and 8).
Row 4 second cell: the fourth row of the board above, its second cell ("." or its number).
Row 4 second cell empty: "yes" only if that cell is ".". If it holds any number, write "no".
Row 1 third cell and Row 2 third cell: those two cells of the board above ("." or the number), as "A and B".
Row 1 third cell same as Row 2 third cell: if either cell is ".", write "no" (an empty cell is never the same). Otherwise "yes" only if both are the same number (like 8 and 8).
Row 2 fourth cell: the second row of the board above, its fourth cell ("." or its number).
Row 2 fourth cell 8 or more: "yes" only if that cell is 8, 16, 32, 64, 128, 256, 512, 1024 or 2048. If it is ".", 2 or 4, write "no" (these are less than 8).
Row 2 second cell: the second row of the board above, its second cell ("." or its number).
Row 2 second cell 64 or more: "yes" only if that cell is 64, 128, 256, 512, 1024 or 2048. If it is ".", 2, 4, 8, 16 or 32, write "no" (these are less than 64).

Then the moves, from the line where you stopped (the first and only yes):
- Same: yes -> DOWN UP RIGHT DOWN LEFT LEFT
- otherwise, Row 1 second cell same as Row 2 second cell: yes -> UP LEFT DOWN LEFT
- otherwise, Row 2 second cell 8 or less: yes -> LEFT DOWN LEFT UP LEFT DOWN LEFT
- otherwise, Row 3 third cell 32 or more: yes -> UP LEFT
- otherwise, Row 2 second cell same as Row 3 second cell: yes -> LEFT UP LEFT DOWN LEFT
- otherwise, Row 4 second cell empty: yes -> DOWN LEFT DOWN LEFT UP LEFT DOWN LEFT
- otherwise, Row 1 third cell same as Row 2 third cell: yes -> LEFT LEFT UP LEFT
- otherwise, Row 2 fourth cell 8 or more: yes -> DOWN LEFT UP LEFT LEFT
- otherwise, Row 2 second cell 64 or more: yes -> DOWN LEFT UP LEFT LEFT DOWN LEFT LEFT
- you reached the end and no line says yes -> LEFT UP LEFT DOWN LEFT UP LEFT

Your reply must have the lines up to and including the first yes (all 17 if none says yes), then the moves inside <moves> and </moves>, then the 4 rows of the board now (the rows under "Board 4x4", not the previous notes) copied inside <notes> and </notes>. Write nothing else. Four examples:
Same: no
Row 1 second cell and Row 2 second cell: 8 and 16
Row 1 second cell same as Row 2 second cell: no
Row 2 second cell: 16
Row 2 second cell 8 or less: no
Row 3 third cell: .
Row 3 third cell 32 or more: no
Row 2 second cell and Row 3 second cell: 16 and 64
Row 2 second cell same as Row 3 second cell: no
Row 4 second cell: 16
Row 4 second cell empty: no
Row 1 third cell and Row 2 third cell: 8 and 4
Row 1 third cell same as Row 2 third cell: no
Row 2 fourth cell: .
Row 2 fourth cell 8 or more: no
Row 2 second cell: 16
Row 2 second cell 64 or more: no
<moves>LEFT UP LEFT DOWN LEFT UP LEFT</moves>
<notes>
  64   8   8   2
 512  16   4   .
 256  64   .   .
  64  16   .   .
</notes>

Same: no
Row 1 second cell and Row 2 second cell: 16 and 64
Row 1 second cell same as Row 2 second cell: no
Row 2 second cell: 64
Row 2 second cell 8 or less: no
Row 3 third cell: 8
Row 3 third cell 32 or more: no
Row 2 second cell and Row 3 second cell: 64 and 8
Row 2 second cell same as Row 3 second cell: no
Row 4 second cell: 4
Row 4 second cell empty: no
Row 1 third cell and Row 2 third cell: 2 and 4
Row 1 third cell same as Row 2 third cell: no
Row 2 fourth cell: .
Row 2 fourth cell 8 or more: no
Row 2 second cell: 64
Row 2 second cell 64 or more: yes
<moves>DOWN LEFT UP LEFT LEFT DOWN LEFT LEFT</moves>
<notes>
  32  16   2   .
 256  64   4   .
 128   8   8   2
  16   4   2   4
</notes>

Same: no
Row 1 second cell and Row 2 second cell: 16 and 4
Row 1 second cell same as Row 2 second cell: no
Row 2 second cell: 4
Row 2 second cell 8 or less: yes
<moves>LEFT DOWN LEFT UP LEFT DOWN LEFT</moves>
<notes>
   8  16   8   4
   4   4   2   .
  64   .   .   .
  16   .   .   .
</notes>

Same: yes
<moves>DOWN UP RIGHT DOWN LEFT LEFT</moves>
<notes>
   8  16   8   4
   4   4   2   .
  64   .   .   .
  16   .   .   .
</notes>
```

## How it works

- **Decision list, highest priority first.** Each line reads one cell, or compares two cells, and answers yes or no. Gemma stops at the first yes, so it never weighs several answers against each other.
- **Fixed move patterns.** Every line maps to a pre-computed sequence of 2 to 8 moves. Gemma never plans moves itself.
- **Stall escape through {notes}.** Gemma copies the board into its notes. On the next call, "Same" compares the new board with the notes. If nothing moved, it plays an escape sequence. At temperature 0 a stuck reply would otherwise repeat forever.
- **Examples cover each kind of answer:** no yes at all, a yes deep in the list, a yes early in the list, and a stall.

## How I found it

- **A replica of the engine.** It replays Renbu's games deterministically, so every idea could be tested offline for free.
- **A compiled simulator** (numba) that plays thousands of games in seconds. I used it to search decision lists of cell checks and move patterns, scoring candidates on 12,000 generated games.
- **Error models of Gemma's misreads.** Rules were searched for robustness to Gemma's mistakes, not only for perfect play.
- **Cheap Gemma benches on recorded boards** (about $0.04 per 400 boards). These test whether Gemma follows a wording before spending on full games.
- **AI collaborators.** Claude planned the work and reviewed it, and OpenAI Codex proposed several of the rules, including the 7-check list this prompt is built on.
- **Paired comparisons with standard errors** throughout, so I didn't chase lucky runs. Total API spend was about $20.

## What mattered most

- **Make every step small and concrete.** Gemma was far more reliable doing a series of simple checks than weighing options or working anything out for itself. Most of the score came from making each step boring.
- **Examples steer more than instructions.** Which examples you include, and in what order, changed Gemma's answers more than I expected, so I tested them like any other part of the prompt.
- **Measure the model, not the wording.** The phrasing that read best to me was often not the one Gemma followed. Cheap benches on recorded boards settled those arguments before any full game was played.

## Fun facts

- A Try on public game #10 matched the rule on **108 of 108 calls** and scored 7,248, exactly what the simulator predicted.
- In the qualifier, 7 of 75 games stalled: Gemma answered "Same: no" on an unchanged board, then repeated that answer. The other 68 games averaged **6,001**.
- Submission #24 below fixed the stalls by comparing the board one row at a time (0 stalls in 75 games). It scored 5,738, because the 75 games were luckier for #23.
- The score went 3,697 → 4,064 → 4,171 → 5,294 → 5,450 → 5,460 → 5,701 → 5,828 over the qualifier.

<details>
<summary>The follow-up prompt (#24, 5,738, no stalls)</summary>

```text
Previous notes (the board as it was before your last moves):
{notes}

The board now:
{board}

You are playing 2048. Do not plan. Fill in these lines exactly, one at a time, in this order. STOP at the first line that says yes: write no more lines, and play the moves for that line.
Row 1 unchanged: compare row 1 of the previous notes with row 1 of the board now. "yes" only if all 4 numbers and dots are exactly the same, otherwise (or with no previous notes) "no".
Row 2 unchanged: compare row 2 of the previous notes with row 2 of the board now. "yes" only if all 4 numbers and dots are exactly the same, otherwise (or with no previous notes) "no".
Row 3 unchanged: compare row 3 of the previous notes with row 3 of the board now. "yes" only if all 4 numbers and dots are exactly the same, otherwise (or with no previous notes) "no".
Row 4 unchanged: compare row 4 of the previous notes with row 4 of the board now. "yes" only if all 4 numbers and dots are exactly the same, otherwise (or with no previous notes) "no".
Same: "yes" only if all four rows are unchanged, otherwise "no". If Same is yes, the moves are DOWN UP UP RIGHT DOWN LEFT LEFT whatever the other lines say.
Row 1 second cell and Row 2 second cell: those two cells of the board above ("." or the number), as "A and B".
Row 1 second cell same as Row 2 second cell: if either cell is ".", write "no" (". and ." is also "no": an empty cell is never the same, unlike in the Row lines). Otherwise "yes" only if both are the same number (like 8 and 8).
Row 2 second cell: the second row of the board above, its second cell ("." or its number).
Row 2 second cell 8 or less: "yes" only if that cell is ".", 2, 4 or 8. If it is 16, 32, 64, 128, 256, 512, 1024 or 2048, write "no".
Row 2 second cell and Row 3 second cell: those two cells of the board above ("." or the number), as "A and B".
Row 2 second cell same as Row 3 second cell: if either cell is ".", write "no" (". and ." is also "no": an empty cell is never the same, unlike in the Row lines). Otherwise "yes" only if both are the same number (like 8 and 8).
Row 4 second cell: the fourth row of the board above, its second cell ("." or its number).
Row 4 second cell empty: "yes" only if that cell is ".". If it holds any number, write "no".
Row 1 third cell and Row 2 third cell: those two cells of the board above ("." or the number), as "A and B".
Row 1 third cell same as Row 2 third cell: if either cell is ".", write "no" (". and ." is also "no": an empty cell is never the same, unlike in the Row lines). Otherwise "yes" only if both are the same number (like 8 and 8).
Row 2 third cell: the second row of the board above, its third cell ("." or its number).
Row 2 third cell 8 or less: "yes" only if that cell is ".", 2, 4 or 8. If it is 16, 32, 64, 128, 256, 512, 1024 or 2048, write "no".
Row 3 third cell: the third row of the board above, its third cell ("." or its number).
Row 3 third cell 32 or more: "yes" only if that cell is 32, 64, 128, 256, 512, 1024 or 2048. If it is ".", 2, 4, 8 or 16, write "no" (these are less than 32).
Row 2 second cell: the second row of the board above, its second cell ("." or its number).
Row 2 second cell 64 or more: "yes" only if that cell is 64, 128, 256, 512, 1024 or 2048. If it is ".", 2, 4, 8, 16 or 32, write "no" (these are less than 64).
Row 2 fourth cell: the second row of the board above, its fourth cell ("." or its number).
Row 2 fourth cell 8 or more: "yes" only if that cell is 8, 16, 32, 64, 128, 256, 512, 1024 or 2048. If it is ".", 2 or 4, write "no" (these are less than 8).

Then the moves, from the line where you stopped (the first and only yes):
- Same: yes -> DOWN UP UP RIGHT DOWN LEFT LEFT
- otherwise, Row 1 second cell same as Row 2 second cell: yes -> UP LEFT DOWN LEFT
- otherwise, Row 2 second cell 8 or less: yes -> LEFT DOWN LEFT LEFT UP LEFT DOWN LEFT
- otherwise, Row 2 second cell same as Row 3 second cell: yes -> LEFT UP LEFT DOWN LEFT
- otherwise, Row 4 second cell empty: yes -> DOWN LEFT LEFT UP LEFT DOWN LEFT
- otherwise, Row 1 third cell same as Row 2 third cell: yes -> LEFT LEFT UP LEFT
- otherwise, Row 2 third cell 8 or less: yes -> DOWN LEFT UP LEFT
- otherwise, Row 3 third cell 32 or more: yes -> UP LEFT UP LEFT
- otherwise, Row 2 second cell 64 or more: yes -> DOWN LEFT UP LEFT LEFT DOWN LEFT LEFT
- otherwise, Row 2 fourth cell 8 or more: yes -> DOWN LEFT LEFT UP LEFT
- you reached the end and no line says yes -> LEFT UP LEFT DOWN LEFT UP LEFT

Your reply must have the lines up to and including the first yes (all 23 if none says yes), then the moves inside <moves> and </moves>, then the 4 rows of the board now (the rows under "Board 4x4", not the previous notes) copied inside <notes> and </notes>. Write nothing else. Four examples:
Row 1 unchanged: no
Row 2 unchanged: yes
Row 3 unchanged: no
Row 4 unchanged: yes
Same: no
Row 1 second cell and Row 2 second cell: 16 and 32
Row 1 second cell same as Row 2 second cell: no
Row 2 second cell: 32
Row 2 second cell 8 or less: no
Row 2 second cell and Row 3 second cell: 32 and 16
Row 2 second cell same as Row 3 second cell: no
Row 4 second cell: 8
Row 4 second cell empty: no
Row 1 third cell and Row 2 third cell: 4 and 16
Row 1 third cell same as Row 2 third cell: no
Row 2 third cell: 16
Row 2 third cell 8 or less: no
Row 3 third cell: .
Row 3 third cell 32 or more: no
Row 2 second cell: 32
Row 2 second cell 64 or more: no
Row 2 fourth cell: 2
Row 2 fourth cell 8 or more: no
<moves>LEFT UP LEFT DOWN LEFT UP LEFT</moves>
<notes>
  32  16   4   4
 128  32  16   2
  32  16   .   .
  16   8   .   .
</notes>

Row 1 unchanged: no
Row 2 unchanged: no
Row 3 unchanged: yes
Row 4 unchanged: no
Same: no
Row 1 second cell and Row 2 second cell: 2 and 32
Row 1 second cell same as Row 2 second cell: no
Row 2 second cell: 32
Row 2 second cell 8 or less: no
Row 2 second cell and Row 3 second cell: 32 and 4
Row 2 second cell same as Row 3 second cell: no
Row 4 second cell: 2
Row 4 second cell empty: no
Row 1 third cell and Row 2 third cell: 2 and .
Row 1 third cell same as Row 2 third cell: no
Row 2 third cell: .
Row 2 third cell 8 or less: yes
<moves>DOWN LEFT UP LEFT</moves>
<notes>
  32   2   2   .
 256  32   .   .
  32   4   8   .
   8   2   2   2
</notes>

Row 1 unchanged: yes
Row 2 unchanged: no
Row 3 unchanged: no
Row 4 unchanged: no
Same: no
Row 1 second cell and Row 2 second cell: 16 and 4
Row 1 second cell same as Row 2 second cell: no
Row 2 second cell: 4
Row 2 second cell 8 or less: yes
<moves>LEFT DOWN LEFT LEFT UP LEFT DOWN LEFT</moves>
<notes>
   8  16   8   4
   4   4   2   .
  64   .   .   .
  16   .   .   .
</notes>

Row 1 unchanged: yes
Row 2 unchanged: yes
Row 3 unchanged: yes
Row 4 unchanged: yes
Same: yes
<moves>DOWN UP UP RIGHT DOWN LEFT LEFT</moves>
<notes>
   8  16   8   4
   4   4   2   .
  64   .   .   .
  16   .   .   .
</notes>
```

</details>
