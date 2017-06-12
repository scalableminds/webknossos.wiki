# Docker on Windows / NTFS

As mongo has some problems with NTFS, a minor thing must be changed on windows:

Add the [`docker-compose.override.yml`](https://docs.docker.com/compose/extends/#/multiple-compose-files) file to your local `webknossos` folder, with:

```
version: '2.1'

services:
  mongo-dev:
    image: mongo
    volumes:
      - mongo_data:/data/db
      - mongo_config:/data/configdb

volumes:
  mongo_data:
    driver: local
  mongo_config:
    driver: local
```

Now docker-compose will create the persistent folders, which works with mongo :sparkles: :whale: :sparkles: