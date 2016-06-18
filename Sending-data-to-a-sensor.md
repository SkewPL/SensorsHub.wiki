## Requirements  
**You need unique SENSORID and own TOKEN.** If you already have these, great! You can proceed to the "Sending data". 
Otherwise, there are two ways to obtain them:  
 * Manually from user, which is not recommended 
 * Automatically through registration (recommended), to see how: [Registering new sensor](https://github.com/SkewPL/SensorsHub/wiki/Registering-new-sensor)  
  
## Sending data  
Each sensor can have multiple fields, for e.g. Temperature outside, Temperature inside, Battery. Appropriate fields will be created automatically when you first send data to them. So, let's begin!  
  
To send the data, just make a GET request to the following URL:  
  
`http://yourip/api/action,append/sensorid,YOURSENSORID/token,YOURTOKEN/?field1=value1&field2=value2&field3=value3`  
  
As you can see, it's pretty easy. You only need to supply SensorID and Token, both generated in sensor creation process. Then you can send fields using GET format. You can also use POST if you want.  
  
If field does not exist, it will be automatically created.  
  
Below is example for one of my sensors:  
  
`http://sensors.skew.tk/api/action,append/sensorid,0/token,VMSC80DWGLVB3YSY/?temp1=24.1&temp2=16.2&bat=4.01`  
  
## Response  
Response is in JSON format, these two fields are always present:  
code - Response code, values from 0 to 99 mean success, and from 100 to 200 mean error. More explanation below.  
message - Human readable message, what went wrong / what succeed.  
  
### Response codes  
**100** - No "action" argument found, you need to specify what you want to do. e.g. "/api/action,append"  
**110** - No "sensorid" argument found, you need to specify which sensor you want to update. e.g. "/sensorid,0"  
**111** - Sensor with supplied id does not exist, make sure that ID is correct and sensor exist.  
**112** - Token is not supplied or is wrong. e.g. "/token,VMSC80DWGLVB3YSY"  
**113** - Parsing url error, all fields must be floats. e.g. "?field1=value1&field2=value2"  
**114** - Sensor is not active, data will not be appended. Wait some longer time, maybe user will activate sensor  
**10** - Everything ok, all fields has been updated.  

