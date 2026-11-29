[![CD](https://github.com/derBobby/p2signal-notification/actions/workflows/test-and-deploy.yml/badge.svg)](https://github.com/derBobby/p2signal-notification/actions/workflows/test-and-deploy.yml) [![Merge Dependabot PR](https://github.com/derBobby/p2signal-notification/actions/workflows/dependabot-automerge.yml/badge.svg)](https://github.com/derBobby/p2signal-notification/actions/workflows/dependabot-automerge.yml)

# p2signal-notification
This Spring Boot application sends Signal messages for incoming Pretix Webhooks.
It uses the [java-signal-connector](https://github.com/derBobby/java-signal-connector) which in turn needs a running docker container of [signal-cli-rest-api](https://github.com/bbernhard/signal-cli-rest-api)

## Features
* Listen for Webhooks and send notification to given recipients list

## Deployment

On a push to `main`, GitHub Actions publishes `registry.planlos.eu/p2signal-notification:sha-<full-commit>` using the JAR from the Maven job. The workflow summary contains the immutable image digest.

On the host, run `/opt/docker/scripts/deploy.sh p2signal-notification staging sha-<full-commit>` to deploy that build. Then run `/opt/docker/scripts/deploy.sh p2signal-notification production staging` to promote the healthy staging image.
