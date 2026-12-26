FROM jenkins/jenkins:lts

USER root

COPY --from=docker:cli /usr/local/bin/docker /usr/local/bin/docker
COPY --from=docker:cli /usr/local/libexec/docker/cli-plugins /usr/local/libexec/docker/cli-plugins

RUN jenkins-plugin-cli --plugins workflow-aggregator git github junit credentials-binding pipeline-stage-view