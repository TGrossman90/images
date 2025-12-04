FROM registry.access.redhat.com/ubi9-minimal:9.6-1747218906

USER root
WORKDIR /home/root

RUN microdnf install -y --nodocs python3.12 python3.12-pip git vim ncurses tar \
 && microdnf clean all \
 && pip3.12 install --upgrade pip \
 && pip3.12 install openpyxl 
