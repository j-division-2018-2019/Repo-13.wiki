# Design selection and product architecture
## Clustering of subsystems:
![](https://user-images.githubusercontent.com/47131203/53191529-0f08a400-3632-11e9-8dc2-31ee76f7039d.png)
## Weight assigned to Objectives
Objectives|Weightage
----------|---------
Stability|7
Automated|6
Safety| 8
Portability|5
## PUGH Chart
Objective| Weightage| Design 1| Design 2| Design 3| Design 4
---------|----------|---------|---------|---------|---------
Stability| 7| ++ |  +  | Datum  | 0 
Automated| 6| + | 0 | Datum  | -
Safety | 8| ++ | 0 | Datum | 0
Portability| 5| 0| ++| Datum| +
 +Score | - | 36 | 17 | Datum | 5
 -Score  | - | 0| 0 | Datum | -6
 Total| -| 36| 18 | Datum | -1
## Justification
Design No.| Objective | Score | Justification
----------|-----------|-------|---------------
1.| Stability| 14| The sliding mechanism is firm and suitable for heavy payload.
1.| Automated| 6| Comparatively the model has better mechanism with same controls.
1.| Safety | 16| Since a mechanical arm and the sliding mechanism is used , payload is transported safely.
1.| Portability| 0| 
2.| Stability | 7| Single actuator movement provides satisfactory stability.
2.| Automated| 0| 
2.| Safety | 0 | 
2.| Portability| 10| The dimensions are pretty small for a machine and can be  considered portable.
3.| Stability| -| Datum
3.| Automated| - | Datum
3.| Safety | - |Datum
3.| Portability| - | Datum
4.| Stability | 0|
4.| Automated| -6| A two arm mechanism is not sturdy but demands equal controls as other Designs. 
4.| Safety | 0|
4.| Portability | 5 | With less arms comes more Portability.
## Selected Design
![](https://user-images.githubusercontent.com/47131203/52986493-c7a9ca00-341d-11e9-9e03-af374ae89bb3.jpg)
## Identified list of Subsystems 
SI.no| Subsystem name
-----|---------------
1.| Pick and place with movement system
2.| Obstruction detection and Notification system 

Types of Interactions :

Material Interaction : Solids , liquids and gases that flow from one sub system to next.

Energy Interaction : Energies that must be transmitted or shielded between sub systems.

Data Interaction : Signals (tactile , acoustic , electrical , visual , etc ) that must be processed from one sub system to the next.

Spatial Interaction : Geometrical dimensions , degrees of freedom , tolerances and constraints that must be maintained between the sub system.

subsystem:Pick and place with movement system

** | Movement subsystem | obstruction detection | notification
---|--------------------|-----------------------|------------
Energy interaction | Yes    | No     | No     
Data interaction |  Yes  | No    | No    
material interaction |  Yes  | No    | No    
spatial interaction |  Yes  | No    | No    

When the lifting subsystem is used there is heavy co-relation on all interaction levels with the movement subsystem.


Movement subsystem:

** | lifting subsystem | obstruction detection | notification
---|--------------------|-----------------------|------------
Energy interaction |  No  |   No  |   No  
Data interaction | No   |  Yes   |    Yes 
material interaction |No    | No   | No    
spatial interaction |  No  |  No   |    No 

The movement subsystem takes data inputs from obstruction detection subsystem and gives data output to notification subsystem.

Obstruction detection subsystem:

** | lifting subsystem | Movement subsystem | notification
---|--------------------|-----------------------|------------
Energy interaction |NO    |  NO   | NO    
Data interaction |  NO  |  Yes   | No    
material interaction | NO   |  NO   | NO     
spatial interaction |  NO  |   NO  |  NO
   
The obstruction detection system gives data input to the movement system about obstacles.

Notification subsystem:

** | lifting subsystem | obstruction detection | Movement subsystem
---|--------------------|-----------------------|------------
Energy interaction |  NO  |NO     |  NO   
Data interaction |  NO  |    YES |     YES
material interaction | NO   | NO    |    NO 
spatial interaction |   NO |   NO  |     NO

The notification system is basically data based and works by receiving signals from obstruction and movement system

Component Hierarchy:

Subsystems | components
-----------|------------
 Lifting subsystem |
 Movement subsystem |
 obstruction detection |
 Notification  |