![Sensors and fields](http://i.imgur.com/6fymbqk.png)
## Make sure we need registering    
1. Try to [send data](https://github.com/SkewPL/SensorsHub/wiki/Sending-data-to-SensorsHub) with random/previously used *token* and *sensorid*, if you are receiving error code: 111, that means sensor does not exist. This will make sure that we need registering. Proceed to step 2.  
2. Register your sensor (see below), you must supply *title* and *description*, fields are optional but recommended.  
3. If everything is ok, in response you should see your new *token* and *sensorid*. Neat!  
4. Save them in some reliable place, for e.g. Flash memory of your microcontroler.  
5. Now user must activate your sensor in settings, you can check if he already did that just by trying to send data. If we're receiving code 114, that means we need to wait longer. If code equals 111, that means user removed our sensor, we can start again from step 2. Otherwise we should be able to append data.  
  
## Register new sensor  
In the registration process you can create sensor automatically, and in return get *sensorid* and *token*! You can also supply default values for fields, like Display Name, Unit, Color etc.  
  
To register sensor you need to make a GET request to the following url:  
`http://yourip/api/action,register/title,ExampleSensor/description,Hello%20World` 
  
You can also send values for fields in GET format like this:  
`?FIELD,KEY=VALUE&ANOTHER_FIELD,KEY=VALUE`
   
*field* - Unique, all lowercase field name. Later you will send data to the sensorshub using this name, for e.g. *temp*  
*key* - Field key to set, see *Field keys* below  
*value* - Value for the key  
  
**Field keys**  
*display_name* - Display name, for e.g. *Temperature*  
*unit* - Unit, for e.g. *C*  
*icon* - Font awesome icon, for. e.g. *fa-sun-o*  
*color* - Color of the field in hex format, without hashtag. for e.g. *FF0000*  
*type* - Type of the field, see *Field types* below

**Field types**  
*0* - Float (default)  
*1* - Integer  
*2* - Boolean (For switches, ON/OFF)  
*3* - Percent (Just float, but treated as percentage)  
  
**Example url**  
`http://yourip/api/action,register/title,Hello%20World/description,Hello?bat,display_name=Battery&bat,unit=v&bat,icon=fa-battery-full&bat,color=00AAFF&temp,display_name=Thermometer`  
In above example we are creating the sensor *Hello world* with description *Hello* and two fields:  
Field *bat* with display name: *Battery*, unit: *v*, icon: *fa-battery-full* and color: *00AAFF*  
Field *temp* with just display name: *Thermometer*  
  
Below is example for registering one of my sensors:  
`http://sensors.skew.tk/api/action,register/title,ESP8266%20Sensor/description,Basic%20sensor?temp1,display_name=outside&temp1,unit=C&bat,display_name=battery&bat,unit=v&bat,color=00AAFF`

### Response codes  
**120** - You need to supply sensor title. e.g. "/title,HelloWorld"  
**121** - You need to supply sensor description. e.g. "/description,Hey%20You"  
**122** - Sensor with that title already exist, maybe you already registered this sensor?  
**20** - All ok, sensor registered  