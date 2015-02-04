# Getting Started with PostgreSQL
## Set up Quetzal with Docker with Linux (recommended)
* Install docker using package manager (instructions are available on the docker website).  The following instructions were tested on Ubuntu 14.10.

* Clone the code from the github repository.

* ``cd ~/git/quetzal/com.ibm.research.quetzal.core/docker/postgresql``

* Build the base docker image for the project:
`sudo docker build --no-cache --rm -t "ibmresearch/quetzal_postgres" .``  What this step does is build a docker container with Ubuntu as the OS, pre-populated with the quetzal code, as cloned from the git repository, and the postgreSQL server and client code installed. The -rm option removes all intermediate images in the build process, -t refers to the tag given to the image so we can re-use it later, and --no-cache tells the system to build from scratch without consulting left over images.

* Copy the nt file you want to load into /tmp/test by: `cp test.nt /tmp/test.nt``

* `sudo docker run -i -t -v /tmp/test:/tmp/test ibmresearch/quetzal_postgres /bin/bash``.  This step will now run the docker container, and log you in as a postgres user, and put you in a directory called /data.  The volume in the host machine `/tmp/test`` is mapped to `/tmp/test`` inside the container. 

* `cp /tmp/test.nt /data`` so the rest of the scripts can access the nt file to load.

*  `bash quetzal/com.ibm.research.quetzal.core/docker/postgresql/runLoadPostgres.sh``

You should see output like:

`INSERT INTO kb_TOPKSTATS(TYPE, GRAPH , CNT)select 'graph',gid,count(*) as COUNT  from quetzal.kb_DS group by GID having count(*) > 100000 order by  count(*) fetch first 5000 rows only
INSERT INTO kb_TOPKSTATS(TYPE , CNT)VALUES('nr_triples',5)``

## Set up Quetzal with Docker on non-Linux OSes:

* Install Vagrant, and VirtualBox.

* Clone the code from the github repository.

* cd into sparqltosqlbase, and type: ``vagrant up`` 

* Vagrant will launch an Ubuntu image and will map the sparqltosqlbase to /vagrant in the VM.

* ssh into a vagrant VM with: ``vagrant ssh``

* ``cd /vagrant/docker/baseImage``

* To build the base docker image (this will take a bit of time) for the project: 
``sudo docker build --no-cache --rm -t "ibmresearch/quetzal" .`` . What this step does is build a docker container with Ubuntu as the OS, pre-populated with the quetzal code, as cloned from the git repository (the Dockerfile in that directory contains the set of commands to build). The -rm option removes all intermediate images in the build process, -t refers to the tag given to the image so we can re-use it later, and --no-cache tells the system to build from scratch without consulting left over images.

## Set up Quetzal Container for Loading into PostgreSQL with Docker
* To load data, we need to build an image customized for loading data. ``cd /vagrant/docker/load``

* Run: ``sudo docker build --no-cache --rm -t "ibmresearch/quetzalload" .``

## Set up Quetzal Container for Querying PostgreSQL with Docker
* To query data, we need to build an image customized for querying data ``cd /vagrant/docker/queryImage``

* Run: ``sudo docker build --no-cache --rm -t "ibmresearch/quetzalquery" .``

* To load data, the load image ibmresearch/quetzalload currently is specialized to load into PostgreSQL. Our first step is to build a data volume PostgreSQL container which can hold the data we create for a given dataset. This data volume container is a way of persisting the data created by Postgresql. That is the container is a standalone thing which persists even after the container using it dies. To do so type: ``docker run -d -v /var/lib/postgresql/data --name lubm postgres echo Data-only container`` The -d option tells docker to run this as a daemon, -v specifies the actual volume in the container, and --name is the in our case the dataset that we want to call it (as an example, its LUBM). Note that the location of /var/lib/postgresql/data is critical -- this is where the docker image for Postgresql is wired to find its data -- using some other file location here will cause Postgresql to not find anything after the load.

* Now we will launch the Postgresql docker container, using this specific volume we created. Note we could create a second dataset for SP2B using: ``docker run -d -v /var/lib/postgresql/data --name sp2b postgres echo Data-only container``and use this to connect to a different Postgresql container. To continue with the lubm example, launch a Postgresql container with lubm using: ``docker run -d --volumes-from lubm postgres`` The -d option once again tells Docker to keep the container running, and the --volumes-from tells it to use lubm as its data volume. Any commands issued against this container to Postgresql will then persist the changes in lubm.

* Copy the nt file we want to process into the /sparqltosqlbase/lubm directory (you will need to create that directory). This is just so we can once again "see" the data directory in our Vagrant VM.

* Now we need to find the name of our running docker container we just launched for Postgresql so we can link to it using Docker's rather neat trick of linking. Type: ``sudo docker ps``

You will see something that looks like this:

``CONTAINER ID IMAGE COMMAND CREATED STATUS PORTS NAMES fef2b8f56eac postgres:latest "/docker-entrypoint. 12 hours ago Up 12 hours 5432/tcp sharp_feynman``

ps tells us all running containers, their ports they are listening to (which for Postgresql is 5432) and a user friendly name that the system generates (in this case, its sharp_feynman. All names in Docker are rather clever like this one).

Now we want to run the load a container spawned from our ibmresearch/quetzalload image, but linked to this Postgresql container. Type: ``sudo docker run --link sharp_feynman:postgres --env CREATE_DB=true -v /vagrant/lubm:/data --rm ibmresearch/quetzalload`` Several things are happening here. First we link to the container sharp_feynman (the name of the running container will be different for each run), which means the IP address of sharp_feynman and its ports get set as environment variables in our new client container spawned from the ibmresearch/quetzalload image, so we can refer to those in our client program having no idea what they are from run to run. Second, we set an environment variable telling the system to create a new database for us. Third, we mount a directory that contains our nt file on our host Vagrant VM /vagrant/lubm to /data in the container. All operations within the container then can operate on the /data directory with no knowledge of what the original data was. --rm is familiar now, and we have our image that we use to spawn a new container instance which is ibmresearch/quetzalload. Once you do this, the system will run all the load scripts setting the parameters correctly based on the hardware you are on. You should see the output of the load scripts at this point.

Once we have a loaded data volume container, we can query it. Type: ``sudo docker run --link sharp_feynman:postgres --rm ibmresearch/quetzalquery LUBM 100k Postgresql``

The last 3 arguments get passed on to a shell script which figures out which benchmark's Junit test should be run (100k checks for which set of answers we should compare against). This script is still in progress, and will evolve as we generalize the query.

One big gotcha with this whole process that running ANY VPN tunnel seems to confuse the networking in VirtualBox. On a Mac OSX, the way to get around the problem is to type: ``sudo ipfw -a list | grep 'deny'`` Then type: ``sudo ipfw delete <$1 from the prior output which is the ID of the process>``