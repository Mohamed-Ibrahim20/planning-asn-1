we start this part by also creating a new domain and problem file. the first part is the simpler part where we define the domain knight. we add the predicates that are given since we are only allowed to use those. then we start defining the move action where the knight can move. we have to add its precondition and effect ourselves. after doing that. we will also need to add the effect for the knight moving. its the same idea for the king. but the difference is instead of 3 move types. we will have 2. 
the effect is more or less the same as the king as its a chess piece moving from one point to the other.

circling back to the precondition for moving. there are two moving styles. one step in the x axis and two in the y axis. or two steps in the y axis and one in the x axis. by adding them both in the precondition we will have covered the knight's movement.  also we can copy the not occupied part from king verbatim. 

understanding the language from the predicates. delta1 is the same as adjacfent as the same for 2 steps in y direction. 
delta2 is the same as 2 steps in the xaxis.
so its either adjacent in x and seperated by one in y so delta1 applies to x and 2 to y or the vice versa.

we can define the missing part of kngight movement as 
        (or
        (and
            (delta2 ?x1 ?x2) (delta1 ?y1 ?y2)
        )
        
        (and (delta1 ?x1 ?x2)(delta2 ?y1 ?y2)
        ))           
moving on to part 2 in probem definition. after creating the problem setting the domain to knight ( I had it as king since i copy paseted :) )


in the same method. we have to define the delta1and delta2 for all variables in the board.

using the image below 


![alt text](<ChatGPT Image Aug 31, 2026, 11_20_03 PM.png>)

For delta 2 Were the moves from the xaxis 
(delta2 x1 x3) (delta2 x3 x1)
(delta2 x2 x4) (delta2 x4 x2)
(delta2 x3 x5) (delta2 x5 x3)
(delta2 x4 x6) (delta2 x6 x4)
(delta2 x5 x7) (delta2 x7 x5)

and for the y axis. stopping on every y had the following
(delta2 y1 y3) (delta2 y3 y1)
(delta2 y2 y4) (delta2 y4 y2)
(delta2 y3 y5) (delta2 y5 y3)
(delta2 y4 y6) (delta2 y6 y4)
(delta2 y5 y7) (delta2 y7 y5)
(delta2 y6 y8) (delta2 y8 y6)

For delta1 
xaxis
        (delta1 x1 x2) (delta1 x2 x1)
        (delta1 x2 x3) (delta1 x3 x2)
        (delta1 x3 x4) (delta1 x4 x3)
        (delta1 x4 x5) (delta1 x5 x4)
        (delta1 x5 x6) (delta1 x6 x5)
        (delta1 x6 x7) (delta1 x7 x6)

yaxis
        (delta1 y1 y2) (delta1 y2 y1)
        (delta1 y2 y3) (delta1 y3 y2)
        (delta1 y3 y4) (delta1 y4 y3)
        (delta1 y4 y5) (delta1 y5 y4)
        (delta1 y5 y6) (delta1 y6 y5)
        (delta1 y6 y7) (delta1 y7 y6)
        (delta1 y7 y8) (delta1 y8 y7)



the solution would be ;
(move knight x1 y1 x3 y2)
(move knight x3 y2 x4 y4)
(move knight x4 y4 x6 y5)
(move knight x6 y5 x5 y7)
(move knight x5 y7 x7 y8)
; cost = 5 (unit cost)
