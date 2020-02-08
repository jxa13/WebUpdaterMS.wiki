## How to use WebUpdaterMS

Open the **WebUpdaterMS.ino** file in your Arduino IDE and change the following to match those of your Wi-Fi network:

`const char* ssid = "YOUR_SSID";`

`const char* password = "YOUR_PASSWORD";`


Upload the sketch on your NodeMCU/ESP8266 and open the Serial Monitor. Once the sketch has loaded you will see the IP address of your board and the URL of the update page. For example, if the board's IP is `192.168.1.10` the URL you need to use will be `http://192.168.1.10/update`

Paste this URL on your browser to access the update web page, from here you can select the **.bin** file you want to upload on board and press the **Update** button to begin the upload of the sketch.

Once the new sketch is uploaded the board will restart and boot with the new code.

That's all folks! 😊 