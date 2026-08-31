# Part 2 

## 2.1 

Creating a pddl domain named `single-king-domain.pddl` . domain name `king` for a king moving in a 7,8 board alone. 
predicates are : 
        (at ?p ?x ?y)
        (adjacent ?y1 ?y2)
        (occupied ?x ?y)

with the action move having the following signature 
(:action move
      :parameters (?p ?x1 ?y1 ?x2 ?y2)
)      
we need to add the preconditions and effects to have the problem domain completed.

afterwards in 2. 
## 2.2
create the problem named `single-king-problem.pddl`  where the king starts from 1,1 
and we mark 7,7 and 6,7 occupeid.
final condition is to reach 7,8 

objects are defined from the problem as : 
```
(:objects
    king
    x1 x2 x3 x4 x5 x6 x7
    y1 y2 y3 y4 y5 y6 y7 y8
)
```

to complete the first part we need to continue the action move to have the correct  preconditions and effects that were defined in the lecture.
first we check where the piece is it and where its not occupied by using 
(at ?p ?x1 ?y1)
(not (occupied ?x2 ?y2))

then we use or and start to cover  horizontal moves, vertical moves and diagonal moves. 
to move to the right and left we would need the following functionalty

(and (= ?y1 ?y2) 
(adjacent ?x1 ?x2)
)

for vertical moves (up and down):
(and (= ?x1 ?x2)
(adjacent ?y1 ?y2)
)

for diagonal moves:
    (   and (adjacent ?x1 ?x2) 
        (adjacent ?y1 ?y2)
    )

lastly we define the effect 
where its an and of the following: 
not being at old position
moving to new position
occupying new position and not occupying old.

using the run command
```
PS C:\UT_PSRUU> python .\downward\fast-downward.py --alias lama-first C:\UT_PSRUU\planning-asn-1\part_2\simple-king-domain.pddl C:\UT_PSRUU\planning-asn-1\part_2\simple-king-problem.pddl
```

we get the following solution 
```
(move king x1 y1 x2 y1)
(move king x2 y1 x2 y2)
(move king x2 y2 x2 y3)
(move king x2 y3 x2 y4)
(move king x2 y4 x2 y5)
(move king x2 y5 x2 y6)
(move king x2 y6 x3 y6)
(move king x3 y6 x3 y7)
(move king x3 y7 x4 y7)
(move king x4 y7 x4 y8)
(move king x4 y8 x5 y8)
(move king x5 y8 x6 y8)
(move king x6 y8 x7 y8)
; cost = 13 (unit cost)

```