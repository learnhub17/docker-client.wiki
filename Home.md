Welcome to the docker-client wiki!

For Setting taskscheduler and starting container without:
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