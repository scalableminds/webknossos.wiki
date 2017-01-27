# DEPRECATED
## High-level guide
* Buy a server (and wait for it to be delivered)
* Setup RAID, partitions and hostname (in rescue system)
* Bootstrap Salt (`debian-jessie-bootstrap.sh`), accept key on master (`salt-key -a <hostname>`)
* Add organization `salt "<hostname>" grains.setval organization scm`
* Add users and groups (`$SALTYSCM/pillar/{groups.sls,binary-data.sls}`), add password (`$SALTYSCM/salt/users/mksecurehash.sh` -> `$SALTYSCM/pillar/secret/binary-data/init.sls`)
* Add roles `salt "<hostname>" grains.append role binaryDataHost`
* Add addons `salt "<hostname>" grains.append addon nginx` (nginx, mongodb, jdk, repo_user)
* Install webKnossos `apt-cache madison oxalis-relase`, `apt-get install oxalis-release=1.0.0-2637`
* Setup DNS and domains
* Buy and setup a SSL certificate
* Setup webKnossos teams `mongo localhost/oxalis-release` `db.teams.insert({ "name" : "West Virginia University", "roles" : [ { "name" : "user" }, { "name" : "admin" } ] })`
* set `LC_ALL=en_US.UTF-8` in `/etc/environment`
* Send out credentials
* Setup server maintenance
  * Logrotation
  * iptables
  * automatic updates of important packages
  * swap
  * etc.

## Systemd unit file 
/lib/systemd/system/oxalis-release.service
```
[Unit]
Description=oxalis-release

[Service]
ExecStart=/usr/lib/oxalis-release/bin/oxalis -Dlogger.file=/usr/lib/oxalis-release/syslogger.xml -Dconfig.file=/usr/lib/oxalis-release/conf/application_external.conf -Dhttp.port=10637 -Dmongodb.db=oxalis-release
Type=simple
PIDFile=/usr/lib/oxalis-release/RUNNING_PID
Restart=always
User=oxalis-release
WorkingDirectory=/usr/lib/oxalis-release

[Install]
WantedBy=multi-user.target
```