# Test an engine against another
The best way is by a match based on a number of starting positions.
These positions must be carefully chosen and, for this, we have to have the goal
to test the two engines on the highest number of different strategic situations.
Because the positions are from opening phase, we considered the following center type's configurations well known in chess literature in a [20 games match](https://github.com/amchess/ShashChess/blob/master/tests/TestSuiteCenterType/Test10Afro240623.pgn).
Every position is one of the sharpest for the corresponding characteristics, based on the win probability concept (Caos-Low Tal position: see the readme):

1. Classical c3

Example 


[[https://github.com/amchess/ShashChess/blob/master/tests/TestSuiteCenterType/AfroClassicalc3.png|alt=Classicalc3]]

2. Mobile d3e4

Example


[[https://github.com/amchess/ShashChess/blob/master/tests/TestSuiteCenterType/AfroMobiled3e4.png|alt=Mobiled3e4]]

3. Saw Tooth Slav

Example

[[https://github.com/amchess/ShashChess/blob/master/tests/TestSuiteCenterType/AfroSawToothSlav.png|alt=SawToothSlav]]

4. Hanging

Example

[[https://github.com/amchess/ShashChess/blob/master/tests/TestSuiteCenterType/AfroHanging.png|alt=Hanging]]

5. Panov

Example

[[https://github.com/amchess/ShashChess/blob/master/tests/TestSuiteCenterType/AfroPanov.png|alt=panov]]

6. Carlsbad

Example

[[https://github.com/amchess/ShashChess/blob/master/tests/TestSuiteCenterType/AfroCarlsbad.png|alt=Carlsbad]]

7. French e5f4d5e6

Example

[[https://github.com/amchess/ShashChess/blob/master/tests/TestSuiteCenterType/AfroFrenche5f4d5e6.png|alt=Frenche5f4d5e6]]

8. Benoni f4

Example

[[https://github.com/amchess/ShashChess/blob/master/tests/TestSuiteCenterType/AfroBenonif4.png|alt=Benonif4]]

9. Sicilian Najdorf

Example

[[https://github.com/amchess/ShashChess/blob/master/tests/TestSuiteCenterType/AfroSicilianNajdorf.png|alt=SicilianNajdorf]]

10. Hedgehog

Example

[[https://github.com/amchess/ShashChess/blob/master/tests/TestSuiteCenterType/AfroHedgehog.png|alt=Hedgehog]] 

Those 10 positions are from [100 ones](https://github.com/amchess/ShashChess/blob/master/tests/TestSuiteCenterType/Test-100-2023.pgn) covering perhaps all opening theory, from more general to more specific chess characteristics.
We're not interested at all in very short games.
For LTC, we built on the formula in an old Fritz program manual:

_M = 2 n f t_

where

* M = hash table size in kilobytes

* n= threads number (real cores for a laptop, logical -2 for desktop pc)

* f = clock frequence in MegaHertz

* t= average time for move

So, we didn't get under t = 60 seconds. For a chess game, we consider 30 moves.
We used then a standard time control of 30 minutes for each player on a game.
The problem in this is the frequent zeitnot problem on the used chess gui (Arena).
So, we used a bonus, based on the following formula:

_c=t+30b/60=t+b/2.c_

where

* c = total time (minutes)  for each player without increment
* t = base time in minutes for a game and for each player
* b = the bonus(increment) in seconds,

In our case, so, we have

_c=30_ 

and, if we take, for example, t=25,

we have the following equivalence:

a _30_ game (active chess) corresponds to a _25/10 game_.
We think this last is the best time control to test the engine in a match.

[Old matches test suite](https://github.com/amchess/ShashChess/wiki/OldMatches)

[Matches (in progress)](https://github.com/amchess/ShashChess/wiki/Matches)