## High-level guide
* Buy a server (and wait for it to be delivered)
* Setup RAI, partitions and hostname (in rescue system)
* Bootstrap Salt (`debian-jessie-bootstrap.sh`), accept key on master (`salt-key -a <hostname>`)
* Add organization `salt "<hostname>" grains.setval organization scm`
* Add users and groups
* Add roles `salt "<hostname>" grains.append role binaryDataHost`
* Add addons `salt "<hostname>" grains.append addon nginx` (nginx, mongodb, jdk)
* Install webKnossos
* Setup DNS and domains
* Setup webKnossos teams
* Send out credentials
* Setup server maintenance
  * Logrotation
  * iptables
  * automatic updates of important packages
  * swap
  * etc.