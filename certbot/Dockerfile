FROM certbot/certbot:v5.12.0@sha256:dcbbd3a80e18b7f36b2c901ccacf48902a6403feab191f8cc9807a106bd0b52c

RUN apk add --no-cache curl 'ca-certificates>=20261020-r0' \
    && PIP_CERT=/etc/ssl/certs/ca-certificates.crt python -m pip install --no-cache-dir --upgrade 'certifi>=2026.10.19' 'pip>=26.2.2' \
    && python -m pip uninstall -y uv
