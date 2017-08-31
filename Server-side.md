### Hosting

![HTML CSS JS](https://raw.githubusercontent.com/172926/tobuy-app/master/www/img/node.js.png)

Server side of the application is hosted on AWS Cloud EC2 service using Node.js as a web server.

### Installation

`#!/bin/bash`

`sudo yum update -y`

`curl --silent --location https://rpm.nodesource.com/setup_7.x | sudo bash -`

`sudo yum -y install nodejs`

`sudo npm install -g node-autostart`

`sudo mkdir /tobuy`

`cd /tobuy`

`sudo git cone https://github.com/172926/tobuy-app.git`

Before starting the server make sure you have correct db data(link, credentials) in ../server.js

`sudo PORT=8081 npm start`
