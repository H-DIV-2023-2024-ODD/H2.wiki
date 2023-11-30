# # ## Need Statement:
A painting contractor needs a device which will help the manual painter to paint the walls of tall buildings to avoid the risk of accidental death.

### Question and Answer:
|Si.No|Questions|Answer|Objective/Function/Constraint/
|----|----|----|----|
|1|Should the machine be user friendly?|Yes|Objective|
|2|What should be the weight of the machine?|Less than 4 kgs|Constraint|
|3|Should there be monitoring or not?|yes|Objective|
|4|How much area should be covered while painting?|10feet|Constraint|
|5|Machine should be portable or fixed|portable |objective|
|6|Do you want it to use at night too?|yes|Function|
|7|How to mix the paint automatically or manually?|both|function|
|8|what should be the productivity of machine|4hrs|constraint|
|9|Should the machine be eco friendly?|yes|objective|
|10|What should be the width of the machine?|2feet|Constraitnt|
|11|What kind of walls shoould it paint?|Smooth|Objective|
|12|What others features should it have?|The machines handle should be stretchable should indicate after painting a definite area.|Function|
|13|Should the machine be automatic or manual?|Semi Automatic|Objective|
|14|What should be the budget?|Rs4000|Constraint|

## Basic Surveys and Requirements:
|Si. No.|Observation from surveys|Requirements|
|----|----|----|
|1|Productivity|The machine should work for atleast 4hrs|
|2|Weight of machine|Machine weight should not be more than 4kgs |
|3|Cost |minimum budget|
|4|light|must have led light|
|5|material| light weighted and eco friendly|
|6|mixing|it should have blades at the base to mix the colour|

## Identifying clients objectives
|Si.No.|Objectives|
|----|----|
|1|Machine should be semi autimatic|
|2|Machine should be eco friendly|
|3|Machines work should be monitored|
|4|Machine should paint all kinds of walls|
|5|Machine should be user friendly|
|6|Machine should be portable|
 
## Problem Definition version 1.1:
Design a semi automatic painting machine, which can paint all kinds of wall, whose work can be monitored on a screen,it should be portable and user friendly.

## Identify constraints:
|Si.No.|Constraints|
|----|----|
|1|Machine should be light weighted.|
|2|Machine should paint atleast for 4 hrs continuously.|
|3|Machine should cover an area of 10 feet.|
|4|Machine brush or roller should have a width of 2 feet.|
|5|Machines handles should be stretchable according to the labour need.|
|6|It must be made of non toxic material.|
|7|Machines budget should be within Rs4000.|
## Problem Definition version 1.2:
Design a semi automatic painting machine, which can paint all kinds of wall, whose work can be monitored on a screen,it should be portable and user friendly.Machine should be light weighted, should paint for 4hrs continuosly,should paint an area of 10 feet, brush aur roller should be of 2 feet, machine's handle should be stretchable, must be made of non toxic material and machines cost should not be more than Rs4000.


## Establish Functions
|Si. No. |Functions|
|----|----|
|1|Mix the paint|
|2|Sense the wall|
|3|Should light up in dark areas or at night|
|4|paint a definite area |
|5|should indicate after a definite time|

## Problem Definition version 1.3:
Design a semi automatic painting machine, which can paint all kinds of wall, whose work can be monitored on a screen ,it should be portable and user friendly .Machine should be light weighted, should paint for 4hrs continuously ,should paint an area of 10 feet, brush aur roller should be of 2 feet, machine's handle should be stretchable, must be made of non toxic material and machines cost should not be more than Rs4000.Machine should mix the paint and should provide light up in night and should indicate after painting a definite area for definite time.


# Identification of functions

|Functions from user Perspective| Functions from designer perspective|
|----|----|
|User friendly| Store the paint|
|Safety Measures| Mix the paint and customize|
||Sense the wall|
||Error detection and correction|
||Clean the wall|
||Light Up the Painting area|
||Transfer the paint on the wall|
||Adjustable painting speed|
||Paint the wall|
||Safety measures and maintenance|
||Real Time monitoring|
||Dry the Wall|
||Indicate Completion|


# Morphological chart

|Si. No.| Sub- functions| Means 1|Means 2|Means 3|
|----|----|----|----|----|
|1|Store The Paint| Cuboidal| Cylindrical| Circular flask|
|2|Cleaning or Drying| Fan| Blower| Brush|
|3|aterials used for Painting| Brush| Spray| Roller |
|4| Mix the Color| Spinner |Blades |Manual Labor|
|5|Sensors |Laser |Ultrasonic| Infrared|

# Functional Tree
 
|Paint Handling Unit| Painting Wall Unit| Paint Finishing Unit|
|----|----|----|
|Store The Paint| Painting Roller or brush should sense the wall| Blower or fan to dry the wall|
|Mix The Paint| Machine Should Sense The Wall | Self clean Brush or roller|
|Transfer the Paint towards Wall or brush| Light up Painting area| Indicate|
|| Blower to clean the wall| |
||Start Painting||
 
# Selection of Means for each concepts
|Sub functions| Concept 1| Concept2 | Concept3| Concept4|
|----|----|----|----|----|
|Store the paint| Cylindrical | Cuboidal | Circular Flask |Conical|
|Cleaning/ Drying| High Speed blower| Manual | Centrifugal Blower| Fan|
|Materials used for painting| Nozzle | Spray | Brush | Roller|
|Sensors| Infrared | Ultrasonic | Photoelectric| Lider|
|Mix the Color | Blades | Spinner| Manual Labor | Impeller |



#  Concept Designs

|Designer Name | Design|
|----|----|
|Rashmi||
| Sairaj ||
|Rakshita ||
|Anurag||


# Pugh Chart 

|Design Objectives| Weight| Design1| Design2| Design 3| Design 4|
|----|----|----|----|----|----|
|Safety|6| -| DATUM| - | +|
|Ease Of Use| 8| ++| DATUM| + | -|
|Portability| 7| 0| DATUM| 0| 0|
|Use Of standard Parts| 8| -| |DATUM| -| ++|
|Maintenance|6| +| DATUM| + |++|
|Cost| 9| ++| DATUM|++|+|
|Power Consumption|4|-|DATUM|+|0|
|Score(+)|| 40|| 36 |43|
|Score(-)|| 18|| 14| 8|
|Total||22|| 22|35|


# Justification  For Scores Given

|Design No.| Objectives| Scores Allocated| Justification for the Scores given|
|----|----|----|----|
|1|Power Consumption| -4|Much Of electrically Consumed|
|| Ease Of use| 16 | Because Nozzle used for painting|
||Portability|0| Same as the Datum|
||Maintenance|6|Its bit difficult to maintain because of its design|
||Cost|18| As many standard parts are used|
||Safety|-6| As no safety measures are present|
|2|Power Consumption| DATUM ||
||Ease Of Use| DATUM ||
||Portability| DATUM ||
||Maintenance| DATUM ||
||Cost| DATUM ||
||Safety|-6| As no safety measures are present|
|3|Power Consumption| 4 |It consumes Electricity|
||Ease Of Use| 8| As spray gun is used for painting|
||Portability| 0 | Same as the datum|
||Maintenance| 6 | It causes wear and tear as many standard parts are not used|
||Cost| DATUM |18|As many  standard parts are not used|
||Safety|-6| As no safety measures are present|
|4|Power Consumption| 0  | Same as Datum|
||Ease Of Use| -8 | Because of its heavyweight|
||Portability|  0| Same as Datum|
||Maintenance| 18 | As many standard parts are used it causes less wear and tear|
||Cost| 9 | Cost is high as many standard parts are used|
||Safety|-6| As no safety measures are present|

# Sub- Function interaction details

Subsystem list
|Si. No.| Subsystem|
|----|----|
|1|Paint Handling Unit|
|2|Painting Wall Unit|
|3|Paint Finishing Unit |



|Paint handling Unit| Painting Wall unit| Paint Finishing Unit|
|----|----|----|
|Spatial| Yes||
|Data| Yes||
|Material| Yes||


|Painting Wall unit| Paint handling Unit | Paint Finishing Unit|
|----|----|----|
|Spatial| ||
|Data| Yes| Yes|
|Material| | Yes|

| Paint Finishing Unit |Paint handling Unit| Painting Wall unit |
|----|----|----|
|Spatial| |Yes|
|Data| | |
|Material |||








