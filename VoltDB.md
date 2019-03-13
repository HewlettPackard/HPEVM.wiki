### Docker
  * Using ubuntu 14.04: docker pull ubuntu:14:04
  * Initial docker image: docker run -it --memory="16G" --memory-swap="16G" -v /home/tdc/git:/mnt ubuntu:14.04
  * Install necessary package: apt-get install build-essential openjdk-7-jdk Dialog screen python vim
  * Build the Voltdb code: ant -Djmemcheck=NO_MEMCHECK

### Run Voltdb TPC-C in the same docker image
  * Run Server: ./run.sh server
  * Run Client: ./run.sh client

### TODO:  
Modify the Java code for dumping the performance results during the testing.  
https://github.com/VoltDB/voltdb/blob/master/tests/test_apps/tpcc/client/com/MyTPCC.java
