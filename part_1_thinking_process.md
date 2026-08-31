# Part 1 

## 1.1 
okay we keep everything the same. we modify domain to edit the following
effect of bake
dirty is true
add action of clean ( precondition of dirty. effect is not dirty)
resulting plan is 
(bake cake)  
(eat cake)  
(clean )  
(bake cake)

Running the command for fast downward on my device 
`
PS C:\UT_PSRUU> python .\downward\fast-downward.py --alias lama-first C:\UT_PSRUU\planning-asn-1\part_1\cake-complex-domain.pddl C:\UT_PSRUU\planning-asn-1\cake-problem.pddl
` 

The sas_plan is 
```
(bake cake)
(eat cake)
(clean )
(bake cake)
; cost = 4 (unit cost)
```



## 1.2 
expand the problem to have : 
1.pie , cookies
2. edit goal to be eaten cake , pie , cookies.


running the following command. 
`
PS C:\UT_PSRUU> python .\downward\fast-downward.py --alias lama-first C:\UT_PSRUU\planning-asn-1\part_1\cake-complex-domain.pddl C:\UT_PSRUU\planning-asn-1\part_1\cake-complex-problem.pddl
`
the sas_plan is 
``` 
(bake cake)
(eat cake)
(clean )
(bake cookies)
(eat cookies)
(clean )
(bake pie)
(eat pie)
; cost = 8 (unit cost)
```