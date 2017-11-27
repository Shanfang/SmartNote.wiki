## Table of Contents
1. [Database Structure](#s)
2. [MongoDB Installation & Start](#ss)
3. [Connect to Server](#sss)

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

[nodemon] 1.12.1
[nodemon] to restart at any time, enter `rs`
[nodemon] watching: *.*
[nodemon] starting `babel-node ./src/app.js`
koa deprecated Support for generators will be removed in v3. See the documentation for examples of how to convert old middleware https://github.com/koajs/koa/blob/master/docs/migration.md src/app.js:41:5
Listening port3002
Environment variablesundefined
mongodb://localhost:27017/microDev sucessfully connected