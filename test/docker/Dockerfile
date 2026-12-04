FROM ubuntu:24.04

ARG ARCH

RUN apt-get update \
    && apt-get -y install vim iptables build-essential wget git iputils-ping net-tools curl jq unzip kafkacat apt-transport-https socat software-properties-common lsb-release gettext-base

ARG DOCKER_VER=29.7.1
ARG GO_VER=1.26.10
ARG VAULT_VER=1.20.4

# install docker cli
RUN curl -4fsSLO https://download.docker.com/linux/static/stable/x86_64/docker-${DOCKER_VER}.tgz \
    && tar xzvf docker-${DOCKER_VER}.tgz --strip 1 -C /usr/bin docker/docker \
    && rm docker-${DOCKER_VER}.tgz

RUN curl https://dl.google.com/go/go${GO_VER}.linux-amd64.tar.gz | tar -xzf- -C /usr/local/

RUN curl -L -o vault_${VAULT_VER}_linux_amd64.zip https://releases.hashicorp.com/vault/${VAULT_VER}/vault_${VAULT_VER}_linux_amd64.zip && \
    unzip vault_${VAULT_VER}_linux_amd64.zip && \
    mv vault /usr/local/bin/

ENV GOROOT=/usr/local/go
ENV PATH="${PATH}:${GOROOT}/bin"

RUN adduser agbotuser --disabled-password --gecos "agbot user,1,2,3"

ENV HZN_ORG_ID="e2edev@somecomp.com"
ENV HZN_EXCHANGE_USER_AUTH="e2edev@somecomp.com/e2edevadmin:e2edevadminpw"

RUN mkdir -p /tmp/service_storage
WORKDIR /tmp

RUN alias dir='ls -la'
