# Send the information of the motion sensor to view it on a device

## What will you will be able to do with this manual?
After reading this manual, you will know how to measure movements using a motion sensor and send them to a device.

## Which equiment will you need?
1. Arduino IDE
2. ESP8266 board
3. Motion sensor (HC-SR04)
4. IFFT Applet Creation
(this will show the information that your motion sensor makes)
5. WiFi (2.4ghz)

## Make an IFFT Applet Creation
### Step 1: Download IFFT
Make an account on IFFT, go to this link: https://ifttt.com/
Download as well the app of IFFT.
![01](https://github.com/AnoukPNL/KittyFresh/assets/112867115/c79269e9-605e-4f0a-81cc-edf918affaa7)

### Step 2: Create the IFFT
1. Now you have an account, go to the **Create** button next to the menu on the top.
img

2. If correct you see this screen:
img

Here you click first on the **If This add** button.
3. Now you search in the searchbar for **webhooks**. If you found it, you can click on the icon.
img

4. From the trigger options that webhooks suggests. Choose **Receive a web request**.
img
And press on connect
img

5. Webhooks will now ask you to give a name for the event.
As an example, i choose: IoT_Motion_Sensor
Note: There can't be any blank spaces between the words. You must only use letters, numbers and underscores.

6. If you choose an event name of your choice (step 5), click on **Create trigger**.
img

7. 


## Errors


## Sources
* 