## Prerequisites
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/d/d9/Node.js_logo.svg/1200px-Node.js_logo.svg.png" height="48">
&nbsp;
<img src="https://yarnpkg.com/assets/og_image.png" height="45">
&nbsp;
<img src="https://cdn-images-1.medium.com/max/1200/1*Yo7ixCaV3BGK-vrNKdPwAg.png" height="55">

- [x] Node.js, latest
- [x] yarn, latest
- [x] docker.io and docker-compose, latest

## Linux User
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
***

## Windows User
### Pre-reqs Installation 
- [x] Download repo
https://github.com/gold-team-pdx/beautiful-portland/archive/master.zip
- [x] Install Node
https://nodejs.org/dist/v10.15.3/node-v10.15.3-x64.msi
- [x] Install Yarn
https://yarnpkg.com/latest.msi
- [x] Install Docker Desktop
https://download.docker.com/win/stable/Docker%20for%20Windows%20Installer.exe

### Run
Open bash commander in beautiful-portland folder that you download earlier.
```shell
$ yarn bootstrap
$ yarn build
$ yarn start
```