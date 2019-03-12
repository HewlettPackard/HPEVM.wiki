# VotlDB README:
***
### To mount the folder in the docker container, please use the following command. 
docker run -it -v /home/tdc:/mnt ff2b55a78ebe  
docker run -it -v [system folder:docker mount path] [Docker **image** ID]

### To limit the docker memory, please use the following command.  
docker update --memory="16g" --memory-swap="32g" 4d8cca49af52  
docker update [Physical memory][Physical memory + swap][Docker **container** ID]

### TODO:  
Modify the Java code for dumping the performance results during the testing.  
https://github.com/VoltDB/voltdb/blob/master/tests/test_apps/tpcc/client/com/MyTPCC.java
