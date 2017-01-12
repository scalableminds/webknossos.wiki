Data stores are automatically deployed and started

### Install the latest version (DOES NOT WORK IN GARCHING!)
```
sudo apt-get update && sudo apt-get install standalone-datastore-master
```

### Install a version in garching
```
./standalone-datastore_install.sh <version>
```
### Restart a data store
```
sudo systemctl restart standalone-datastore.service
rm /usr/lib/standalone-datastore-master/RUNNING_PID
```