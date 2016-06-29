## Adding new sensor manually
If your sensor, for some reason, does not support automatic registration, you need to manually generate SensorID and Token for your sensor. It's pretty easy:  
  
 - Go to the *Settings* page, and login with your credentials (Default admin/admin)  
 - Then, go to the *Sensors* subpage
- At the bottom you can see *Add new sensor manually* section, fill out all fields:  
*Title* - Title of the sensor. e.g. My room  
*Description* - Description of the sensor. e.g. ESP8266 with two DS18B20 thermometers  
- Click on *Create sensor* button. Now it should appear on the list  
- You can find *sensorid* and *token* for your new sensor after clicking *Edit sensor* button  
  
**Make sure that nobody will ever know the Token!**  
  
That's it! Now you can configure your sensor, supplying it with *sensorid* and *token*.