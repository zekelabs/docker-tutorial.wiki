### Start docker in REHL or centos
* $ sudo yum install -y yum-utils
* $ sudo yum-config-manager \
* --add-repo \
* https://download.docker.com/linux/centos/docker-ce.repo
* $ sudo yum install docker
* $ sudo systemctl start docker

### Validation
* docker run hello-world

### Install docker compose
* sudo curl -L "https://github.com/docker/compose/releases/download/1.24.1/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
* sudo chmod +x /usr/local/bin/docker-compose
* sudo ln -s /usr/local/bin/docker-compose /usr/bin/docker-compose