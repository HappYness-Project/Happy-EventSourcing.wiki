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

