FROM nginx:1.30.8-alpine
# Alpine security fixes land between base image releases; CI's Trivy gate
# fails on fixable HIGH and CRITICAL findings.
# Run nginx unprivileged so the container starts with --cap-drop ALL.
RUN apk upgrade --no-cache \
 && sed -i '/^user /d; s|pid .*;|pid /tmp/nginx.pid;|' /etc/nginx/nginx.conf \
 && chown -R nginx:nginx /var/cache/nginx /var/log/nginx
COPY nginx.conf /etc/nginx/conf.d/default.conf
ARG COMMIT=unknown
ENV COMMIT=$COMMIT
USER nginx
HEALTHCHECK --interval=30s --timeout=5s --start-period=5s --retries=3 \
  CMD wget -qO- http://127.0.0.1/healthz >/dev/null || exit 1
