Database Structure.

MongoDB Installation & Start.

Connect to server.

## Table of Contents
1. [Development](#develop)
2. [Deploy](#deploy)
3. [Build](#build)
4. [Dependencies](#depend)
5. [Testing](#test)

<h2 id="develop">Development</h2> 

1. Install MongoDB using commands `brew update` and `brew install mongodb`.
2. First setting up, create the “db” directory. This is where the Mongo data files will live. You can create the directory in the default location by running `mkdir -p /data/db`
3. Make sure that the /data/db directory has the right permissions by running ``sudo chown -R `id -un` /data/db``.
4. **Start Database**: run `mongod` in the terminal to start the the Mongo daemon, this step starts the Mongo serever.


4. For Server part, go to folder server by `cd server/`.
Run `npm install` and `npm run dev`.

5. Exit mongo service:
- To exit the Mongo shell run `quit()`
- to quit the Mongo daemon, hit `ctrl-c`.