# Deployment

Deployment will be done using Docker. Before deploying make sure you have docker installed and running.

## Folder contents

In the project you'll see just a few folders:

* Conf
* Pkg
* Public

In the conf folder the default config can be set.

In the PKG folder is a `api` folder which leads to a index.go. In this file I've changed the text grafana to roomsensors.

The main folder, where all the changes are done, is the public folder. This folder contains the front-end for the dashboard.

## Deploying

Deployment is easy as one two three. First you'll need to `cd` to the correct folder. From here you only need to run these two commands:

`docker build --tag customgrafana .` - This command will build the image using the folders inside of the git project.

`docker run -d -p 3000:3000 customgrafana` - This command will start the grafana dashboard using our custom image.

If everything went correct you should be able to go to ``your-ip.com:3000`` to be greeted with a fresh grafana dashboard in our own fontys style.