# Fixture for _test-container-check.yml and _test-config-lint.yml: small, hadolint-clean, non-root, with a healthcheck.
FROM alpine:3.25.1@sha256:deacde40308b959536d03736c06b3d40e090189155a25fe244ec5c606cf9dc2e

RUN addgroup -S -g 10001 app \
  && adduser -S -u 10001 -G app app

COPY --chown=10001:10001 index.html /srv/index.html

USER 10001:10001

HEALTHCHECK --interval=30s --timeout=5s CMD ["test", "-f", "/srv/index.html"]

CMD ["cat", "/srv/index.html"]
