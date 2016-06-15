# Continous Integration (CI)

The goal is to automate testing and deployment via Continous Integration :rocket:. This page is supposed to document the current state.

## Overview

git commit :arrow_right: CircleCI (Testing, via Docker [and preliminary docker builds])

:arrow_down:

Jenkins (Builds)

:arrow_down:

[TODO: make this nice]

Slack (`hubot salt ...`) :arrow_right: Saltstack (Deployment)

## Jenkins

The builds of many components are currently handled via the [Jenkins Server](https://jenkins.scm.io). The configuration of it is handled manually via the web-based UI of Jenkins. It is backed up automatically with a script that pushes the configuration on [github](https://github.com/scalableminds/jenkins).

## CircleCI

[CircleCI](https://circleci.com/gh/scalableminds) currently runs the automated tests and is supposed to take over the builds as well.

Current notes:
- secrets are kept via env variables
- docker & docker-compose must be installed manually to have recent versions
- common parts of circle.yml-scripts should be extracted, eventually together with a default circle.yml-script
  [there's an issue for it]()

For further details, see [the builds of the projects](https://circleci.com/gh/scalableminds) and the circle.yml files of the respective repositories.

## Docker :whale:

TODO! (have a [link](https://hub.docker.com/r/scalableminds) meanwhile)

## Slack

The current deployment for production is triggered via Slack, by calling `hubot salt ...`.
This triggers [Saltstack](../Saltstack) to deploy things. For more details, see [the hubot script](https://github.com/scalableminds/hubot/blob/slack/scripts/salt.coffee).
