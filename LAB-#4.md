# Part A. Revisiting Blink

## 1. Blinking LEDs with Arduino
**a. What line(s) of code do you need to change to make the LED blink (like, at all)?**
Need to change the reference to the pin number to 9 which LED connects to in the following 3 lines.

```pinMode(9, OUTPUT); 
digitalWrite(9, HIGH); 
digitalWrite(9, LOW);
```

<img src="https://lh6.googleusercontent.com/Glzk0k0qHzSxQGw7uXiJEcbO5DpzQWhxk6wTeENyDqETQTZ_BfoTj-RMTOnVgKZf6h8ONXaFi53PBlKMOnrF=w1588-h925" data-canonical-src="https://lh6.googleusercontent.com/Glzk0k0qHzSxQGw7uXiJEcbO5DpzQWhxk6wTeENyDqETQTZ_BfoTj-RMTOnVgKZf6h8ONXaFi53PBlKMOnrF=w1588-h925" width="500" />

**b. What line(s) of code do you need to change to change the rate of blinking?**

`delay(1000);` 
We can change the number here to change the rate of blinking.

**c. What circuit element would you want to add to protect the board and LED?**

Resistance.

## 2. Digitally toggle LEDs on and off using Arduino
**a. Which lines do you need to modify to correspond with your button and LED pins?**

`const int ledPin = 9; // the number of the LED pin`

**b. Modify the code or the circuit so that the LED lights only while the button is depressed. Include your code in your lab write-up.**

Used the design, so no need to change the high/low state to make sure lights only show up when button is pressed.
<img src="https://lh3.googleusercontent.com/eMNDXYQuXxcm4mhywyb5fnQ7vsU4iiC6WvUZ3IU0vBB7NyMPkO1SPNQZwSBTgmFbuFE5p0qcJzd6Svghz8vB=w1588-h925" data-canonical-src="https://lh3.googleusercontent.com/eMNDXYQuXxcm4mhywyb5fnQ7vsU4iiC6WvUZ3IU0vBB7NyMPkO1SPNQZwSBTgmFbuFE5p0qcJzd6Svghz8vB=w1588-h925" width="500" />

```void loop() {
// read the state of the pushbutton value: buttonState = digitalRead(buttonPin);
// check if the pushbutton is pressed. If it is, the buttonState is HIGH: if (buttonState == LOW) {
// turn LED on:
digitalWrite(ledPin, HIGH); } else {
// turn LED off:
digitalWrite(ledPin, LOW); }
}
```

## 3. Fading LEDs on and off using Arduino
**a) Which line(s) of code do you need to modify to correspond with your LED pin?**

`int ledPin = 9; // LED connected to digital pin 9`

**b) How would you change the rate of fading?**

We can change the fadeValue increment here to change the rate of fading.
```
for (int fadeValue = 0 ; fadeValue <= 255; fadeValue += 50) {
for (int fadeValue = 255 ; fadeValue >= 0; fadeValue -= 50) {
```

**c) (Extra) Since the human eye doesn't see increases in brightness linearly and the diode brightness is also nonlinear with voltage, how could you change the code to make the light appear to fade linearly?**

We can change the increment on fadeValue to a non-linear function, e.g. log function, exponential function

# Part B. Advanced Inputs
## 1. Potentiometer

<img src="https://lh3.googleusercontent.com/mfJxX7V31L7urmQK3tstIinRguDwHU5I8YVGjBnfuiYJCnkzhgJ-U2QyV4icadJZNBiBDV1ZydXcdbtC7q3S=w1588-h925" data-canonical-src="https://lh3.googleusercontent.com/mfJxX7V31L7urmQK3tstIinRguDwHU5I8YVGjBnfuiYJCnkzhgJ-U2QyV4icadJZNBiBDV1ZydXcdbtC7q3S=w1588-h925" width="500" />

<img src="https://lh6.googleusercontent.com/33bZnXWy_kzGtB_2YTgHhFCGGu40pVd6QAJO3bW90GGSa7X1Chj1u8iYLb2j2hq7evNtRkwd2-p0mR8Nuu8H=w1588-h925" data-canonical-src="https://lh6.googleusercontent.com/33bZnXWy_kzGtB_2YTgHhFCGGu40pVd6QAJO3bW90GGSa7X1Chj1u8iYLb2j2hq7evNtRkwd2-p0mR8Nuu8H=w1588-h925" width="500" />

<img src="https://lh4.googleusercontent.com/u8qVDw6q2hJvjHKjtLNtJb44fyndMN4E_mm8W1rnsPa-Xp5oaNk_PQ9uqLfJvn3nwU7tlSLDbVuPeSQ535R8=w1588-h925" data-canonical-src="https://lh4.googleusercontent.com/u8qVDw6q2hJvjHKjtLNtJb44fyndMN4E_mm8W1rnsPa-Xp5oaNk_PQ9uqLfJvn3nwU7tlSLDbVuPeSQ535R8=w1588-h925" width="500" />

## 2. Force Sensitive Sensor
<img src="https://lh5.googleusercontent.com/L0qIvoquv3PHfPi8xN7kGp1I_YtrMcBKgtXIkIv-pqoCMQxpaUtp4P-rGH7zdJGijtLJWETdGS-_H-E4ceGS=w1588-h925" data-canonical-src="https://lh5.googleusercontent.com/L0qIvoquv3PHfPi8xN7kGp1I_YtrMcBKgtXIkIv-pqoCMQxpaUtp4P-rGH7zdJGijtLJWETdGS-_H-E4ceGS=w1588-h925" width="500" />

**a. What resistance values do you see from your force sensor?**

anything range from 0 to 1023

**b. What kind of relationship does the resistance have as a function of the force applied? (e.g., linear?)**

It’s likely linearly - the higher the force, the lower the frequency the LED light blinks, also higher the resistance.

**c. Can you change the LED fading code values so that you get the full range of output voltages from using**
**your FSR?**

Yes, it’s doable. The FSR value ranges from 0 to 1023, while the value for LED ranges from 0 to 255. We could be change the value to LED with sensorValue/4(approximately) in analogWrite(ledPin, sensorValue/4) function.

# Part C. LCD
**a. What voltage level do you need to power your display? b. What voltage level do you need to power the display backlight?**

5V is needed to power the display. 3V is needed to power the display backlight.

**b. What was one mistake you made when wiring up the display? How did you fix it?**

I reversed the order of the pin on LCD due to the graph [here](https://github.com/FAR-Lab/Developing-and-Designing-Interactive-Devices/wiki/images/lcd_arduino_schematic.png) - thought pin 1 is pin16, pin 16 is the pin 1 etc, which confused me for a long time. The backlight showed up and something like cursor showed up on the LCD, but wasn’t function as expected.. I examined all the wires and the LCD. And then I noticed that there is PIN number indicator in the back of the LCD and realized that I set it up in the reverse order. Fixing this issue solved my problem.

**c. What line of code do you need to change to make it flash your name instead of "Hello World”?**

<img src="https://lh4.googleusercontent.com/FWP7ghb-E__II9_2ZZaYmHzYn6FEMmecxrmPXVkglZvzZtIS0qVRKcb4KEyDx0T3QVbZrHMsTLfX9McEugPG=w1588-h925" data-canonical-src="https://lh4.googleusercontent.com/FWP7ghb-E__II9_2ZZaYmHzYn6FEMmecxrmPXVkglZvzZtIS0qVRKcb4KEyDx0T3QVbZrHMsTLfX9McEugPG=w1588-h925" width="500" />

**d. Include a copy of your Lowly Multimeter code in your lab write-up.**

<img src="https://lh4.googleusercontent.com/EoMLcvcX_TktdA3VMLc0_rWewVpijn097CCmNWZ-y1UvTv9vj_x5_gaYUToxZCdpkC5l_9d6nzDxkkKlDb46=w1588-h925" data-canonical-src="https://lh4.googleusercontent.com/EoMLcvcX_TktdA3VMLc0_rWewVpijn097CCmNWZ-y1UvTv9vj_x5_gaYUToxZCdpkC5l_9d6nzDxkkKlDb46=w1588-h925" width="500" />


**e. Include a copy of your FSR thumb wrestling code in your lab write-up.**

It will print the largest sensor value and which one of the FSR won on the LCD screen.

<img src="https://lh5.googleusercontent.com/e4SNCfPzJEfk9xZaA2iYIhqdx-op0qxzy5oPVCqOCV1iIiuiOMKN3SLguTr1lWErY8JSDhD5UGaIXrkU5KbE=w1588-h925" data-canonical-src="https://lh5.googleusercontent.com/e4SNCfPzJEfk9xZaA2iYIhqdx-op0qxzy5oPVCqOCV1iIiuiOMKN3SLguTr1lWErY8JSDhD5UGaIXrkU5KbE=w1588-h925" width="500" />

# Part D. Timer
<img src="https://lh6.googleusercontent.com/AeAQIbdADunLtzfdV5WoDFQn1PiOD_lPac-35BXDgaLHlk3zzjm1ERmcIaNxjzZhFItfsLaIV8cNRnOmKN_X=w1588-h925" data-canonical-src="https://lh6.googleusercontent.com/AeAQIbdADunLtzfdV5WoDFQn1PiOD_lPac-35BXDgaLHlk3zzjm1ERmcIaNxjzZhFItfsLaIV8cNRnOmKN_X=w1588-h925" width="500" />

**Video:** 
[Timer Video](https://drive.google.com/open?id=1HQSsyt-_hyOZXNrUzPHLDSZnuR51n0m2)

**Explanation:**

When press the FSR, it will automatically start a countdown of 10 seconds. During the countdown, the remaining time will show up on the LCD screen. Once the time is up, it will show on the LCD screen that “Time’s up!” and then the LED light will light orange.

**Code:**

<img src="https://lh3.googleusercontent.com/G5IfweLxIbVBoc0OSGNZxHWEpU85GdkykE9hLCHetSzMZe-AhDJmVH02PvWLoKsDuK474OTM_s0UMd_Vke8L=w1588-h925" data-canonical-src="https://lh3.googleusercontent.com/G5IfweLxIbVBoc0OSGNZxHWEpU85GdkykE9hLCHetSzMZe-AhDJmVH02PvWLoKsDuK474OTM_s0UMd_Vke8L=w1588-h925" width="500" />

