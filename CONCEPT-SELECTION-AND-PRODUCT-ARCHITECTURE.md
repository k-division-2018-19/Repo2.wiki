Weights assigned to prioritized objectives

|Objective|Weightage|
|-|-|
|Stability|8|
|User friendly|6|
|Affordable|3|
|Efficiency|7|
|Maintenance|5|

# PUGH CHART
|Objective|Weightage|Design 1|Design 2|Design 3|Design 4|
|-|-|-|-|-|-|
|Stability|8|D|-|-|++|
|User friendly|6|D|+|-|+|
|Affordable|3|D|+|++|+|
|Efficiency|7|D|-|--|0|
|Maintenance|5|D|+|+|-|
|+Score| | |14|11|25|
|- Score| | |15|28|5|
|Total| | |-1|-17|20|
# JUSTIFICATION OF PUGH CHART
![](https://user-images.githubusercontent.com/47137598/53187540-61919280-3629-11e9-967f-f8f9a5a28a9a.PNG)
# SELECTED DESIGN
![WhatsApp Image 2019-03-26 at 14 38 24](https://user-images.githubusercontent.com/47099146/55617877-c1e02c00-57b2-11e9-9250-1c585ba1c72a.jpeg)

# CLUSTERING OF SUBSYSTEMS
(![nikita PNG](https://user-images.githubusercontent.com/47099146/55621385-f657e600-57ba-11e9-9098-2d123cb094d2.png))
![](https://user-images.githubusercontent.com/47137598/53192552-bf77a780-3634-11e9-928a-0598173789e5.PNG)



# LIST OF SUBSYSTEM
|SR.NO|SUBSYSTEM|
|-|-|
|1.|USER AUTHENTICATION|
|2.|PICK AND CARRY THE BLOCK|
|3.|PLACE THE BLOCK AT APPROPRIATE LOCATION|
|4.|RETURN TO THE INITIAL POSITION|
# SYSTEM INTERACTION TABLE
## SYSTEM INTERACTION 1
| |SUBSYSTEM 2|SUBSYSTEM 3|SUBSYSTEM 4|
|-|-|-|-|
|Energy interaction|YES|NO|NO|
|Data Interaction|YES|YES|YES|
|Material Interaction|NO|NO|NO|
|Spatial Interaction|NO|NO|NO|.

Subsystem 1 provides supply to the robot to perform subsystem 2 in form of electrical energy.

Subsystem 1 provides data(pattern) to subsystem 2.

Subsystem 1 provides data(pattern) to subsystem 3 so that robot can perform accordingly.

Subsystem 1 provides data(command) to subsystem 4 so that it can perform function.
 ## SYSTEM INTERACTION 2
| |SUBSYSTEM 1|SUBSYSTEM 3|SUBSYSTEM 4|
|-|-|-|-|
|Energy interaction|NO|NO|NO|
|Data Interaction|YES|NO|NO|
|Material Interaction|NO|YES|NO|
|Spatial Interaction|NO|YES|NO|.

Subsystem 2 takes data(pattern) from subsystem 1 and implements on it.

Subsystem 2 gives the material(blocks) to system 3.

Subsystem 2 & 3 are interrelated physically with each other.
## SYSTEM INTERACTION 3
| |SUBSYSTEM 1|SUBSYSTEM 2|SUBSYSTEM 4|
|-|-|-|-|
|Energy interaction|NO|NO|NO|
|Data Interaction|YES|NO|NO|
|Material Interaction|NO|YES|NO|
|Spatial Interaction|NO|YES|NO|.

Subsystem 3 takes data(pattern) from 1 to perform its task.

Subsystem 3 takes material(blocks) from subsystem 2 and is physically interrelated with it.
## SYSTEM INTERACTION 4
| |SUBSYSTEM 1|SUBSYSTEM 2|SUBSYSTEM 3|
|-|-|-|-|
|Energy interaction|NO|NO|NO|
|Data Interaction|YES|NO|NO|
|Material Interaction|NO|NO|NO|
|Spatial Interaction|NO|YES|NO|.

Subsystem 4 takes data(command) from subsystem 1 & performs task.

Subsystem 4 is interrelated to subsystem 2 physically as it has to move back to original place where blocks were kept.





