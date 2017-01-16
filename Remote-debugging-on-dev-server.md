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
```
ssh <mpg-rzg username>@dev.oxalis.at -L 5005:localhost:5005
```
Or (for more convenience) add the following to your `~/.ssh/config` file
```
Host oxalis-dev
	HostName dev.oxalis.at
	LocalForward 27019 127.0.0.1:27017 # mongo
	LocalForward 5005 127.0.0.1:5005   # jvm-debug
	User <mpg-rzg username>
```
and then connect via
```
ssh oxalis-dev
```
Then proceed as with local debugging.