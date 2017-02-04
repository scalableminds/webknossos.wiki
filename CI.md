# Continuous Integration (CI)

The goal is to automate testing and deployment via Continuous Integration :rocket:. This page is supposed to document the current state.

## Overview

### Building & Testing
* git commit
* [jenkins](https://jenkins.scm.io) builds docker-images and deb-packages. It tests the images and pushes to [docker-hub](https://hub.docker.com/u/scalableminds) :whale:

### Deployment Old
* [Slack (`hubot salt ...`)](https://github.com/scalableminds/hubot/blob/slack/scripts/salt.coffee)
* Saltstack deploys

### Deployment New :whale:
* TODO: Slack
* upgrade version in [kube-repo](https://github.com/scalableminds/kube)
* TODO: automagically apply everything (via helm) to kubernetes :sparkles:
