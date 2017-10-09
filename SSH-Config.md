```
Host scm-garching-gateway
  ForwardAgent yes
  Hostname con01.rzg.mpg.de
  User <username>

Host scm-gaba
  ForwardAgent yes
  Hostname data1-brain
  IdentityFile ~/.ssh/brain_id_rsa
  LocalForward 5005 127.0.0.1:5005
  User root
  ProxyCommand ssh scm-garching-gateway -W %h:%p

Host scm-*
  ForwardAgent yes
  User <username>

Host scm-a scm-asterix asterix.scm.io
  HostName asterix.scm.io

Host scm-b scm-botanix botanix.scm.io
  Hostname botanix.scm.io

Host scm-c scm-cleopatra cleopatra.scm.io
  HostName cleopatra.scm.io
  LocalForward 27020 127.0.0.1:27017
  Port 44144

Host scm-d scm-dogmatix dogmatix.scm.io
  HostName dogmatix.scm.io

Host scm-e scm-euphorix euphorix.scm.io
  Hostname euphorix.scm.io

Host scm-f scm-flavia flavia.scm.io
  Hostname flavia.scm.io

Host scm-wk webknossos.brain.mpg.de
  HostName webknossos.brain.mpg.de
  LocalForward 5005 127.0.0.1:5005
  LocalForward 27018 127.0.0.1:37017

Host scm-wk-dev scm-dev webknossos.xyz
  HostName webknossos.xyz
  LocalForward 5005 127.0.0.1:5005
  LocalForward 27019 127.0.0.1:27017

Host scm-kube kube.scm.io
  HostName kube.scm.io
```