# Fastest Start for Tateserver

This process will: 
  - install docker on ubuntu
  - download required docker images from dockerhub
  - download data for tate-server and mazacoin blockdata
  - copy that data to your local disk
  - start a mazacoind+tateserver docker container
  - reindex mazacoin blockdata

### Install Docker
  - Example below is for installing on **UBUNTU**
  - Follow instructions on https://docs.docker.com OR
  - <code> curl -sSL https://get.docker.com | sudo /bin/bash -x </code> OR
  - Use the following:

        #!/bin/bash
        sudo apt-get update
        sudo apt-get -y install linux-image-extra-$(uname -r)
        curl -sSL https://get.docker.com/ubuntu | sudo /bin/bash -x


### Pull & Copy Data

    docker pull mazaclub/tateserver-data
    mkdir -pv /some/path/TATE/var/tate-server
    docker run -it --rm -v /some/path/TATE/var/tate-server:/data/tate mazaclub/tateserver-data /drop-ship.sh tate
    mkdir -pv /some/path/TATE/home/maza
    docker run -it --rm -v /some/path/TATE/home/maza:/data/maza mazaclub/tateserver-data /drop-ship.sh maza

  
### Run tateserver-mazacoind container

    docker pull mazaclub/tateserver-mazacoind
    docker run -d \
     --restart=always \
     -v /some/path/TATE/var/tate-server:/var/tate-server \
     -v /some/path/TATE/home/maza:/home/maza \
     -e HOSTNAME=your.public.fqdn \
     -h your.public.fqdn \
     mazaclub/tateserver-mazacoind



