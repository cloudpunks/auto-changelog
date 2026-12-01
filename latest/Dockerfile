FROM ghcr.io/cloudpunks/alpine:3.24@sha256:87f765f830a35d0161b89035eb6254e20bb2da74cec97c2db31b10aea56b10b6
ENTRYPOINT [""]

# renovate: datasource=npm depName=auto-changelog
ENV AUTO_CHANGELOG_VERSION=2.7.0

RUN apk update && \
  apk upgrade && \
  apk add nodejs npm git && \
  npm install --global \
    auto-changelog@${AUTO_CHANGELOG_VERSION} && \
  rm -rf /var/cache/apk/*
