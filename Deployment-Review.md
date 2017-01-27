# DEPRECATED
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
sudo systemctl restart oxalis-review
```

### Installing a specific version
```bash
sudo apt-get update
sudo apt-get install oxalis-review=VERSION_NUMBER
#e.g. sudo apt-get install oxalis-review=1.0.0-1744
sudo systemctl restart oxalis-review
```

## Initial data creation
If the initial data on the review server needs to be generated again, the following steps need to be executed:

1. drop the database e.g. using the mongo shell
```
use oxalis-review
db.dropDatabase()
```
2. Restart the oxalis server
```
sudo systemctl restart oxalis-review
```
3. Make sure all datasets are available for all teams: (wait until initial data creation is finished)
```
db.getCollection('dataSets').update({}, {"$set" : {"allowedTeams" : ['Team 1', 'Team 2', 'Team 3', 'Team 4', 'Team 5']}}, {"multi" : true})
```