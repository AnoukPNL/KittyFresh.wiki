# Send the information of the motion sensor to view it on a device

## What will you be able to do with this manual?
After reading this manual, you will know how to measure movements using a motion sensor and send them to a device.

## Which equipment will you need?
1. Arduino IDE
2. ESP8266 board <br>
![esp8266](https://github.com/AnoukPNL/KittyFresh/assets/112867115/38c86561-11b4-486e-9b51-b44a160b9130) <br>
3. Motion sensor (HC-SR04)<br>
![motion_sensor](https://github.com/AnoukPNL/KittyFresh/assets/112867115/37ab3dc7-7543-47be-a6b7-54a1e1ede8f1)<br>
4. IFTTT Applet Creation
(this will show the information that your motion sensor makes)
5. Wi-Fi (2.4ghz)

## Let's get started!
### 1. Make an IFTTT Applet Creation
#### Step 1: Download IFTTT
Make an account on IFTTT, go to this link: https://ifttt.com/
Download the app as well (IFTTT).
![01](https://github.com/AnoukPNL/KittyFresh/assets/112867115/c79269e9-605e-4f0a-81cc-edf918affaa7)

#### Step 2: Create the IFTTT
1. Now you have an account, go to the **Create** button next to the menu on the top.
![02](https://github.com/AnoukPNL/KittyFresh/assets/112867115/40129b38-4c6f-4d75-9c3b-12247194a25c)


2. If correct you see this screen, here you click first on the **If This add** button.
![03](https://github.com/AnoukPNL/KittyFresh/assets/112867115/abb7a2bd-a273-4ed3-931b-c11de93fbff4)

3. Now you search in the search bar for **webhooks**. If you found it, you can click on the icon.
![04](https://github.com/AnoukPNL/KittyFresh/assets/112867115/0f758047-858e-404e-bb28-f3f54f56d99b)

4. From the trigger options that webhooks suggests. Choose **Receive a web request**.
![05](https://github.com/AnoukPNL/KittyFresh/assets/112867115/14564ce5-528a-44af-81db-9947a8c63577)
And press on connect.
![06](https://github.com/AnoukPNL/KittyFresh/assets/112867115/9fc6eb9a-21a0-4ebf-8ae8-529acbad8688)


5. Webhooks will now ask you to give a name for the event.
As an example, I choose: IoT_Motion_Sensor
Note: There can't be any blank spaces between the words. You must only use letters, numbers, and underscores.

6. If you choose an event name of your choice (step 5), click on **Create trigger**.
![07](https://github.com/AnoukPNL/KittyFresh/assets/112867115/31130caf-86e3-4ee2-9c37-fe602e4d0a88)

7. If correct, you will see this screen.
Press here on the **Then That add** button. 
![08](https://github.com/AnoukPNL/KittyFresh/assets/112867115/a75ac279-47bd-42af-9574-9e46510703e3)

8. Search in the search bar for **notifications**.
If you found it, you can click on the icon (it's the blue icon).
![09](https://github.com/AnoukPNL/KittyFresh/assets/112867115/5df778ab-5335-4e51-8489-fdbfc255b450)
Note: You must have the app on your phone installed and logged in, for the notifications to work.

9. From the trigger options that notifications suggest. Choose **Send a notification from the IFTTT app**.
![10](https://github.com/AnoukPNL/KittyFresh/assets/112867115/fd4060ee-b288-4727-96e0-afff66f4bf77)

10. Now notifications will ask you to write a message, that you will see when you get a notification.
For example, I choose the message: Motion Detected.
![11](https://github.com/AnoukPNL/KittyFresh/assets/112867115/7429fe0d-2661-46fe-837f-4179b61976ae)

11. Now you will see a **Continue** button on the bottom. Click on it.
![12](https://github.com/AnoukPNL/KittyFresh/assets/112867115/8aa4892e-6a8e-4227-a503-9f71762c40df)

12. It will give you a dubble check. If it is correct, click on **Finish**.
![13](https://github.com/AnoukPNL/KittyFresh/assets/112867115/efc1b748-1633-4c26-8877-6a7db20fda0d)

13. Congrats! You have now created an applet successfully!
![14](https://github.com/AnoukPNL/KittyFresh/assets/112867115/67320eb4-1811-4c76-81db-b326dd7162d0)


### 2. Secure the HTTP GET request URL
#### Step 1: Webhooks
1. Go to you profile icon and click in the dropdown on **My services**.
![15](https://github.com/AnoukPNL/KittyFresh/assets/112867115/78dd4407-14ec-424d-bc64-52d45f98a1fc)

2. Scroll to the bottom and click on **Webhooks**.
![16](https://github.com/AnoukPNL/KittyFresh/assets/112867115/13cf7247-3f9a-49cf-9b7d-5ead30d51b23)

3. Click on the **Documentation** button.
![17](https://github.com/AnoukPNL/KittyFresh/assets/112867115/2718febc-d0ee-4758-803d-1e9925fb2239)


4. You will now see a screen displaying your key and trigger. 
Note: Your key is secret! Don't share this with anyone!
![18](https://github.com/AnoukPNL/KittyFresh/assets/112867115/9cbe1bc9-aadc-419a-a62d-97a86f68af8a)
Change the {event} in the event name you created in step 2, number 6.
In my case it was: IoT_Motion_Sensor <br>
Change the {event} of the second part: To trigger an Event with 3 JSON values.
![19](https://github.com/AnoukPNL/KittyFresh/assets/112867115/df16ca10-c8bc-41c7-a70b-c77822df868e)


5. Click on the **Test it** button under the text, to check whether your applet is working. If it is working, you will see this notification on your phone.
![20](https://github.com/AnoukPNL/KittyFresh/assets/112867115/d4c28f9d-9eb1-4cab-956f-2d8190535cdc)


### 3. Preparing and connecting
#### Step 1: Code
1. Copy this code.

```
#include <ESP8266WiFi.h>
#include <ESP8266HTTPClient.h>
 
const char* ssid = "****"; //Your WiFI ssid
const char* password = "****"; //Your WiFi password
boolean PIRstate ; //variable to store PIR state
boolean lastPIRstate = HIGH;
int PIR = 4; //PIR connected to GPIO 4, NodeMCU pin D2
 
void setup () {
 
  WiFi.begin(ssid, password);
  Serial.begin(9600);
 
  while (WiFi.status() != WL_CONNECTED)
  {
    delay(1000);
  }
 
  pinMode(PIR, INPUT); //digitalWrite(PIR, LOW);
 
  pinMode(LED_BUILTIN, OUTPUT);
 
  delay(30000);
 
}
 
void loop()
{
 
  PIRstate = digitalRead(PIR);  //HIGH when motion detected, else LOW
 
  if (PIRstate != lastPIRstate)  //Checking if there is any motion
  {
    Serial.println("Motion Detected");
    digitalWrite(LED_BUILTIN, LOW);
    delay(100);
    digitalWrite(LED_BUILTIN, HIGH);
    if (WiFi.status() == WL_CONNECTED)  //Check WiFi connection status
    {
      HTTPClient http;  //Declare an object of class HTTPClient
 
      http.begin("Request link obtained from IFTTT");  //Specify request destination
      http.GET();   //Send the request
      http.end();   //Close connection
 
    }
    lastPIRstate = PIRstate;
  }
}
```

2. Change your WiFi ssid and WiFi password.

#### Step 2: Connect the sensor
1. Plug your ESP8266 board in your computer or laptop.

2. Select the correct port: /dev/cu.SLAB_USBtoUART
![21 port](https://github.com/AnoukPNL/KittyFresh/assets/112867115/5a30e09d-d938-4735-a158-1d889ad9b17e)

3. Connect the wires on the board with the sensor, following:
Red is in _Vin_ and _VCC_.<br>
Orange is in _D6_ and _Trig_.<br>
Yellow is in _D5_ and _Echo_.<br>
Green is in _GND_ and _GND_. <br>

### 4. Uploading and testing
#### Step 1: Upload the code.
Press in the upload button in your Arduino IDE. The button next to the check and between the board you have selected.<br>
![upload](https://github.com/AnoukPNL/KittyFresh/assets/112867115/3e085fc0-1aca-4609-b290-ab2cb175c6ff) <br>

#### Step 2: WiFiClient URL and API errors
You may get this code error:
![e2](https://github.com/AnoukPNL/KittyFresh/assets/112867115/04725da5-0cf4-4cae-b2ca-698571ad54c9)<br>
This is for if forgot to put the API link, which you have gotten earlier from IFTTT, to put in your code. Like this:<br>
![e2 include](https://github.com/AnoukPNL/KittyFresh/assets/112867115/3e37145d-bf60-457b-a905-c383ae3255eb)<br>
![e2 code 2](https://github.com/AnoukPNL/KittyFresh/assets/112867115/57db7e89-bccf-4774-ab0a-3ad4fbd455ee)

(Go to Errors 2 for the whole trying process.)

After the whole error 2 proces the code may have changed a bit. So underneath is the code we work further with. Since in this code the WiFi URL / API has been found. 

```
#include <ESP8266WiFi.h>
#include <ESP8266HTTPClient.h>
// WiFiClient wifiClient;

const char* ssid = "Peebz"; //Your WiFI ssid
const char* password = "PebesA01!"; //Your WiFi password
boolean PIRstate ; //variable to store PIR state
boolean lastPIRstate = HIGH;
int PIR = 0; //PIR connected to GPIO 4, NodeMCU pin D2
 
void setup () {
 
  WiFi.begin(ssid, password);
  Serial.begin(9600);
 
  while (WiFi.status() != WL_CONNECTED)
  {
    delay(1000);
  }
 
 // Pinmode = What the sensor sees
  pinMode(PIR, INPUT); //digitalWrite(PIR, LOW);
 
  pinMode(LED_BUILTIN, OUTPUT);
 
  delay(30000);
 
}
 
void loop()
{
 
  PIRstate = digitalRead(PIR);  //HIGH when motion detected, else LOW
 
  if (PIRstate != lastPIRstate)  //Checking if there is any motion
  {
    Serial.println("Motion Detected");
    digitalWrite(LED_BUILTIN, LOW);
    delay(100);
    digitalWrite(LED_BUILTIN, HIGH);
    if (WiFi.status() == WL_CONNECTED)  //Check WiFi connection status
    {
      HTTPClient http;  //Declare an object of class HTTPClient
 
      http.begin(WiFiClient, "https://maker.ifttt.com/trigger/IoT_Motion_Sensor/with/key/bJc7GrNm_vDfD1HZnJue-C");  //Specify request destination - 
      http.GET();   //Send the request
      http.end();   //Close connection
 
    }
    lastPIRstate = PIRstate;
  }
}
```

#### Step 3: Download 2 libraries.
With the code above, we fixed most of the problems between the WiFiCLient URL and API, however in case it doesn't give the ... error, you will need to download these 2 libraries.
![Scherm­afbeelding 2023-10-17 om 16 02 22](https://github.com/AnoukPNL/KittyFresh/assets/112867115/157b33d2-ade7-4aa0-be20-91b807e9d4af)<br> And <br>
![Scherm­afbeelding 2023-10-17 om 16 02 45](https://github.com/AnoukPNL/KittyFresh/assets/112867115/cc3b4829-e309-4792-983a-e94df92bc116) <br>
These 2 libraries make sure you can use the code the code start with, the include parts.


#### Step 4: Error: Primary-expression before ',' token
In this step, I will hopefully show you how to fix this error. 
(For the whole proces you can look by errors in error 3.)
I will shortly brief what was wrong with the code to behave like this. In the start, line 3, there was a function commented. Which is why the line 45 (HTTP:begin) couldn't work since it was trying to get by the function that was turned off. 

#### Hereby I present you the code which is syntax error free!
Copy and paste these code to your Arduino IDE. With this code we will make values for the sensor, trying to make it work.
```
#include <ESP8266WiFi.h>
#include <ESP8266HTTPClient.h>
WiFiClient wifiClient;

const char* ssid = "Peebz"; //Your WiFI ssid
const char* password = "PebesA01!"; //Your WiFi password
boolean PIRstate ; //variable to store PIR state
boolean lastPIRstate = HIGH;
int PIR = 0; //PIR connected to GPIO 4, NodeMCU pin D2
 
void setup () {
 
  WiFi.begin(ssid, password);
  Serial.begin(9600);
 
  while (WiFi.status() != WL_CONNECTED)
  {
    delay(1000);
  }
 
 // Pinmode = wat hij ziet qua sensor
  pinMode(PIR, INPUT); //digitalWrite(PIR, LOW);
 
  pinMode(LED_BUILTIN, OUTPUT);
 
  delay(30000);
 
}
 
void loop()
{
 
  PIRstate = digitalRead(PIR);  //HIGH when motion detected, else LOW
 
  if (PIRstate != lastPIRstate)  //Checking if there is any motion
  {
    Serial.println("Motion Detected");
    digitalWrite(LED_BUILTIN, LOW);
    delay(100);
    digitalWrite(LED_BUILTIN, HIGH);
    if (WiFi.status() == WL_CONNECTED)  //Check WiFi connection status
    {
      HTTPClient http;  //Declare an object of class HTTPClient
 
      http.begin(wifiClient, "https://maker.ifttt.com/trigger/IoT_Motion_Sensor/with/key/bJc7GrNm_vDfD1HZnJue-C");  //Specify request destination - 
      http.GET();   //Send the request
      http.end();   //Close connection
 
    }
    lastPIRstate = PIRstate;
  }
}
```

### 5. Uploading and testing 2.0
#### Step 1: Values
Even though the code states that the sensor should be able to measure the values itself, with pinMODE and PIRstate. He doesn't do this. I did some googling and nothing came up as to what the problem could be. I tried to link site values with the IFTTT, but there was no difference in the outcome.

The only thing I can think about is that the sensor I have is currently no longer working. This is because I also received wires that did not match my ESP8266 board.


## Errors
### Error 1: Sensor wire problem
The first error I acquired, is not a code error, but it is in equipment. When I started connecting the motion sensor to the ESP8266 board, I found out that the red, yellow, black wires I had, did not fit in the sensor. After googling a bit, I passed this website: https://randomnerdtutorials.com/esp8266-nodemcu-hc-sr04-ultrasonic-arduino/
Here I found out that it doesn't matter which colors you have, as long as the color you plug in for the each side, is the same as the other side. So for how I did it:<br>
Red is in _Vin_ and _VCC_.<br>
Orange is in _D6_ and _Trig_.<br>
Yellow is in _D5_ and _Echo_.<br>
Green is in _GND_ and _GND_. <br>
![e1 1](https://github.com/AnoukPNL/KittyFresh/assets/112867115/e63172aa-6840-4939-bc93-023ddfb6c8a1)
![e1 2](https://github.com/AnoukPNL/KittyFresh/assets/112867115/d5024f8b-88d1-4019-9c6f-3ef3b899b474)

### Error 2: WiFiClient URL and API
I got this error:<br>
![e2](https://github.com/AnoukPNL/KittyFresh/assets/112867115/dbf5e375-ecfb-4e77-aebf-2d4630755e06)<br>
I tried to put the link like how it stands in the IFTTT, in the code, but I got the same error about de API and WiFi.
The change in Trigger Events from IFTTT website doesn't makes any difference.
I found out after some googling and asking friends, that I was supposed to put the link one line down.<br>
![e2 1](https://github.com/AnoukPNL/KittyFresh/assets/112867115/30c78b9a-b59c-40e8-b9f2-f9821a1b7703)<br>
However when I uploaded, I got this error. <br>
![e2 2](https://github.com/AnoukPNL/KittyFresh/assets/112867115/ce0a6d2e-e5c1-4fce-a6c4-de13ceb8d878)<br>
I looked in the reactions of this site: <br> https://diyusthad.com/2020/05/iot-motion-sensor-nodemcu-esp8266-pir.html
There was a guy telling how you can fix the errors, like this:
<img width="471" alt="Scherm­afbeelding 2023-10-17 om 15 43 25" src="https://github.com/AnoukPNL/KittyFresh/assets/112867115/d37518f9-a8aa-443f-9869-a219f6e65279"> <br>
However, I got more errors from this, (for some reason the screens I took from the errors disappeared.)
For this I tried searching up a library, which didn't help since I couldn't find a good one. I tried switching between small letters and capital letters. I tried switching around with these " " things. But nothing seemed to work.

At this point i'm starting to get lost, so I tried to change the naming of this and write it like this: 'WiFiClient'.
Which got me another kind of error:<br>
![Scherm­afbeelding 2023-10-17 om 15 48 23](https://github.com/AnoukPNL/KittyFresh/assets/112867115/3ea49ee7-870e-4cee-8f09-b3cefe9f951a)<br>
When I searched up some other hopefully useful solutions. I got across someone on YouTube reactions telling: <br>
<img width="428" alt="Scherm­afbeelding 2023-10-17 om 15 58 00" src="https://github.com/AnoukPNL/KittyFresh/assets/112867115/a591058d-3e0a-4bf6-97f8-5996cdcae9e2"><br>
Which got me to change my PIR = 4; to PIR = 0;.

After downloading 2 libraries, that I thought would help the code with excisting. (I searched the first 2 lines up in the library, 'ESP8266WiFi' and 'ESP8266HTTPClient').<br>
![Scherm­afbeelding 2023-10-17 om 16 02 22](https://github.com/AnoukPNL/KittyFresh/assets/112867115/157b33d2-ade7-4aa0-be20-91b807e9d4af)<br>
![Scherm­afbeelding 2023-10-17 om 16 02 45](https://github.com/AnoukPNL/KittyFresh/assets/112867115/cc3b4829-e309-4792-983a-e94df92bc116)<br>
I got this error:<br>
![Scherm­afbeelding 2023-10-17 om 16 10 08](https://github.com/AnoukPNL/KittyFresh/assets/112867115/982ba5b1-f4c0-4232-854a-b51089d1b7ed)<br>
Here I deleted the 2 words in front of the URL, he seemed to have problems with. <br>
![Scherm­afbeelding 2023-10-17 om 16 10 47](https://github.com/AnoukPNL/KittyFresh/assets/112867115/962d6ecc-92bb-4033-9bef-97ddb290fdef)<br>
Making it look like this:<br>
![Scherm­afbeelding 2023-10-17 om 16 11 14](https://github.com/AnoukPNL/KittyFresh/assets/112867115/bf16c811-2104-4d50-8973-2736b7879986)<br>
However this made things not work better, I got another error. <br>
![Scherm­afbeelding 2023-10-17 om 16 11 38](https://github.com/AnoukPNL/KittyFresh/assets/112867115/3fe815fa-413d-466c-bb41-611178da597d)<br>

### Error 3: Expected primary-expression before ',' token.
By making in line 46 wifiClient to WiFiClient, it changes the error from scope not found to primary expression before token. <br>
![e2 expression](https://github.com/AnoukPNL/KittyFresh/assets/112867115/1bca0bc0-29e1-46b0-bc2f-007965656e39)<br>
If I remove the comma, it does ask for a token in general. <br>
![e2 token](https://github.com/AnoukPNL/KittyFresh/assets/112867115/12f43660-7548-42cb-a7fe-44ef3c50275d)<br>
For this I searched on Google on the libraries where I thought the (#include) code could be in. 

However this means, that now the Arduino has found the libraries and code that it needs to work. The only problem is a expected primary-expression before the , .

For this error, I asked a friend of mine to look with me. He told me I should fix the 45th line, since the function I had, wasn't acting like a function. I forgot to put the () after it. However that didn't quite work. So we went back to where the #includes are. I had a function of the WiFiClient commented, so I uncommented that one, to make it work. However when I did that i got this error: <br>
![e3 1 ](https://github.com/AnoukPNL/KittyFresh/assets/112867115/37975be2-f92d-4235-9d93-eade9b197a0c) <br>
Here we looked back on the first manual I followed. I found out that somewhere in the process, I changed the name, making it an none excisting function.
So for that I changed it back and got the following error: <br>
![e3 2](https://github.com/AnoukPNL/KittyFresh/assets/112867115/5cfd9dc8-3083-438b-872c-5022e887bcde) <br>
However with doing it like this, I acted like the function didn't excisted. So I removed the (), and uploaded once again. <br>
![e3 3 uploaded](https://github.com/AnoukPNL/KittyFresh/assets/112867115/4a574edb-0c18-4264-a5de-1f45a5eeb0e2) <br>
The code uploaded successfully! The code is now syntax error free!

### Error 4: Values
Even though the code states that the sensor should be able to measure the values itself, with pinMODE and PIRstate. He doesn't do this. I did some googling and nothing came up as to what the problem could be. I tried to link site values with the IFTTT, but there was no difference in the outcome.

The only thing I can think about is that the sensor I have is currently no longer working. This is because I also received wires that did not match my ESP8266 board.

I know I haven't shown an error, but I don't get errors at this point anymore. The uploading is completed. However it just doesn't work.

## Sources
* https://randomnerdtutorials.com/esp8266-nodemcu-hc-sr04-ultrasonic-arduino/
* https://diyusthad.com/2020/05/iot-motion-sensor-nodemcu-esp8266-pir.html
* https://techatronic.com/pir-sensor-working-with-nodemcu-nodemcu-tutorial/#:~:text=esp8266%20motion%20sensor%20Circuit%20Diagram,-Connection%20diagram&text=Connect%20three%20jumper%20wires%20to,1%20pin%20of%20the%20nodemcu.
* https://www.youtube.com/watch?v=duoTV5rM7Zc&ab_channel=DIYUSTHAD
* https://github.com/esp8266/Arduino/issues/5137
* https://forum.arduino.cc/t/esp8266-compilation-error/381202/9
* https://stackoverflow.com/questions/52810452/why-is-my-functioning-giving-me-a-expected-primary-expression-before-token
* https://www.includehelp.com/c-programs/expected-bracket-before-semicolon-token-error-in-c.aspx#:~:text=How%20to%20fix%3F,semicolon%20after%20the%20%23define%20statement.
* https://forum.arduino.cc/t/expected-primary-expression-before-int/552675/3
* https://github.com/esp8266/Arduino/blob/master/libraries/ESP8266HTTPClient/src/ESP8266HTTPClient.h
* https://help.ifttt.com/hc/en-us/articles/115010230347
* https://community.home-assistant.io/t/sending-sensor-value-to-ifttt-fails/146921
* https://stackoverflow.com/questions/45505838/how-to-pass-data-to-ifttt-webhook
* https://www.oreilly.com/library/view/arduino-cookbook/9781449399368/ch04.html#:~:text=Open%20the%20Serial%20Monitor%20by,see%20the%20blink%20rate%20change.

