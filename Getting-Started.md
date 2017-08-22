## What you need

- Nodejs
- Npm (Node package manager)
- Redis server
- MongoDB
- a clone of the Civitas repo

## How to install 

- First download and install all the dependencies
- Navigate to `server` folder and run npm install
- Then navigate to each services folder (gateway, user, ...) and run npm install (each service manages its own dependencies)
- Run the redis server: `redis-server`
- Run node index.js in each of the service's route folder:
`\Civitas\server\gateway$ node index.js`
`\Civitas\server\user$ node index.js`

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
 