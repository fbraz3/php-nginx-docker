ARG PHP_VERSION=8.2
ARG BUILD_ARCH="amd64"
ARG BUILD_FLAVOR=""
FROM fbraz3/php-fpm:$PHP_VERSION$BUILD_FLAVOR
USER root

ARG PHP_VERSION
ARG BUILD_ARCH
ENV DEBIAN_FRONTEND=noninteractive
ENV ENTRYPOINT_COMMAND="/usr/bin/tail -f /var/log/nginx/*.log"

COPY ../../assets/scripts/docker-entrypoint.sh /entrypoints/2-nginx-entrypoint.sh
RUN chmod +x /entrypoints/2-nginx-entrypoint.sh

# Ensure php repo is up-to-date, apply security updates, and install nginx and curl
RUN set -e; \
    i=1; \
    while [ "$i" -le 10 ]; do \
      if add-apt-repository -y -n ppa:ondrej/php; then \
        break; \
      fi; \
      if [ "$i" -eq 10 ]; then \
        exit 1; \
      fi; \
      i=$((i + 1)); \
      sleep 10; \
    done; \
    i=1; \
    while [ "$i" -le 10 ]; do \
      rm -rf /var/lib/apt/lists/*; \
      if apt-get update --allow-releaseinfo-change \
           -o Acquire::Retries=5 \
           -o Acquire::http::No-Cache=true && \
         apt-get -yq dist-upgrade && \
         apt-get install -fy --no-install-recommends nginx curl; then \
        break; \
      fi; \
      if [ "$i" -eq 10 ]; then \
        exit 1; \
      fi; \
      i=$((i + 1)); \
      sleep 10; \
    done; \
    rm -rf /var/lib/apt/lists/*

COPY ../../assets/monit/nginx /etc/monit/conf-enabled/
COPY ../../assets/nginx/default /etc/nginx/sites-enabled/default

RUN mkdir /etc/nginx/custom-conf/; \
    touch /etc/nginx/custom-conf/dummy.conf;

# Disable OPcache JIT buffer allocation when JIT is off (avoids PHP 8.4 arm64 PIE/mmap collisions)
RUN set -e; \
    if [ -f "/etc/php/$PHP_VERSION/mods-available/opcache.ini" ] && \
       grep -q '^opcache\.jit=off' "/etc/php/$PHP_VERSION/mods-available/opcache.ini" && \
       ! grep -q '^opcache\.jit_buffer_size=' "/etc/php/$PHP_VERSION/mods-available/opcache.ini"; then \
        echo "opcache.jit_buffer_size=0" >> "/etc/php/$PHP_VERSION/mods-available/opcache.ini"; \
    fi

# Fix Permissions
RUN chown -R www-data. /var/log/nginx; \
    chown -R www-data. /var/lib/nginx; \
    chown -R www-data. /etc/nginx/custom-conf/; \
    chown -R www-data. /etc/nginx/sites-enabled/; \
    chown -R www-data. /etc/nginx/sites-available/; \
    touch /run/nginx.pid; \
    chown www-data. /run/nginx.pid; \
    chown -R www-data. /var/run/php/ /run/php/ /var/log/php* /etc/php/$PHP_VERSION/fpm/ 2>/dev/null || true;

WORKDIR /app

COPY ../../assets/scripts/healthcheck.sh /healthcheck.sh
RUN chmod +x /healthcheck.sh

HEALTHCHECK --interval=30s --timeout=10s --start-period=40s --retries=3 CMD /healthcheck.sh

USER www-data
ENTRYPOINT ["/docker-entrypoint.sh"]
