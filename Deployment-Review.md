#Review Deployment Manual for Production

## server
### address & auth
* hostname: review.webknossos.brain.mpg.de
* usernames&passwords: same as on the other servers

### database
* port: 27017
* authentication: None
* db: oxalis-review

## Installing
### seeing all available versions
```bash
sudo apt-get update
apt-cache madison oxalis-review
```

### Installing the latest version
```bash
sudo apt-get update
sudo apt-get install oxalis-review
sudo service oxalis-review restart
```

### Installing a specific version
```bash
sudo apt-get update
sudo apt-get install oxalis-review=VERSION_NUMBER
#e.g. sudo apt-get install oxalis-review=1.0.0-1744
sudo service oxalis-review restart
```
