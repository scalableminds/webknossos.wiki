## Connect to Garching
```
ssh-add ~/.ssh/brain_id_rsa
ssh data1-brain
```

### SSH config
```
Host garching-gateway
        Hostname con01.rzg.mpg.de
        User <mpg-rzg username>

Host data1-brain
        Hostname data1-brain.esc.rzg.mpg.de
        User root
        ProxyCommand ssh garching-gateway -W %h:%p
        ForwardAgent yes
```

## Update datastore
Paketname: `standalone-datastore-<branch>-10.0.0-<build no>.x86_64.rpm`
```
wget http://yum:KrVoqRsCb12OBWSWsCaS@yum.scm.io/prod/x86_64/standalone-datastore-master-10.0.0-<build no>.x86_64.rpm
rpm -U standalone-datastore-master-10.0.0-<build no>.x86_64.rpm
systemctl restart standalone-datastore.service
```