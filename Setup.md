## Installation

### Pull repo
```shell
$ git clone https://github.com/gold-team-pdx/beautiful-portland.git
```

### Install Yarn
Configure the package repository
```shell
$ curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
$ echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list
```

Update all your package lists
```shell
$ sudo apt-get update
```

Install yarn
```shell
$ sudo apt-get install yarn
```

### Install Docker
Install the docker.io
```shell
$ sudo apt-get install docker.io
```
Install the docker-compose
```shell
$ sudo curl -L "https://github.com/docker/compose/releases/download/1.23.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
$ sudo chmod +x /usr/local/bin/docker-compose
```
given non-root user 'sudo' equivalent  permission
```shell
$ sudo groupadd docker
$ sudo usermod -aG docker $USER
```

once you finish install and given non-root user permission
```shell
$ reboot
```

will trigger the script in packages/api/scripts/ to start it, and pull s3-minio image
```shell
$ yarn build
``` 
### Run
```shell
$ yarn start
```