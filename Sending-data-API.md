### Creating a sensor
First off, you need to create your sensor, if you haven't done that already see: [Creating a sensor](https://github.com/SkewPL/SensorsHub/wiki/Creating-a-sensor)  
  
When you have your own SensorID and Token, you can send data to the SensorsHub easly. Each sensor can have multiple fields, for e.g. Temperature outside, Temperature inside, Battery. Appropriate fields will be created automatically when you first send data to them. So, let's begin!  

### Sending data
To send the data, you need to make a GET request to the following URL:  
  
`http://yourip/api/action,append/sensorid,YOURSENSORID/token,YOURTOKEN/?field1=value1&field2=value2&field3=value3`  
  
As you can see, it's pretty easy. You only need to supply SensorID and Token, both generated in sensor creation process. Then you can send fields using GET format. You can also use POST if you want.  
  
If field does not exist, it will be automatically created.  
  
Below is example for one of my sensors:  
  
`http://sensors.skew.tk/api/action,append/sensorid,0/token,VMSC80DWGLVB3YSY/?temp1=24.1&temp2=16.2&bat=4.01`  
  
### Response  
Response is in JSON format, these two fields are always present:  
code - Response code, values from 0 to 99 mean success, and from 100 to 200 mean error. More explanation below.  
message - Human readable message, what went wrong / what succeed.  
  
### Response codes  
**Global values:**  
**100** - No "action" argument found, you need to specify what you want to do. e.g. "/api/action,append"  
  
**Append action:**  
**110** - No "sensorid" argument found, you need to specify which sensor you want to update. e.g. "/sensorid,0"  
**111** - Sensor with supplied id does not exist, make sure that ID is correct and sensor exist.  
**112** - Token is not supplied or is wrong. e.g. "/token,VMSC80DWGLVB3YSY"  
**113** - Parsing url error, all fields must be floats. e.g. "?field1=value1&field2=value2"  
**114** - Sensor is not active, data will not be appended. Wait some longer time, maybe user will activate sensor  
**10** - Everything ok, all fields has been updated.  

