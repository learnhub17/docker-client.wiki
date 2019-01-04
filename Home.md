Welcome to the docker-client wiki!
For running this code, create a folder with name **daemon-client** with below scripts and copyfolder under **$HOME\appdata** :  

`init.ps1, dockerrun.ps1, env.ps1, taskschedule.ps1, update.ps1,`  

For Setting taskscheduler and starting container without logging:
> powershell.exe C:\Users\demo\AppData\docker-client\init.ps1 E:\ v

or,
For Setting taskscheduler and starting container with logging:
> powershell.exe C:\Users\demo\AppData\docker-client\init.ps1 E:\ v >> C:\Users\demo\AppData\docker-client\logs\init.log

Where,
E: is mount directory
v: is client version to run

For updating client version:
> powershell.exe C:\Users\demo\AppData\docker-client\update.ps1 E:\ v1 v >> C:\Users\demo\AppData\docker-client\logs\update.log

Where,
E: is mount directory
v1: is updated client version
v: is old client version