# Finalized Design 




## Design Idea 1

![Design Idea 1](https://github.com/f-division-2019-2020-odd/Repo-13/blob/master/IMG20190930075156.jpg?raw=true)










## Identified and prioritized objectives

|Sl.no|objectives|
|--|--|
|1.|Cost effective|
|2.|Portable|
|3.|User friendly|
|4.|Automatic|





## Weightage for the stated objectives


|Sl.no|objective|weightage|
|--|--|--|
|1.|Cost effective|08|
|2.|portable|06|
|3.|user friendly|05|
|4.|automatic|03|





## PUGH chart


|Sl.no|Objectives|Design idea 1|Design idea 2|Design idea 3|Design idea 4|
|--|--|--|--|--|--|
|1.|Cost effective|Datum|-|-|-|
|2.|portable|Datum|+|-|-|
|3.|user friendly|Datum|0|0|0|
|4.|automatic|Datum|-|0|+|
||+ score|0|9|0|3|
||- score|0|-11|14|14|
||total|0|-2|-14|-11|







## Justifications


| Design idea |objective|score given|Justification|
|--|--|--|--|
|1.|cost effective|0|The machine is cost effective compared to others because of the linkage mechanism that is being used|
||portable|0|As the machine does not contain any kind of structure so it is to move the machine from one place to another|
||user friendly|0|The machine is not complex to operate and can be used by everyone|
||automatic|0|This design includes all the automatic functions required for a machine to operate|

|Design idea|objective|score given|Justification|
|--|--|--|--|
|2.|cost effective|-8|this design is not that cost effective as compared to previous design because it includes crank mechanism which is expensive to fit |
||portable|+6|This design is small in size as compared to others so it can be easily moved from one place to another|
||user friendly|0|This design is not as user friendly as others because its working is primarily based on crank mechanism and if anyone of the cranks stopped working then the whole machine could fail|
||automatic|-3|The automatic functions that has to be included in this design are very much complex hence it is not as automatic as other designs|



|Design name|objectives|score given|justification|
|--|--|--|--|
|3.|cost effective|-8|As this design includes gear mechanism so one has to take care of individual gears and their drives very carefully|
||portable|-6|as this design includes Gear mechanism so it becomes very difficult to port the machine because there are chances of gears and the structures getting damaged|
||user friendly|0|This design is user friendly as in this design we can include what the user wants because it has gear mechanism which can constructed easily |
||automatic|0|The design can include all the automatic functions as per the users requirements|


|Design name|objective|score given|justification|
|--|--|--|--|
|4.|cost effective|-8|This last design has two opposite rotating motors so as to crush the cups so it becomes very essential to program both the motors so that they can rotate properly |
||portable|-6|As this design has motors which are constantly rotating it becomes very difficult for the designer to make this design a portable one|
||user friendly|0|the user may face issues while using this machine because of its complex architecture |
||automatic|+3|The one advantage of the machine is it has all the automatic functions a user may need while crushing the cups|










## Clustering of sub-functions and functions

![clustering](https://github.com/f-division-2019-2020-odd/Repo-13/blob/master/Clustring.png?raw=true)










![Glass box final](https://github.com/f-division-2019-2020-odd/Repo-13/blob/master/Glass%20box%20final.png?raw=true)




## Identified List of sub-systems

|Sl.no|Sub-systems|
|--|--|
|1.|Intake of cups|
|2.|Indications|
|3.|Dispensing of cups|




## System Interactions details



### 1.Energy interactions :-


The energy which is needed for the working of machine is Electrical energy.So an electric motor converts electricity to mechanical power.The moving parts in a machine can be rotating(rotating machines) or linear
(linear machines).In the process of crushing of cups using a cup crusher electrical energy is converted into mechanical energy.Rotational motion of the motors is directly converted  transnational motion of Linkage bar.


### 2.Material interactions :-


In the crusher we are crushing plastic cups.Initially they  will be present in their proper size but once they are crushed their volume will reduce,but not their state.So after crushing only the size of the cup is going to reduce.So there is no change in the state of from one subsystem to another.


### 3.Data interactions :-


The machine includes functions such as displaying the number of crushed cups to the user alerting the user if their is any problem arises while crushing and number of cups dispensed.If all these data has to reach user then they must be processed from one subsystem to another.



### 4.Spatial interactions :-


The proper dimensions of the machine which includes its height,length and breadth has to designed properly.And the working of the model from first subsystem to last subsystem needs to be handled perfectly.The payload of the and ability to work in different conditions must be maintained in the subsystems.




### Subsystem-01
### Intake of cups
 

|**Interaction**|**Indications**|**Dispensing of cups**|
|--|--|--|
|Energy interaction|Yes|Yes|
|Data interaction|Yes|Yes|
|Material interaction|Yes|No|
|Spatial interaction|Yes|Yes|


In the Design or prototype of the finalized machine initially the electrical energy is converted into mechanical energy.
A motor converts the rotational motion into transnational motion of linkage mechanism.The machine works according to the functions provided.After being crushed the volume of the cups will be reduced and they they will move onto the Output conveyor and will be dispensed.So all the subsystems are inter connected and inter related to each other.


### Subsystem-02
### Indications


|**Interaction**|**Intake of cups**|**Dispensing of cups**|
|--|--|--|
|Energy interaction|No|Yes|
|Data interaction|No|Yes|
|Material interaction|Yes|Yes|
|Spatial interaction|No|Yes|

So in this mode of subsystem there no way interaction between the user and indications to be done by the machine.Because 
the whole work is now of the sensor which gives the counts the number of cups crushed and displays this with the help of 
a digital display which is located near the storage for the un-crushed cups.


### Subsystem-03
### Dispensing of cups

|**Interaction**|**Intake of cups**|**Indications**|
|--|--|--|
|Energy interaction|No|Yes|
|Data interaction|No|Yes|
|Material interaction|Yes|No|
|Spatial interaction|No|No|


Here the machine will automatically dispense the crushed cups with the help of output conveyor which will be located below the crusher and it will dispense the crushed cups into a container.The user will get the count of crushed cups on the digital display.




## Components Hierarchy


|SL NO|Components|Approx cost|
|--|--|--|
|1.|Arduino mega 2560|900/-|
|2.|Dc motors|450/-|
|3.|Wooden boards|500/-|
|4.|Conveyor belts|300/-|
|5.|Storage container|100/-|
|6.|LED display|150/-|
|7.|Sensors|200/-|
|8.|Linkage bars|400/-|
|9.|Battery|500/-|
|10.|Other parts|500/-|

|Approx total cost|
|--|
|4000/-|


