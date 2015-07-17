* Install VirtualBox from https://www.virtualbox.org/wiki/Downloads.
* Download Ubuntu 15.04 (the ISO image) from the Ubuntu website
* Create a new VM in VirtualBox with Ubuntu 15.04 following: http://www.wikihow.com/Install-Ubuntu-on-VirtualBox
* Once you have created your machine, power it on and install docker following the instructions on the docker site: https://nidget.wordpress.com/2015/02/13/how-to-install-docker-in-ubuntu-14-04-and-up/.  Note that for 15.04, after docker is installed it is not enabled to run.  Run `systemctl enable docker` and follow it up with `sudo service docker restart`.  Run `sudo docker info` to ensure docker has started properly.
* Now we will try to mount the quetzal workspace in the VM.  To do so, while the machine is powered on, go to the menu in the guest machine, select `Devices` and then choose `Insert Guest Additions CD Image`.  Run whatever is on the CD, then power down the VM.
* In the VirtualBox application menu, choose the VM you just created, click on Settings, and under shared folders, find the path to quetzalRDF to share it.
* Power up the machine.  You will be able to see the shared folder under `/media/sf_quetzalRDF`.  You need to `sudo adduser <your user id> vboxsf`. If you do not see anything in that folder, try installing `sudo apt-get install virtualbox-guest-dkms` to get the directory to show up.
* Install the tools on the VM: defaultjre and gawk `sudo apt-get install default-jre` and `sudo apt-get install gawk` and download and untar spark 1.4.0, export $SPARK_HOME=<path to spark installation> into the shell.
* Now get spark through docker using instructions at: https://github.com/sequenceiq/docker-spark.  You need to issue just the following commands:
1. `sudo docker pull sequenceiq/spark:1.4.0`
2. `sudo docker run -it -p 10000:10000 -e PASSWD=<passwd> -h sandbox sequenceiq/spark:1.4.0 bash`.  This command will put you in the spark container with a bash command. Type `jps` to ensure that you have the NodeManager, SecondaryNameNode, NameNode, DataNode, ResourceManager etc created properly.  **This step does not work properly in ubuntu 14.**
3. `/usr/local/spark/sbin/start-thriftserver.sh` to start the thrift server.  You can run: `until netstat -anlp | grep 10000; do sleep 10; done` to ensure that Hive's thrift server interface has started and is running on port 10000.

  