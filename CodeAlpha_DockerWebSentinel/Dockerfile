FROM alpine:3.23 AS assets
WORKDIR /assets
COPY site/ .
FROM nginxinc/nginx-unprivileged:1.31-alpine
USER root
RUN apk update && apk upgrade --no-cache && rm -rf /var/cache/apk/*
COPY --from=assets /assets/ /usr/share/nginx/html/
COPY nginx.conf /etc/nginx/nginx.conf
USER nginx
EXPOSE 8080
HEALTHCHECK --interval=15s --timeout=3s --start-period=5s --retries=3 CMD wget -qO- http://127.0.0.1:8080/healthz || exit 1
