## Upgrading Node

- Just run the following commands in the same order (https://davidwalsh.name/upgrade-nodejs)
```
sudo npm cache clean -f
sudo npm install -g n
sudo n stable
```
## Upgrading Mongo in Ubuntu

- First need to uninstall the current version of mongo
```
sudo service mongod stop
sudo apt-get purge mongodb-org*

```
- Then follow the instructions in https://tecadmin.net/install-mongodb-on-ubuntu/#

## Node Redis
https://www.sitepoint.com/using-redis-node-js/
http://redis.js.org/

## ES6 new features

https://github.com/lukehoban/es6features

## Async/Await

https://blog.risingstack.com/mastering-async-await-in-nodejs/

## Some cool libs that we may wanna use:
https://github.com/chriso/validator.js

## Mongo GeoSpatial
https://docs.mongodb.com/manual/reference/geojson/
https://docs.mongodb.com/manual/geospatial-queries/