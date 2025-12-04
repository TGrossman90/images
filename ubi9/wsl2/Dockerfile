FROM registry.access.redhat.com/ubi9-minimal:9.6-1747218906

COPY ol9.repo /etc/yum.repos.d/

RUN microdnf install -y --nodocs python3.12 python3.12-pip git vim ncurses podman podman-compose \
 && microdnf clean all \
 && pip3.12 install --upgrade pip
