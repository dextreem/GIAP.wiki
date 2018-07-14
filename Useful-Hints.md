On this page you will find additional hints and tips

## MySQL
Scripts to initialize the database structure can be found [here](https://github.com/dextreem/DBU-MT-repo/tree/master/code/API/src/main/resources/SQL).
Especially the file `reinit_all_tables.sql` is interesting (**TODO: Mark which tables are essential and which can get removed**).
The other scripts do pre-fill the table for testing purpose

## Testing
The API supports JUnit tests, but they are deprecated and currently commented out. Feel free to add proper tests.

## SSL for the WebSockets
When you want to secure the WebSocket connection using as _self-signed_ certificate, this is the procedure you need to do. This procedure is also needed when you aim to use Firefox and Internet Explorer.
Both browsers does not support a direct wss connection to the backend, that's why you need to set up a ws-tunnel proxy (Apache only, but nginx should be somewhat similar):
* Install/activate the proxy_wstunnel: `a2enmod proxy_wstunnel`
* Add the proxy connection to your Apache configuration:

> ProxyPass /ws/wscon/ ws://127.0.0.1:8025/ws/wscon/

> ProxyPassReverse /ws/wscon/ ws://127.0.0.1:8025/ws/wscon/
* Set the SSL option of the API (`settings.properties`) to **no**
* Set the front-end connection (in `js/statics.js`): `var SERVER_URL='wss://[YOUR_DOMAIN]/ws/wscon/';`. Note the second 's' in **wss**.
