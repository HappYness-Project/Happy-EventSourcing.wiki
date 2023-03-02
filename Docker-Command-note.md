# Command note.

### Access to the kafka through docker.
`docker exec -it --user root happynessproject-kafka-1 bash`.
Press `ctrl-D` for leaving the container.


### Remove all containers:

docker rm 
docker ps -a -q

Remove all “Exited” containers:

`docker rm $(docker ps -a | grep 'Exited' | awk '{print $1}')`

Remove all images matching a name:

`docker rmi $(docker images | grep MYNAME_ | awk '{print $3}')`


![image](https://user-images.githubusercontent.com/22693265/215002890-39445f6f-b661-44f9-8070-a88df89568a9.png)



#### Docker Log check
`docker logs --tail 50 --follow --timestamps {Container name}`


# Docker Desktop Issues.

## Docker Desktop - lxssManager hangs in stopping

### Cause
![image](https://user-images.githubusercontent.com/22693265/220522114-d12607dd-8d83-4140-9468-ef68b9e35210.png)

### Solution
Type this: `tasklist /svc /fi "imagename eq svchost.exe" | findstr LxssManager`
> Grab the returned PID, then run task manager as administrator, in the details tab, search for the svchost.exe containing the PID, right click it and select 'end process tree'.


Ref:
https://stackoverflow.com/questions/70567543/cant-restart-wsl2-lxssmanager-hangs-in-stopping-state-how-to-restart



## How to check kafka version

![image](https://user-images.githubusercontent.com/22693265/222520220-bc7a600a-efa4-4af7-b700-e52e2327e870.png)
