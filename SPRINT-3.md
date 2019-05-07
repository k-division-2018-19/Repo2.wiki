## Name of the subsystem : Place the Block Appropriately
## Building Phase
## Fabrication Details
No fabrication plan is required 

## Arm Part
Arm is made up of acrylin sheet and is supported by a rotatary part which is made up of foam sheet and acrylin sheet. The arm consists of 2 rectangular acrylin sheets with 4 holes on each, obtained by laser cutting technique. This rotatary part connects the base and the arm. One DC motor is mounted under the base for the rotatary part which helps it to rotate 360° and one DC motor is mounted to some height above the rotatary part for the arm so that it can rotate 360°. This height is maintained with the help of 4 nuts and bolts of M  ,  mm. These two DC motors are connected to two 2-channel relays and then the relays are connected to arduino mega 2560 through jumper wires for the movement. These DC motors helps the arm to move left, right, back, front accordingly. Hence with this movement the arm becomes capable to place the block and build the castle.

## Interaction details:
## 1.Material Interaction:
Components : Acrylin sheet, Foam sheet, 2 DC motors, 2 2-channel relays, nuts and bolts, jumper wires, arduino mega 2560, breadboard, blocks.

## 2.Data Interaction:
The required program is uploaded in Arduino IDE. The app created using MIT inventor app, commands the arm to work accordingly. The MIT app sends their signals to arduino mega 2560 through bluetooth. By the signals sent, arduino mega 2560 runs the program as per the commands given and hence arm works accordingly.

## 3.Energy Interaction:
For DC motors, a supply of 12 V and for arduino mega 2560, a supply of 5 V is provided.

## Program


## Photo of the subsystem

## Testing Phase
## Functionality Test Report
After uploading the program in arduino mega 2560 and creating the app we tested whether our sprint is functioning as per requirement or no. When we commanded the arm using the buttons of MIT app, the arm was working exactly what was commanded as ARM UP->move up, ARM DOWN->move down, ARM LEFT->move left, ARM RIGHT->move right and as it was the last sprint, we proceeded to the assembly part.
