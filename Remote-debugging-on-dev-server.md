This will enable remote debugging on a dev server. Keep in mind that this is only valid for one deploy. Once another commit gets pushed all config files will be overwritten.

## Add JVM flag
Prepend `-jvm-debug 5005` flag to `DAEMON_ARGS` in init script `/etc/init.d/oxalis-{branch}`. 
```
DAEMON_ARGS="-jvm-debug 5005 -J-Xmx5G -J-Xms1G ..."
```

## Restart server
```
sudo systemctl daemon-reload
sudo systemctl restart oxalis-{branch}
```
Try a different debug port if the server shouldn't restart.

## Add ssh tunnel to your local machine
tbd