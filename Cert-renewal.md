There are many approaches to handling SSL certificates. This page simply documents the strategy currently in use. Feel free to use the approach that makes sense to your situation.

* Stop Nginx container by navigating to portal directory and running `docker stop spotlight_web_1`
* Run Let's Encrypt renewal: `certbot certonly`
* Select the option to spin up a temporary webserver
* Copy the files found inside the archive folder of the Let's Encrypt directory to the same folder structure found inside the portal's nginx directory.
* Restart Nginx by running `docker-compose -p spotlight -f docker-compose-production.yml up --build -d web`
* Reload portal home page in browser and confirm cert's renewal