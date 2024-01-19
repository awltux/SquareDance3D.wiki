Part of a [[FASR]] [[Setup]], the Sequence defines the order of Dancers going counter-clockwise(CCW) around a Formation.

Starting at any point on the Formation, work CCW around the formation taking note of the boys and girls couple numbers. 

The difference between each step should always increment along the index range for them to be in-sequence.

Sequence is denoted by a number 1..4:

|Boys	          |Girls            |FASR Sequence |
|-----------------|-----------------|--------------|
|In sequence      |In sequence      |1|
|Out of sequence  |Out of sequence  |2|
|In sequence      |Out of sequence  |3|
|Out of sequence  |In sequence      |4|

1. Both Boys and Girls are "in sequence"
2. Both Boys and Girls are "out of sequence"
3. Boys are "in sequence", Girls are "out of sequence"
4. Boys are "out of sequence", Girls are "in sequence"

# Example
```
3G< 2G> 3B< 2B>

0B< 1B> 1G< 2G>

Starting from 3B (Boy from third couple) find [D]iffs for [B] and [G] couple [I]ndexes 
and see if they all increment by one.

BI BD GI GD
3     2
0  1  3  1
1  1  0  1
2  1  1  1
   1     1
   
```
