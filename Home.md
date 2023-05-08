Welcome to the TEJ3-4M---Engineering-Project wiki!

Day 1 copy pasted from the google doc link at the doc 
Tristan And Sacha’s Arduino Traffic Light

Step 1: unpack arduino and pull up tutorial
Sacha grabbed the arduino because tristan was to short

![github image 1](https://user-images.githubusercontent.com/131679961/234017899-dfc8f9d6-b588-4d20-9e57-a5ca230f846a.JPG)
  

Step 2: gather parts needed for traffic light
Sacha and I gathered the parts from our box
In total we needed: a breadboard, red yellow and green LED’s, connecting wires, one 10k ohm resistor, one push button switch, six 220 ohm resistors.

![github image 2](https://user-images.githubusercontent.com/131679961/234018087-5846eaee-e938-4916-8f0c-6b8fb1bb8376.JPG)
 


Step 3: put together traffic light with parts gathered
Sacha and I took turns attaching parts to the arduino from the tutorial 

![github image 3](https://user-images.githubusercontent.com/131679961/234018136-e790db2e-b0e5-4a46-873c-3a8e841e72f7.JPG)


Step 4: use provided code program the arduino 
Sacha used the school computer to transfer the code to the arduino through the arduino app

![github image 4](https://user-images.githubusercontent.com/131679961/234018191-09e39532-0c19-4e88-9e4e-1b14bc9ba925.JPG)


Step 5: run the code 
Our code wouldn't run so we messed around with it for a while 
There was some unicode in the code on the website. Basically there were spaces in the code we had to remove and the inline comments.
Unfortunately that wasn't the only problem  

-one more problem 
-code did not run on the arduino kit (this has yet to be fixed)

note this is unmodified an copy form https://www.makeuseof.com/tag/arduino-traffic-light-controller/

I did not save my version of the code.
````
int red = 10;
int yellow = 9;
int green = 8;

void setup(){
    pinMode(red, OUTPUT);
    pinMode(yellow, OUTPUT);
    pinMode(green, OUTPUT);
}

void loop(){
    changeLights();
    delay(15000);
}

void changeLights(){
    // green off, yellow on for 3 seconds
    digitalWrite(green, LOW);
    digitalWrite(yellow, HIGH);
    delay(3000);

    // turn off yellow, then turn red on for 5 seconds
    digitalWrite(yellow, LOW);
    digitalWrite(red, HIGH);
    delay(5000);

    // red and yellow on for 2 seconds (red is already on though)
    digitalWrite(yellow, HIGH);
    delay(2000);

    // turn off red and yellow, then turn on green
    digitalWrite(yellow, LOW);
    digitalWrite(red, LOW);
    digitalWrite(green, HIGH);
    delay(3000);}
````
Day 2 Progress we got it working 
we completely redid the wiring
(we had a incomplete circuit)  

We now have started to work on adding pedestrian crossing 
we added the push button and 10k ohm resistor and wired them.
modified the code with the code provided on the website

![image0](https://user-images.githubusercontent.com/131679961/235163894-0909d44a-15d3-4c79-b4c0-26ec4e43266b.jpeg)


I changed to of the delay times to test things faster,
we have run in to a new problem The button dose not work.
```` 
int red = 10;
int yellow = 9;
int green = 8;
int button = 12; // button is on pin 12
void setup(){
pinMode(red, OUTPUT);
pinMode(yellow, OUTPUT);
pinMode(green, OUTPUT);
pinMode(button, INPUT);
digitalWrite(green, HIGH);
}

void loop() {
if (digitalRead(button) == HIGH){
delay(15); // software debounce
if (digitalRead(button) == HIGH) {
// if the switch is HIGH, ie. pushed down - change the lights!
changeLights();
delay(5000); // wait for 5 seconds
}
}
}

void changeLights(){
// green off, yellow on for 2 seconds
digitalWrite(green, LOW);
digitalWrite(yellow, HIGH);
delay(2000);

// turn off yellow, then turn red on for 4 seconds
digitalWrite(yellow, LOW);
digitalWrite(red, HIGH);
delay(4000);

//red and yellow on for 2 seconds (red is already on though)
digitalWrite(yellow, HIGH);
delay(2000);

//turn off red and yellow, then turn on green
digitalWrite(yellow, LOW);
digitalWrite(red, LOW);
digitalWrite(green, HIGH);
delay(2000);}
`````
Day 3 progress it turns out the code was fine for some reason it just didn't want to work yesterday, when we went to test the bread board it just worked 
we added a buzzer as per the assignment, no new code was needed (buzzer just worked) 

![buzzer2](https://user-images.githubusercontent.com/131679961/235161560-40f2f9c1-4ef5-4f31-9ad0-c4526c55a786.PNG)


I was in the middle of writing code to add make the buzzer turn on, on a green light 
but it was not needed 
forgot to save it, it was an if statement that probably have wouldn't worked

Day 4 we had to redo some code to include control over the buzzer (we mostly just went over our code) not much progress was made.

Day 5We finally got the buzzer working with code i then added a pules to the buzzer when the green light is on though we can not get it to loop.
Image to be added 
new code
````
int red = 10;
int yellow = 9;
int green = 8;
int button = 12;
int buzzer = 11;
// switch is on pin 12
void setup(){
  pinMode(red, OUTPUT);
  pinMode(yellow, OUTPUT);
  pinMode(green, OUTPUT);
  pinMode(button, INPUT);
  pinMode(buzzer,OUTPUT);
  digitalWrite(green,HIGH);
}
void loop() {
if (digitalRead(button) == HIGH) {
changeLights();
delay(2000); 
}
}

void changeLights(){
// green off, yellow on for 2 seconds
  digitalWrite(green, LOW);
  digitalWrite(yellow, HIGH);
  digitalWrite(buzzer, LOW);
  delay(2000);

// turn off yellow, then turn red on for 4 seconds
  digitalWrite(yellow, LOW);
  digitalWrite(red, HIGH);
  delay(4000);

//red and yellow on for 2 seconds (red is already on though)
  digitalWrite(yellow, HIGH);
  delay(2000);

//   turn off red and yellow, then turn on green
  digitalWrite(yellow, LOW);
  digitalWrite(red, LOW);
  digitalWrite(green, HIGH);
  Buzzermind();
  delay(2000);
}
void Buzzermind(){
  digitalWrite(buzzer, HIGH);
  delay(500);
  digitalWrite(buzzer, LOW);
  delay(500);
  digitalWrite(buzzer, HIGH);
  delay(500);
  digitalWrite(buzzer, LOW);
  delay(500);
  digitalWrite(buzzer, HIGH);
  delay(500);
  digitalWrite(buzzer, LOW);
  delay(500);
  digitalWrite(buzzer, HIGH);
 
}
`````
Day 6
retooled code didn't make much progress there, still can't get it to loop, But added the 16x2 character LCD too the bred bored along with contrast control 
no code to support this yet we can only reduce the contrast. 
Day 7 
retooled the code again got it to loop once but requires input, a few mistakes in the code that need ironing out(lights are out of order)
````
void setup(){
  pinMode(red, OUTPUT);
  pinMode(yellow, OUTPUT);
  pinMode(green, OUTPUT);
  pinMode(button, INPUT);
  pinMode(buzzer,OUTPUT);
  digitalWrite(green,HIGH);
  pinMode(loop,OUTPUT);
}
void loop() {
if (digitalRead(button) == HIGH) {
changeLights();
delay(2000); 
if (digitalRead(red) == HIGH)
changeLights();
}
}

void changeLights(){
// green off, yellow on for 2 seconds
  digitalWrite(green, LOW);
  digitalWrite(yellow, HIGH);
  digitalWrite(buzzer, LOW);
  delay(2000);

// turn off yellow, then turn red on for 4 seconds
  digitalWrite(yellow, LOW);
  digitalWrite(red, HIGH);
  delay(4000);

//red and yellow on for 2 seconds (red is already on though)
  digitalWrite(yellow, HIGH);
  delay(2000);

//   turn off red and yellow, then turn on green
  digitalWrite(yellow, LOW);
  digitalWrite(red, LOW);
  digitalWrite(green, HIGH);
  buzzerm();
  
  digitalWrite(green, LOW);
  digitalWrite(yellow, HIGH);
  digitalWrite(buzzer, LOW);
  delay(2000);
   
   digitalWrite(yellow, LOW);
  digitalWrite(red, HIGH);
}

void buzzerm(){
if (digitalRead(green) == HIGH) {

  tone(buzzer,2000);
  delay(500);
  noTone(buzzer);
  delay(500);
  tone(buzzer,2000);
  delay(900);
  noTone(buzzer);
  delay(500);
  tone(buzzer,2000);
  delay(500);
  noTone(buzzer);
  delay(500);
  
}
}
````
Day 7 
Fixed a mistake in the code removed "pinMode(loop,OUTPUT);" form startup it wasn't doing anything and was messing up other code  
ironed out some issues with the lights (fixed timings,ect)
Started to code the lcd screen wasn't able to get it working 
was attempting to get it to display the timing's of the lights 
was test to try to get it to print (hello World).

Exert form the code (not all of it)
````
  #include <LiquidCrystal.h>
  LiquidCrystal lcd(12, 11, 5, 4, 3, 2);

  lcd.begin(16, 2);
  lcd.clear();
  lcd.print(" Hello world!");
  lcd.setCursor(0, 1);
  lcd.print(" LCD Tutorial");
````

Day 8 
started working on task 3 
final code.
````
int red = 10;
int yellow = 9;
int green = 8;
int button = 12;
int buzzer = 11;


void setup(){
  pinMode(red, OUTPUT);
  pinMode(yellow, OUTPUT);
  pinMode(green, OUTPUT);
  pinMode(button, INPUT);
  pinMode(buzzer,OUTPUT);
  digitalWrite(green,HIGH);
  
}
void loop() {
if (digitalRead(button) == HIGH) {
changeLights();
delay(2000); 
if (digitalRead(red) == HIGH)
changeLights();
}
}

void changeLights(){

  digitalWrite(green, LOW);
  digitalWrite(yellow, LOW);
  digitalWrite(buzzer, LOW);
  digitalWrite(red,HIGH);
  delay(1000);


  digitalWrite(yellow, HIGH);
  digitalWrite(red, HIGH);
  delay(2000);


  digitalWrite(yellow, HIGH);
  digitalWrite(red, LOW);
  delay(1000);


  digitalWrite(yellow, LOW);
  digitalWrite(red, LOW);
  digitalWrite(green, HIGH);
  buzzerm();
  delay(2000);
  
  digitalWrite(green, LOW);
  digitalWrite(yellow, HIGH);
  digitalWrite(buzzer, LOW);
  delay(2000);
   
   digitalWrite(yellow, LOW);
  digitalWrite(red, HIGH);
  delay(1000);
  
}

void buzzerm(){
if (digitalRead(green) == HIGH) {

  tone(buzzer,2000);
  delay(500);
  noTone(buzzer);
  delay(500);
  tone(buzzer,2000);
  delay(900);
  noTone(buzzer);
  delay(500);
  tone(buzzer,2000);
  delay(500);
  noTone(buzzer);
  delay(500);
  
}
}