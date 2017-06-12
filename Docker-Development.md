## Installation
See requirements in [README](https://github.com/scalableminds/webknossos#docker).

## Development Setup
:rocket: `docker-compose up dev` :whale:

This exposes:

| port  | application   |
| ----- | ------------- |
| 9000  | webknossos    |
| 27017 | mongo         |
| 5005  | sbt debugging |

If mongo does not start correctly, this might be due to NTFS and can be [fixed](Docker on Windows).

## [Tests](Testing)

```
docker-compose run frontend-linting
docker-compose run frontend-flow
docker-compose run frontend-tests
docker-compose run e2e-tests
```