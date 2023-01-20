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
