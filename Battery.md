# Test on a battery of positions

Even if the modern chess engines are stronger and stronger, yet there are some difficult (hard) positions for them.
So, we collected a battery of [(438)](https://github.com/amchess/ShashChess/blob/master/tests/HardPositions/HardPositions350-60-28.epd) positions, classified based on Shashin's theory with a private application:
* 350 of Tal's type, so attacking tactical
* 60 of Capablanca's type, so strategic
* 28 of Petrosian's type, so defensive tactical
In this manner, 
1. if the test by the match is even, we can use this to compare the two engines strength
2. even not considering the match, the number and % of resolved positions, total and for each type, can give us 
a lot of informations about an engine style. In particular, for ShashChess, we can test the style's options (Tal, Capablanca, Petrosian or mixed).

[Results](https://github.com/amchess/ShashChess/wiki/test-suite-results)