### Left Shoe
``` C++
//defining ultrasonic sensors 
const int LSonicEcho = 22;
const int LSonicTrig = 23;

const int MSonicEcho = 24;
const int MSonicTrig = 25;

const int RSonicEcho = 26;
const int RSonicTrig = 27;

const int Far1 = 91;

const int LClose1 = 11;
const int MClose1 = 21;
const int RClose1 = 31;
const int all1 = 41;
const int LM1= 71;
const int RM1 = 61;
const int RL1 = 51;

//defining sensitivity switch 
const int SWL1 = 37;
 
long Ldur1;
long Mdur1;
long Rdur1;

#include <SPI.h>
#include <nRF24L01.h>
#include <RF24.h>
RF24 radio(7, 8); // CE, CSN
const uint64_t pipes[3] = { 0xF0F0F0F0E1LL, 0xF0F0F0F0E2LL, 0xF0F0F0F0E3LL };
void setup() {
  Serial.begin(9600);
  radio.begin();
  radio.openWritingPipe(pipes[1]);
  
  pinMode(LSonicTrig,OUTPUT);
  pinMode(MSonicTrig,OUTPUT);
 
  pinMode(LSonicEcho,INPUT);
  pinMode(MSonicEcho,INPUT);
  
  pinMode(RSonicTrig,OUTPUT);
  pinMode(RSonicEcho,INPUT);

  pinMode(SWL1, INPUT);
 

}

void loop() {

  digitalWrite(LSonicTrig,LOW);
  delayMicroseconds(2);
  digitalWrite(LSonicTrig,HIGH);
  delayMicroseconds(10);
  digitalWrite(LSonicTrig,LOW);
  Ldur1 = pulseIn(LSonicEcho,HIGH);
  
  digitalWrite(MSonicTrig,LOW);
   delayMicroseconds(2);
  digitalWrite(MSonicTrig,HIGH);
  delayMicroseconds(10);
  digitalWrite(MSonicTrig,LOW);
  Mdur1 = pulseIn(MSonicEcho,HIGH);
  
  digitalWrite(RSonicTrig,LOW);  
  delayMicroseconds(2);
  digitalWrite(RSonicTrig,HIGH);
  delayMicroseconds(10);
  digitalWrite(RSonicTrig,LOW);
  Rdur1 = pulseIn(RSonicEcho,HIGH);

//if statement for short sensitivity 
 if (digitalRead(SWL1) == LOW){


  if(Ldur1 < 500 && Mdur1 < 500 && Rdur1 < 500)
  {

    radio.write(&all1, sizeof(all1));
    delay(50);
  }

  else if(Ldur1 < 500 && Mdur1 < 500)
  {
    radio.write(&LM1, sizeof(LM1)); 
    delay(50);
    
  }
  

  else if(Ldur1 < 500 && Rdur1 < 500)
  {
    radio.write(&RL1, sizeof(RL1));
    delay(50);
  }

  else if(Mdur1 < 500 && Rdur1 < 500)
  {
    radio.write(&RM1, sizeof(RM1)); 
    delay(50);

  }
  
  else if(Ldur1 < 500){
     radio.write(&LClose1, sizeof(LClose1));
     delay(50);

  }
  else if(Mdur1 < 500){     
     radio.write(&MClose1, sizeof(MClose1));
     delay(50);

  }
  else if(Rdur1 < 500){
      radio.write(&RClose1, sizeof(RClose1));
      delay(50);

  }
  else{
      radio.write(&Far1, sizeof(Far1));
      delay(50);

  }
 }
  
//if statement for long sensitivity 
 if (digitalRead(SWL1)  == HIGH){
  if(Ldur1 < 1000 && Mdur1 < 1000  && Rdur1 < 1000)
  {
    radio.write(&all1, sizeof(all1));
    delay(50);
  }

  else if(Ldur1 < 1000 && Mdur1 < 1000)
  {
    radio.write(&LM1, sizeof(LM1)); 
    delay(50);

  }
  

  else if(Ldur1 < 1000  && Rdur1 < 1000)
  {
    radio.write(&RL1, sizeof(RL1));
    delay(50);
  }

  else if(Mdur1 <1000 && Rdur1 <1000)
  {
    radio.write(&RM1, sizeof(RM1)); 
    delay(50);

  }
  
  else if(Ldur1 < 1000){
     radio.write(&LClose1, sizeof(LClose1));
     delay(50);

  }
  else if(Mdur1 < 1000){
     radio.write(&MClose1, sizeof(MClose1));
     delay(50);

  }
  else if(Rdur1 < 1000){
      radio.write(&RClose1, sizeof(RClose1));
      delay(50);

  }
  else{
      radio.write(&Far1, sizeof(Far1));
      delay(50);

  }
  }
}
```

### Right Shoe
``` C++

//defining ultrasonic sensors 
const int LSonicEcho = 22;
const int LSonicTrig = 23;
int SWR1 = 34;
const int MSonicEcho = 24;
const int MSonicTrig = 25;

const int RSonicEcho = 26;
const int RSonicTrig = 27;

const int Far2 = 92;

const int LClose2 = 12;
const int MClose2 = 22;
const int RClose2 = 32;
const int all2 = 42;
const int LM2 = 72;
const int RM2 = 62;
const int RL2 = 52;
 
long Ldur2;
long Mdur2;
long Rdur2;

#include <SPI.h>
#include <nRF24L01.h>
#include <RF24.h>
RF24 radio(7, 8); // CE, CSN
const uint64_t pipes[3] = { 0xF0F0F0F0E1LL, 0xF0F0F0F0E2LL, 0xF0F0F0F0E3LL };
void setup() {
  radio.begin();
  radio.openWritingPipe(pipes[2]);
  
  pinMode(LSonicTrig,OUTPUT);
  pinMode(MSonicTrig,OUTPUT);
 
  pinMode(LSonicEcho,INPUT);
  pinMode(MSonicEcho,INPUT);
  
  pinMode(RSonicTrig,OUTPUT);
  pinMode(RSonicEcho,INPUT);
  pinMode(SWR1, INPUT);

}

void loop() {
  digitalWrite(LSonicTrig,LOW);
  delayMicroseconds(2);
  digitalWrite(LSonicTrig,HIGH);
  delayMicroseconds(10);
  digitalWrite(LSonicTrig,LOW);
  Ldur2 = pulseIn(LSonicEcho,HIGH);
  
  digitalWrite(MSonicTrig,LOW);
   delayMicroseconds(2);
  digitalWrite(MSonicTrig,HIGH);
  delayMicroseconds(10);
  digitalWrite(MSonicTrig,LOW);
  Mdur2 = pulseIn(MSonicEcho,HIGH);
  
  digitalWrite(RSonicTrig,LOW);  
  delayMicroseconds(2);
  digitalWrite(RSonicTrig,HIGH);
  delayMicroseconds(10);
  digitalWrite(RSonicTrig,LOW);
  Rdur2 = pulseIn(RSonicEcho,HIGH);
  
  //if statement for short sensitivity 
  if(digitalRead(SWR1) == LOW){
  if(Ldur2 <500 && Mdur2 <500 && Rdur2 <500)
  {
    radio.write(&all2, sizeof(all2));
    delay(50);
  }

  else if(Ldur2 <500 && Mdur2 <500)
  {
    radio.write(&LM2, sizeof(LM2)); 
    delay(50);

  }

  else if(Ldur2 <500 && Rdur2 <500)
  {
    radio.write(&RL2, sizeof(RL2));
    delay(50);
  }

  else if(Mdur2 <500 && Rdur2 <500)
  {
    radio.write(&RM2, sizeof(RM2)); 
    delay(50);

  }
  
  else if(Ldur2 < 500){
     radio.write(&LClose2, sizeof(LClose2));
     delay(50);

  }
  else if(Mdur2 < 500){
     radio.write(&MClose2, sizeof(MClose2));
     delay(50);

  }
  else if(Rdur2 < 500){
      radio.write(&RClose2, sizeof(RClose2));
      delay(50);

  }
  else{
      radio.write(&Far2, sizeof(Far2));
      delay(50);

  }
  }

   //if statement for long sensitivity 
  if(digitalRead(SWR1) == HIGH){
  if(Ldur2 <1000 && Mdur2 <1000 && Rdur2 <1000)
  {
    radio.write(&all2, sizeof(all2));
    delay(50);
  }

  else if(Ldur2 <1000 && Mdur2 <1000)
  {
    radio.write(&LM2, sizeof(LM2)); 
    delay(50);

  }

  else if(Ldur2 <1000 && Rdur2 <1000)
  {
    radio.write(&RL2, sizeof(RL2));
    delay(50);
  }

  else if(Mdur2 <1000 && Rdur2 <1000)
  {
    radio.write(&RM2, sizeof(RM2)); 
    delay(50);

  }
  
  else if(Ldur2 < 1000){
     radio.write(&LClose2, sizeof(LClose2));
     delay(50);

  }
  else if(Mdur2 < 1000){
     radio.write(&MClose2, sizeof(MClose2));
     delay(50);

  }
  else if(Rdur2 < 1000){
      radio.write(&RClose2, sizeof(RClose2));
      delay(50);

  }
  else{
      radio.write(&Far2, sizeof(Far2));
      delay(50);

  }
  }
}
```

### Belt
``` C++

//defining which sensor correlates to which shoe and sensor (L for left, R for right)
const int LRed = 27;
const int LYellow = 25;
const int LGreen = 23;

const int RRed = 26;
const int RYellow = 24;
const int RGreen = 22;

//accelerometer 
long xAccelRaw, yAccelRaw, zAccelRaw;
float xAccelNormal, yAccelNormal, zAccelNormal;

#include <SPI.h>
#include <nRF24L01.h>
#include <RF24.h>
#include <Wire.h>
RF24 radio(7, 8); // CE, CSN
const uint64_t pipes[3] = { 0xF0F0F0F0E1LL, 0xF0F0F0F0E2LL, 0xF0F0F0F0E3LL };

int text1, text2; 

void setup() {
  Serial.begin(9600);
  Wire.begin();
  
//  Wire.beginTransmission(0b1101000);
//  Wire.write(107);
//  Wire.write(0b10000000);
//  Wire.endTransmission();
//  delay(100);
//  
//  Wire.beginTransmission(0b1101000);
//  Wire.write(104);
//  Wire.write(0b00000111);
//  Wire.endTransmission();
//  delay(100);
  
  //Let's set up the MPU to wake up
  Wire.beginTransmission(0b1101000); //Slave address. LSB 0 because AD0 pulled to ground.
  Wire.write(107); //Access Power Management register because device automatically comes in sleep mode
  Wire.write(0b00000000); //Turn off sleep mode and sets internal oscillator as clock source.
  Wire.endTransmission();

  //Configure sensitivity of Gyroscope
  Wire.beginTransmission(0b1101000); //Slave address
  Wire.write(27); //Gyrscope configuration register
  Wire.write(0b00000000); //Range of +- 250 degrees per second.
  Wire.endTransmission();
  
  //Configure sensitivity for Accelerometer
  Wire.beginTransmission(0b1101000); //Slave address
  Wire.write(28); //Accelerometer configuration register
  Wire.write(0b00000000); //Range of +-2g
  Wire.endTransmission();


  
  radio.begin();
  radio.openReadingPipe(1, pipes[1]);
  radio.openReadingPipe(2, pipes[2]);  
  radio.startListening();
  
  pinMode(LRed, OUTPUT);
  pinMode(LYellow, OUTPUT);
  pinMode(LGreen, OUTPUT);
  
  pinMode(RRed, OUTPUT);
  pinMode(RYellow, OUTPUT);
  pinMode(RGreen, OUTPUT);

  
}
void loop() 
{
  delay(150);
  getAcceleration();
  normalizeValues();
  
  
  if (radio.available()) {
    
    
    radio.read(&text1, sizeof(text1));
    radio.read(&text2, sizeof(text2));
      
      digitalWrite(LRed, LOW); 
      digitalWrite(LYellow, LOW); 
      digitalWrite(LGreen, LOW); 
      digitalWrite(RRed, LOW); 
      digitalWrite(RYellow, LOW); 
      digitalWrite(RGreen, LOW); 

    if(abs(zAccelNormal) >.5 || abs(yAccelNormal) > .5)
    {
      

    //Tran1 All
    if(text1 == 41){
      digitalWrite(LGreen, HIGH);
      digitalWrite(LYellow, HIGH);
      digitalWrite(LRed, HIGH);
      Serial.print("l");
      delay(300); 

    }
    // Tran2 All
    else if(text2 == 42){
      digitalWrite(RGreen, HIGH);
      digitalWrite(RYellow, HIGH);
      digitalWrite(RRed, HIGH);
      Serial.print("r");
      delay(300); 

    }
    
    // Tran1 RL
    else if(text1 == 51){
      digitalWrite(LRed, HIGH);
      digitalWrite(LGreen, HIGH);
      Serial.print("l");
      delay(300); 

    }
    
    // Tran2 RL
    else if(text2 == 52){
      digitalWrite(RRed, HIGH);
      digitalWrite(RGreen, HIGH);
      Serial.print("r");
      delay(300); 

    }
    
    // Tran1 RM
    else if(text1 == 61){
      digitalWrite(LGreen, HIGH);
      digitalWrite(LYellow, HIGH);
      Serial.print("l");
      delay(300); 

    }
    
    // Tran2 RM
    else if(text2 == 62){
      digitalWrite(RGreen, HIGH);
      digitalWrite(RYellow, HIGH);
      Serial.print("r");
      delay(300); 

    }
    // Tran1 LM
    else if(text1 == 71){
      digitalWrite(LRed, HIGH);
      digitalWrite(LYellow,HIGH);
      Serial.print("l");
      delay(300); 

    }
    
    // Tran2 LM
    else if(text2 == 72){
      digitalWrite(RRed, HIGH);
      digitalWrite(RYellow,HIGH);
      Serial.print("r");
      delay(300); 

    }
    
    // Tran1 L
    else if(text1 == 11){
      digitalWrite(LRed, HIGH); 
      Serial.print("l");
      delay(300); 

    }

    // Tran2 L
    else if(text2 == 12){
      digitalWrite(RRed, HIGH); 
      Serial.print("r");
      delay(300); 

    }

    // Tran1 M
    else if(text1 == 21){
      digitalWrite(LYellow, HIGH);
      Serial.print("l");
      delay(300); 

    }
    
    // Tran2 M
    else if(text2 == 22){
      digitalWrite(RYellow, HIGH);
      Serial.print("r");
      delay(300); 

    }
    // Tran1 R
    else if(text1 == 31){
      digitalWrite(LGreen, HIGH);
      Serial.print("l");
      delay(300);   
    }

    // Tran2 R
    else if(text2 == 32){
      digitalWrite(RGreen, HIGH);
          Serial.print("r");
        delay(300); 

    }
    // Tran Nothing
    else{
      digitalWrite(LRed, LOW); 
      digitalWrite(LYellow, LOW); 
      digitalWrite(LGreen, LOW); 
      digitalWrite(RRed, LOW); 
      digitalWrite(RYellow, LOW); 
      digitalWrite(RGreen, LOW); 
      Serial.print("n");
    }
  }

  }
}


void getAcceleration()
{
  Wire.beginTransmission(0b1101000); //Begin I2C communication
  Wire.write(59); //Begin communication with accelerometer values register
  Wire.endTransmission();
  Wire.requestFrom(0b1101000, 6); // Requesting accelerometer data from registers 59-64
  while(Wire.available() < 6)    //Wait until all 6 registers have transmitted the data
  {
        Serial.println(Wire.available());
  }

  xAccelRaw = Wire.read() <<8 | Wire.read(); //Put x axis accelerometer value back together (16 bits)
  yAccelRaw = Wire.read() <<8 | Wire.read();// Put y accelerometer value back together
  zAccelRaw = Wire.read() <<8 | Wire.read(); //Z accelerometer value

}

void normalizeValues()
{
  xAccelNormal = (xAccelRaw / 16384.0); //Converts it to G's. The divisor depends on the range of the measurements selected (+-2g)
  yAccelNormal = (yAccelRaw / 16384.0);
  zAccelNormal = (zAccelRaw / 16384.0);
}
```
### Bluetooth Phone App
[[https://github.com/ShifanLuo/ECE387-Group-Final/blob/master/phone1.PNG]]
[[https://github.com/ShifanLuo/ECE387-Group-Final/blob/master/phone2.PNG]]