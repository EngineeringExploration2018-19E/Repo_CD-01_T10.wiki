 ## Program in Arduino
#include<Servo.h>


#include <Stepper.h>


#include<Stepper.h>


#include<Stepper.h>


const int stepsPerRevolution = 500;


const int stepsPer2Revolution = 10;


const int stepsPer3Revolution = 10;


Stepper myStepper(stepsPerRevolution, 8, 9, 10, 11);


Stepper myStepper2 (stepsPer2Revolution, 5,4,3,2);


Stepper myStepper3(stepsPer3Revolution,5,4,3,2);


Servo servo;


void setup() {myStepper.setSpeed(20);


   
  Serial.begin(9600);


 myStepper2.setSpeed(100);


  
  Serial.begin(9600);



   myStepper3.setSpeed(500);


  Serial.begin(9600);


  
servo.attach(7);


servo.write(0);


delay(500);


}



void loop() 


  // put your main code here, to run repeatedly:
{servo.write(90);


delay(100);


Serial.println("clockwise"); 


myStepper.step(stepsPerRevolution);


  delay(1000);


  myStepper2.step(stepsPer2Revolution);


  delay(1000);


   Serial.println("counterclockwise");


  myStepper.step(-stepsPerRevolution);


  delay(1000);


  myStepper2.step(-stepsPer2Revolution);


  delay(1000);


    myStepper2.step(-stepsPer2Revolution);


  delay(1000);

 
   Serial.println("clockwise"); 


myStepper.step(stepsPerRevolution);


  delay(1000);


  myStepper2.step(stepsPer2Revolution);


  delay(1000);

 
  Serial.println("counterclockwise");


   myStepper3.step(-stepsPer3Revolution);


  delay(10);
  
Serial.println("clockwise");


   myStepper3.step(stepsPer3Revolution);


  delay(10);


  Serial.println("counterclockwise");


   myStepper3.step(-stepsPer3Revolution);


  delay(10);


  Serial.println("clockwise");


  myStepper2.step(stepsPer2Revolution);


  delay(1000);


  Serial.println("counterclockwise");


  myStepper2.step(-stepsPer2Revolution);


  delay(1000);


  Serial.println("clockwise");


  myStepper2.step(stepsPer2Revolution);


  delay(1000);


  myStepper2.step(stepsPer2Revolution);


  delay(1000);


  Serial.println("clockwise");


   myStepper3.step(stepsPer3Revolution);


  delay(10);


  Serial.println("counterclockwise");


   myStepper3.step(-stepsPer3Revolution);


  delay(10);
  

Serial.println("clockwise");


   myStepper3.step(stepsPer3Revolution);


  delay(10);


  Serial.println("counterclockwise");


   myStepper3.step(-stepsPer3Revolution);


  delay(10);


  Serial.println("clockwise");


   myStepper3.step(stepsPer3Revolution);


  delay(10);


  Serial.println("counterclockwise");


   myStepper3.step(-stepsPer3Revolution);


  delay(10);


  Serial.println("clockwise");


   myStepper3.step(stepsPer3Revolution);


  delay(10);


  Serial.println("counterclockwise");


   myStepper3.step(-stepsPer3Revolution);


  delay(10);


  Serial.println("clockwise");


   myStepper3.step(stepsPer3Revolution);


  delay(5);


  Serial.println("counterclockwise");


   myStepper3.step(-stepsPer3Revolution);


  delay(5);


 Serial.println("counterclockwise");


  myStepper.step(-stepsPerRevolution);


  delay(10);


   myStepper3.step(-stepsPer3Revolution);


  delay(10);


  Serial.println("clockwise"); 


  myStepper.step(stepsPerRevolution);


  delay(1000);


servo.write(90);


delay(500);


  servo.write(0);


delay(100);


  Serial.println("counterclockwise");


  myStepper.step(-stepsPerRevolution);


  delay(1000);


   myStepper2.step(-stepsPer2Revolution);


  delay(1000);
   
  servo.write(90);


delay(1000);


Serial.println("counterclockwise");


  myStepper.step(-stepsPerRevolution);


  delay(1000);


     myStepper.step(-stepsPerRevolution);


  delay(1000);

} 