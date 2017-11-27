## Table of Contents
1. [Database Structure](#s)
2. [MongoDB Installation & Start](#ss)
3. [Connect to Server](#sss)

<h2 id="s">Database Structure</h2> 
module.exports = {
  env: 'development', //ENVIRONMENT NAME
  port: 3002,         //SERVER PORT NUMBER
  mongodb_url: 'mongodb://localhost:27017/microDev',    //DATABASE Address
}
DATABASE Address: `mongodb://localhost:27017/microDev`.


<h2 id="ss">MongoDB Installation & Start</h2> 

1. **Install MongoDB**: run commands `brew update` and `brew install mongodb`.
2. **First Setting Up**: run `mkdir -p /data/db` to create a folder in the default location where the Mongo data files will be stored.
3. **Permission Setting**: run ``sudo chown -R `id -un` /data/db`` to make sure that the /data/db directory has the right permissions.
4. **Start Database**: run `mongod` in the terminal to start the Mongo daemon, this step starts the Mongo serever.
5. **Exit mongo service**:
- To exit the Mongo shell run `quit()`
- to quit the Mongo daemon, press <kbd>Ctrl + C</kbd>.

<h2 id="sss">Connect to Server</h2> 

1. Go to folder server by `cd server/` and run `npm install` and `npm run dev`.
2. Successfully connection shows
>Listening port3002

>Environment variablesundefined

>mongodb://localhost:27017/microDev sucessfully connected