This page consists of hints to deploy the platform on a Linux server.
To be more specific, this method is known as working for Ubuntu 16.04 server.

### Webserver
* Install Apache webserver (self-explaining)
* (SSL) If you want to use ssl, install the [letsencrypt](https://www.digitalocean.com/community/tutorials/how-to-secure-apache-with-let-s-encrypt-on-ubuntu-16-04) tools and create a official-signed certificate (this is really awesome).
* (SSL) Letsencrypt also builds proper apache config files for you
* (SSL) If you want to secure the WebSocket connection, have a look at the additional hints.

### Deploy frontend
* Simply copy the content of `frontend` to `/var/www/html/` (depends on your system), deleting all the present files.
* Make the user `www-data` the owner of `var/www/html`: `chown -R www-data:www-data /var/www/html/`.

### Deploy backend
* Use the [latest build](https://github.com/dextreem/GIAP/tree/master/code/API/versions) of the API, unzip the tar ball and run the jar file.
* Make sure MySQL is running and the connection is properly defined in `props/settings.properties`
* Then you can simply run the API: `java -jar API.jar`. Logs can be found at `logs/log.log`
* To run the API in the background (even when you are logged out), use screen: `screen -dmS api bash -c 'java -jar /path/to/API/API.jar'`
