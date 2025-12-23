ARG BUILD_FROM=ghcr.io/home-assistant/amd64-base:latest
FROM $BUILD_FROM

RUN apk add --no-cache python3 py3-pip

COPY run.sh /run.sh
COPY wlsscript.py /wlsscript.py

RUN chmod a+x /run.sh

CMD [ "/run.sh" ]
