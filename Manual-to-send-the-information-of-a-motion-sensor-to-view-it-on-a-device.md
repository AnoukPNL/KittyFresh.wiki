# Send the information of the motion sensor to view it on a device

## What will you will be able to do with this manual?
After reading this manual, you will know how to measure movements using a motion sensor and send them to a device.

## Which equiment will you need?
1. Arduino IDE
2. ESP8266 board
3. Motion sensor (HC-SR04)
4. IFTTT Applet Creation
(this will show the information that your motion sensor makes)
5. WiFi (2.4ghz)

## Make an IFTTT Applet Creation
### Step 1: Download IFTTT
Make an account on IFTTT, go to this link: https://ifttt.com/
Download as well the app of IFTTT.
![01](https://github.com/AnoukPNL/KittyFresh/assets/112867115/c79269e9-605e-4f0a-81cc-edf918affaa7)

### Step 2: Create the IFTTT
1. Now you have an account, go to the **Create** button next to the menu on the top.
img

2. If correct you see this screen:
img

3. Here you click first on the **If This add** button.

4. Now you search in the searchbar for **webhooks**. If you found it, you can click on the icon.
img

5. From the trigger options that webhooks suggests. Choose **Receive a web request**.
img
And press on connect
img

6. Webhooks will now ask you to give a name for the event.
As an example, i choose: IoT_Motion_Sensor
Note: There can't be any blank spaces between the words. You must only use letters, numbers and underscores.

7. If you choose an event name of your choice (step 5), click on **Create trigger**.
img

8. If correct, you will see this screen.
img
Press here on the **Then That add** button. 

9. Search in the searchbar for **notifications**.
If you found it, you can click on the icon (it's the blue icon).
img
Note: You must have the app on your phone installed and logged in, for the notifications to work.

10. From the trigger options that notifications suggests. Choose **Send a notification from the IFTTT app**.
img

11. Now notifications will ask you to write a message, that you will see when you get a notification.
For example, I choose the message: Motion Detected.
img

12. Now you will see a **Continue** button on the bottom. Click on it.
img

13. It will give you a dubble check. If it is correct, click on **Finish**.
img

14. Congrats! You have now created an applet succesfully!
img

## Secure the HTTP GET request URL

## Errors


## Sources
* 