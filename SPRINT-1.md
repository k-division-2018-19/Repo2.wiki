## Name of the subsystem : User Authentication and Movement
## Building phase
## Fabrication Details: 
Base is covered using card sheet and the card sheet is designed so that it looks attractive.
## Base:
 For the base of the bot we have chosen metal chassy as it is stronger and sustainable. It can withstand the weight upto good level i.e, it can handle weight of heavy components. As it is light weight it does not disturb the other components and their functions in any manner. For the movement of the bot we have used 4 DC motors of 60 rpm each connected to 4 wheels of chassy. To give the commands to the bot we have used a bluetooth module and this module is controlled by android device(mobile) and MIT inventor app. And the DC motors are connected to two 2-channel relays. These DC motors help the bot to move front, back, left, right respectively. And then the relays are connected to Arduino mega 2560 for movement.
## Interaction Details:
## 1. Material Interaction:
 Components: metal chassy, Arduino mega 2560, 4 DC motors(60 rpm each),bluetooth module, two 2-channel relay, jumper wires,breadboard.
## 2. Data Interaction:
 Program uploaded in arduino IDE and by the app created using MIT inventor app, the commands are given to the bot to move.
The MIT app sends their signals to arduino mega 2560 through bluetooth. By the signals sent, arduino mega 2560 runs the program as per the commands given.
## 3.Energy Interaction:
 12 V battery is used to supply power to the DC motors and 5 V battery is used to supply power to arduino. 
## Program

int l1=32;                                                                                                    
int l2=33;                                                                                                 
int r1=45;                                                                                                        
int r2=44;                                                                                                               
void setup()                                                                                               
{                                                                                                                  
  pinMode(l1,OUTPUT);                                                                                                
  pinMode(l2,OUTPUT);                                                                                                      
  pinMode(r1,OUTPUT);                                                                                                 
  pinMode(r2,OUTPUT);                                                                                                      
}                                                                                                                 
                                                                                                                      
void loop() {                                                                                                          
  char data=Serial.read();                                                                                            
    if(data=='s')                                                                                                       
    {                                                                                                                      
      Serial.println("Forward");                                                                                         
      forward();                                                                                                        
      }                                                                                                                    
    else if(data=='w')                                                                                                      
    {                                                                                                                       
      Serial.println("Reverse");                                                                                     
      reverse();                                                                                                    
      }                                                                                                                    
    else if(data=='a')                                                                                                  
    {                                                                                                          
      Serial.println("LEFT");                                                                                             
      left();                                                                                                               
      }                                                                                                                 
    else if(data=='d')                                                                                                          
    {                                                                                                        
      Serial.println("Right");                                                                                          
      right();                                                                                                           
      }                                                                                                                           
                                                                                                                             
void forward()                                                                                                     
    {                                                                                                                       
      digitalWrite(l1,HIGH);                                                                                           
      digitalWrite(l2,LOW);                                                                                               
      digitalWrite(r1,HIGH);                                                                                                   
      digitalWrite(r2,LOW);                                                                                                  
      delay(100);                                                                                                     
      digitalWrite(l1,HIGH);                                                                                                                                                                                                                                                                        
      digitalWrite(l2,HIGH);                                                                                                                                                                                                                                     
      digitalWrite(r1,HIGH);                                                                                           
      digitalWrite(r2,HIGH);                                                                
    }
void reverse()
{
      digitalWrite(l1,LOW);                                                                                   
      digitalWrite(l2,HIGH);                                                                                       
      digitalWrite(r1,LOW);                                                                                           
      digitalWrite(r2,HIGH);                                                                                             
      delay(100);                                                                                                        
      digitalWrite(l1,HIGH);                                                                                          
      digitalWrite(l2,HIGH);                                                                                            
      digitalWrite(r1,HIGH);                                                                                     
      digitalWrite(r2,HIGH);                                                                                          
  }                                                                                                                  
void left()                                                                                                      
{                                                                                                                      
      digitalWrite(l2,LOW);                                                                                          
      digitalWrite(l1,HIGH);                                                                                            
      digitalWrite(r2,HIGH);                                                                                     
      digitalWrite(r1,LOW);                                                                                         
      delay(100);                                                                                                                
      digitalWrite(l1,HIGH);                                                                                             
      digitalWrite(l2,HIGH);                                                                                                         
      digitalWrite(r1,HIGH);                                                                                                  
      digitalWrite(r2,HIGH);                                                                                                        
  }                                                                                                                     
void right()                                                                                                          
{                                                                                                                                  
      digitalWrite(l2,HIGH);                                                                                                 
      digitalWrite(l1,LOW);                                                                                             
      digitalWrite(r2,LOW);                                                                                                                                                                                                   
      digitalWrite(r1,HIGH);                                                                                                                                                                                           
      delay(100);                                                                                                                                                                                                              
      digitalWrite(l1,HIGH);                                                                                                                                                                                                
      digitalWrite(l2,HIGH);                                                                                                                                                                                                                                
      digitalWrite(r1,HIGH);                                                                                     
      digitalWrite(r2,HIGH);                                                                                       
  }                                                                                                                     

## Photo of the subsystem
![base image](https://user-images.githubusercontent.com/47099146/57351935-4f7fb480-7181-11e9-9612-716db6e46d32.jpeg)

## Testing phase
## Functionality Test Report  
 After uploading the program in arduino mega 2560 and creating the app we tested whether our sprint is functioning as per required or not. When we commanded the bot using the buttons of MIT app, the bot was working exactly what was commanded as FORWARD->move front, REVERSE->move backwards, LEFT->move left, RIGHT->move right and hence we proceeded to our next sprint.
