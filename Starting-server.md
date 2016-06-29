## Starting server
If you installed SensorsHub with install.sh script, then it's pretty easy:  
You can start server using: `sudo service sensorshub start`  
If you want to stop server: `sudo service sensorshub stop`  
  
If port 80 is already used, SensorsHub will fail to start, but it will create config.json where you can change port and try starting again. You can also start Sensorshub manually with --port option (see below).  
  
**Default credentials: admin/admin. Please change them ASAP in Settings page.**  
  
## Starting manually  
If you don't want to use services, you can start server manually just be executing `python3 run.py` and stop it by pressing CTRL+C.  
  
To start in background just add `&` at the end: `python3 run.py &` (Note that CTRL+C no longer works.)  

## Commandline options  
Most of the config options you can override by commandline. Be aware that these options are temporary, if you remove them from command line SensorsHub will use default values, or values from config file. If you want them to stay, just go to the Settings page, and click Update button.  
  
`--port 80`  
Changing web server port  
  
`--host 0.0.0.0`  
Changing web server host  
  
`--dark_theme`  
Use dark theme instead of light