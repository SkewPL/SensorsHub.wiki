### Starting server
To start a server you can simply run it with command:  
  
`python3 run.py`  
  
By default web server starts on port 80, and host "0.0.0.0" (Any interface). You can change it later in settings. If port 80 is already used, SensorsHub will fail to start, but it will create config.json where you can change port and try starting again. Alternatively you can start server with --port option.  
  
**Default credentials: admin/admin. Please change them ASAP in Settings page.**  
  
### Commandline options  
Most of the config options you can override by commandline. Be aware that these options are temporary, if you remove them from command line SensorsHub will use default values, or values from config file. If you want them to stay, just go to the Settings page, and click Update button.  
  
`--port 80`  
Changing web server port  
  
`--host 0.0.0.0`  
Changing web server host  
  
`--dark_theme`  
Use dark theme instead of light