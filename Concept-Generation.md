# Automatic Petri-Plate loading machine
## List of Functions
1. Indication after one batch of plates is filled
1. Indication when media gets over
1. Fill with required amount of media 
1. Work on battery backup
## Function Tree
|S.No|Functions|Subfunctions|
|----|---------|------------|
|1.|Indication after one batch of plates is filled|Indicates when done|
| | |Shows Error if not working|
|2.|Indication when media gets over|Sense the amount of media left|
| | |Indicates when media gets over|
| | |Shows Error if not working|
|3.|Fill with required amount of media|Take plate|
| | |Sense plate|
| | |Pour required amount of media|
| | |Move the plate|
|4.|Work on battery backup|Store energy|
| | |Use stored energy when required|
## Morphological Chart
|S.No|Subfunctions|Means 1|Means 2|Means 3|Means 4|
|----|------------|-------|-------|-------|-------|
|1.|Indicates when done|Buzzer|Display message|Light indication|Voice notification|
|2.|Error message|Display message|Voice notification|Buzzer|Light indication|
|3.|Indicates when media is over|Light indication|Voice notification|Buzzer|Display message|
|4.|Take Plate|Robotic arm|vertical pipe|centrifuges| |
|5.|Sense Plate|Infrared sensors|Proximity sensors|Photoelectric sensors| |
|6.|Sense Media|Proximity sensors|Photoelectric sensors|Infrared sensors| |
|7.|Pouring the media|Vertical pipe|Cylindrical pipe (with nozzle)| | |
|8.|Move Plate|Conveyer belt|Rotatory system|Slider| |
|9.|Storing and using energy|Invertor|Stand by UPS|UPS|APC|
## Generated Concepts
