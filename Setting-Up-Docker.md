### Start docker in REHL or centos
* $ sudo yum install -y yum-utils
* $ sudo yum-config-manager \
* --add-repo \
* https://download.docker.com/linux/centos/docker-ce.repo
* $ sudo yum install docker
* $ sudo systemctl start docker

### Validation
* docker run hello-world