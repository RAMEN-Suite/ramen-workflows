# Fixture for _test-container-check.yml and _test-config-lint.yml: small, hadolint-clean, non-root, with a healthcheck.
FROM alpine:3.25.0@sha256:69447917796609cfd4bc55d0e4989e311549510ca3c5ee4eb768e25dce5f78bc

RUN addgroup -S -g 10001 app \
  && adduser -S -u 10001 -G app app

COPY --chown=10001:10001 index.html /srv/index.html

USER 10001:10001

HEALTHCHECK --interval=30s --timeout=5s CMD ["test", "-f", "/srv/index.html"]

CMD ["cat", "/srv/index.html"]
