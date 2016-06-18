## Creating new sensor manually
If your sensor, for some reason, does not support automatic registration, you can manually generate SensorID and Token, that your sensor need to send data. It's pretty easy:  
  
* Go to the **Settings** page, and login with your credentials (Default admin/admin)  
* Then, go to the "Sensors"  
* At the bottom you can see "Add new sensor manually" section, fill out all fields:  
**SensorID** - Unique sensor ID, integer. e.g. 0  
**Token** - Token for authorization, random 32 uppercase chars, it will be automatically generated if you leave it blank  
**Title** - Title of the sensor. e.g. My room
**Description **- Description of the sensor. e.g. ESP8266 with two DS18B20 thermometers  
* Click on "Create sensor" button. Now it should appear on the list  
* Sensorid and token for your new sensor you can find after clicking "Edit sensor" button  
  
**Make sure that nobody will ever know the Token!**  
  
That's it! Now you can configure your sensor, supplying it with SensorID and Token.