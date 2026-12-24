ARG ROOTVER=6.40.04
ARG UPROOTVER=5.7.6
ARG PLATFORM=9-base
FROM almalinux/$PLATFORM

RUN dnf install -y epel-release && \
    dnf config-manager --set-enabled crb && \
    rpm --import http://linuxsoft.cern.ch/wlcg/RPM-GPG-KEY-wlcg && \
    dnf config-manager --add-repo https://linuxsoft.cern.ch/wlcg/wlcg-el9.repo && \
    dnf config-manager --enable wlcg && \
    dnf install -y https://repo.opensciencegrid.org/osg/25-main/osg-25-main-el9-release-latest.rpm && \
    dnf upgrade -y
RUN dnf install -y nc osg-ca-certs sudo jq HEP_OSlibs

RUN useradd -ms /bin/bash output -G wheel && passwd -d output
RUN mkdir -p /etc/grid-security/certificates /etc/grid-security/vomsdir

RUN curl -fsSL https://pixi.sh/install.sh | sh
COPY pixi.lock pixi.toml ./
ARG ROOTVER UPROOTVER
RUN . ~/.bashrc && pixi install
RUN echo 'eval "$(pixi shell-hook)"' >> ~/.bashrc
RUN . ~/.bashrc && pixi add root_base==${ROOTVER} && \
    pixi add --pypi uproot[xrootd,http,s3]==${UPROOTVER} && \
    rm -rf ~/.cache/rattler
RUN . ~/.bashrc && pixi run python -m pip_audit --ignore-vuln CVE-2026-137940

WORKDIR /servicex
COPY proxy-exporter.sh .
RUN chmod +x proxy-exporter.sh

ENV PYTHONUNBUFFERED=1

ENV X509_CERT_DIR=/etc/grid-security/certificates/
ENV X509_USER_PROXY=/tmp/grid-security/x509up

RUN chgrp -R 0 /home/output && chmod -R g+rwX /home/output
