### Install new version
SSH to oxalis.at

```
install_oxalis <version>
```

### DB Backup location
The different service database dumps get stored on the server at ```/srv/database/backup-*```

### Manually restart
```
sudo rm /usr/lib/oxalis-master/RUNNING_PID
sudo service oxalis-master restart
```