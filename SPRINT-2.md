## Name of the subsystem : Pick and Carry the Block
## Building Phase

## Fabrication Details
No fabrication is required as acrylin sheet is used to build the gripper, which picks the block. 

## Gripper
Acrylin sheet is bought to the gripper shape by laser cutting technique and for the movement of gripper two servo motors are used. These servo motors can rotate to 180° (maximum) and the ends of the gripper are covered by rubber insulating tube so as to pick the block firmly. Then the servo motors are connected to arduino mega 2560 by jumper wires and are controlled by the buttons of the  MIT inventor app. These servo motors helps the gripper to grab the block. The gripper and the arm part are joined together by using nuts and bolts. Then the bot carries the block to the castle location with the help of mechanism provided in sprint 1.

## Interaction details:
## 1.Material Interaction:
Components: Servo motors, acrylin sheet, Rubber insulating tube, Arduino mega 2560, jumper wires, nuts and bolts, breadboard,blocks.

## 2.Data Interaction:
Required program is uploaded in arduino IDE. The app created using MIT inventor app, commands the gripper to perform accordingly.The MIT app sends their signals to arduino mega 2560 through bluetooth. By the signals sent, arduino mega 2560 runs the program as per the commands given and hence gripper functions.

## 3.Energy Interaction:
For arduino mega 2560, a supply of 5 V is provided.

## Program

Servo s1,s2;                                                                                                     
int pos1=0;                                                                                                             
int pos2=180;                                                                                                      
{s1.attach(51);                                                                                                            
  s2.attach(50);                                                                                                       
  s1.write(pos1);                                                                                     
  s2.write(pos2);                                                                               
}                                                                                           

else if(data=='p')                                                                                               
  {Serial.println("PICK");                                                                                            
    pick();                                                                                                        
    }                                                                                                                   
  else if(data=='l')                                                                                               
  {Serial.println("LEAVE");                                                                                              
    leave();                                                                                                       
    }                                                                                                                 
                                                                                                              
void pick()                                                                                                            
{                                                                                                              
  pos1=pos1+5;                                                                                                        
  pos2=pos2-5;                                                                                                         
  s1.write(pos1);                                                                                                     
  s2.write(pos2);                                                                                                     
}                                                                                                              
                
void leave()                                                        
{                                                                            
  pos1=pos1-5;                                                                                 
  pos2=pos2+5;                                                                                             
  s1.write(pos1);                                                                                               
  s2.write(pos2);                                                                                                  
}                                                                                                             

## Photo of the subsystem
![gripper image](https://user-images.githubusercontent.com/47099146/57352152-1431b580-7182-11e9-9adc-e00efc8819d4.jpeg)

## Testing Phase
## Functionality Test Report
After uploading the program in arduino mega 2560 and creating the app, the sprint was tested and for that the following commands were given to the bot. When the HOLD button was pressed the two sides of the gripper moved towards each other and tried to hold the block and when the RELEASE button was pressed the two sides of the gripper moved apart from each other and tried to release the block. As our sprint was working as per requirement we proceeded to next sprint.