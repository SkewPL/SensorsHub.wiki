## Make sure we need registering    
1. First off, try to [send data](https://github.com/SkewPL/SensorsHub/wiki/Sending-data-to-a-sensor) with random/previously used token and sensorid, if you are receiving error code: 111, that means sensor does not exist. This will make sure that we need registering. Proceed to step 2.  
2. Register your sensor (see below), you must supply title and description, fields are optional, but recommended.  
3. If everything ok, in response you should see "token" and "sensorid. Neat!  
4. Save them in some reliable place, e.g. Flash memory of your microcontroler.  
5. Now user must activate your sensor in settings, you can check if he already did that just by trying to send data. If we're receiving code 114, that means we need to wait longer. If code equals 111, that means user removed our sensor, we can start again from step 2. Otherwise we should be able to append data.  
  
## Register new sensor  
Yep  
  
### Response codes  
**120** - You need to supply sensor title. e.g. "/title,HelloWorld"  
**121** - You need to supply sensor description. e.g. "/description,Hey%20You"  
**122** - Sensor with that title already exist, maybe you already registered this sensor?  
**20** - All ok, sensor registered  