FROM node:24-alpine3.21

RUN apk update && \
    apk add --no-cache git bash openssh-client

RUN npm init --yes && \
    npm install -g \
        zenn-cli \
        textlint \
        textlint-filter-rule-allowlist \
        textlint-filter-rule-comments \
        textlint-rule-preset-ja-spacing \
        textlint-rule-preset-ja-technical-writing \
        textlint-rule-prh
