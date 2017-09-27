## What you need

- Nodejs (v8.4.0)
- Npm (v5.3.0)
- Redis server (v2.8.4)
- MongoDB v3.4.7
- a clone of the Civitas repo
- PM2

## How to install 

- First download and install all the dependencies
- Navigate to `server` folder and run npm install
- Then navigate to each services folder (gateway, user, ...) and run npm install (each service manages its own dependencies)
- Run the redis server: `redis-server`
- Before you run the services, you should create the application log files for each service: 
`/var/log/civitas/gateway/application.log` and `/var/log/civitas/user/application.log`. Make sure your user is the owner of those files and not root. If you are using a different environment other than linux, change the log path for all the services (gateway, user, ...) to point to your desired location. The way you do this is that from `config/default.js` you copy the `logging` config over to `config/development.js` and change the `filename` to point to your location

## How to run the services 
- Start all the services using PM2, in `Civitas/server` folder run `pm2 start ecosystem.config.js`
- To stop all the services, run `pm2 stop ecosystem.config.js`
- To remove services from PM2 so the services are no longer monitored, run `pm2 delete ecosystem.config.js`
- http://pm2.keymetrics.io/docs/usage/application-declaration/#cli
- To start individual service, run node index.js in each of the service's route folder:
`\Civitas\server\gateway$ node index.js`
`\Civitas\server\civitas$ node index.js`

## How to contribute
### Branches naming convention
 - a branch name is made of 3 parts: 1)type(feature, bug-fix, hot-fix) 2) description 3)ticket number. Ex:
  `feature-pub-sub-adapter-1`
  `bug-fix-pub-sub-adapter-1`
### Commenting your code
 - Make sure you include a brief commit header and description
 - Add the ticket number to the bottom of the commit message. ex 
 ```
 Created the skeleton of pub sub adapter

 The main class and main methods were added

 #1

 ```

### Creating a PR
- The feature branch for which the PR is created should always be based off of the `development` branch

### Merging a PR
- Each PR should at least be reviewed and tested by one other developer before it can be merged
 
