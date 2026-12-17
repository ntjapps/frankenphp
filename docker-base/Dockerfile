# syntax=docker/dockerfile:1

# =============================================================================
# Stage 1: Recompile PHP from source with FD_SETSIZE=8192 and rebuild FrankenPHP
#
# Background: FrankenPHP embeds PHP in a single Go/Caddy process that shares one
# file-descriptor table with all HTTP connections. Under load, socket fd numbers
# exceed 1024, causing PHP's stream_select() to fail with:
#   "You MUST recompile PHP with a larger value of FD_SETSIZE."
# FD_SETSIZE is a compile-time constant baked into PHP's C source. The prebuilt
# dunglas/frankenphp image inherits FD_SETSIZE=1024 from the system headers of
# the official php:8.6-zts-trixie base image. This stage recompiles PHP from
# source with -DFD_SETSIZE=8192 and rebuilds the frankenphp binary against it.
# =============================================================================
# Base images are pinned by digest (multi-arch index digests; `docker buildx imagetools inspect <image>`, copy the top-level
# "Digest:"). Dependabot (docker, target dev) opens PRs when they move. Keep builder, runtime and PHP_VERSION in step.
FROM dunglas/frankenphp:1-builder-php8.6@sha256:ecdb3caec3e16b1c37b1ee15876607993d63b7b33ca6f9f970d1055ad4a32f5e AS php-recompile

# PHP version must match the prebuilt binary in the base image exactly.
# Update this ARG when bumping the base image tag.
ARG PHP_VERSION=8.6.1
ARG PHP_SHA256="0f10e14e6ba8727db99623ec63f71db63f7057bb64553b6da5b6332673cb95dd"

# FD_SETSIZE value. 8192 is large enough for high-concurrency FrankenPHP worker
# deployments while staying well within kernel ulimit defaults.
ARG FD_SETSIZE=8192

# Override the PHP_CFLAGS/PHP_CPPFLAGS set by the php:8.6-zts-trixie base.
# -DFD_SETSIZE must appear before sys/select.h is transitively included, which
# CFLAGS guarantees (the preprocessor sees it on the command line first).
ENV PHP_CFLAGS="-DFD_SETSIZE=${FD_SETSIZE} -fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64"
ENV PHP_CPPFLAGS="${PHP_CFLAGS}"

# Install build dependencies. The builder image already has most of these;
# the install is a no-op for already-present packages.
RUN set -eux; \
    apt-get update; \
    apt-get install -y --no-install-recommends \
        libargon2-dev \
        libcurl4-openssl-dev \
        libonig-dev \
        libreadline-dev \
        libsodium-dev \
        libsqlite3-dev \
        libssl-dev \
        libxml2-dev \
        zlib1g-dev \
        xz-utils \
        wget \
    ; \
    rm -rf /var/lib/apt/lists/*

# Download and verify PHP source tarball.
RUN set -eux; \
    mkdir -p /usr/src; \
    wget -q -O /usr/src/php.tar.xz \
        "https://www.php.net/distributions/php-${PHP_VERSION}.tar.xz"; \
    echo "${PHP_SHA256}  /usr/src/php.tar.xz" | sha256sum -c -; \
    mkdir -p /usr/src/php; \
    tar -xJf /usr/src/php.tar.xz -C /usr/src/php --strip-components=1; \
    rm /usr/src/php.tar.xz

# Compile PHP with FD_SETSIZE override.
# configure flags mirror docker-library php 8.6/trixie/cli exactly (8.6 dropped --with-pic, --enable-mbstring and
# --with-pear upstream; mbstring is installed as a shared extension below) so the resulting
# libphp.so is ABI-compatible with the extension ecosystem.
RUN set -eux; \
    cd /usr/src/php; \
    gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; \
    debMultiarch="$(dpkg-architecture --query DEB_BUILD_MULTIARCH)"; \
    if [ ! -d /usr/include/curl ] && [ ! -e /usr/local/include/curl ]; then \
        ln -sT "/usr/include/$debMultiarch/curl" /usr/local/include/curl; \
    fi; \
    export \
        CFLAGS="${PHP_CFLAGS}" \
        CPPFLAGS="${PHP_CPPFLAGS}" \
    ; \
    ./configure \
        --build="${gnuArch}" \
        --sysconfdir="/usr/local/etc" \
        --with-config-file-path="/usr/local/etc/php" \
        --with-config-file-scan-dir="/usr/local/etc/php/conf.d" \
        --enable-option-checking=fatal \
        --with-mhash \
        --enable-mysqlnd \
        --with-password-argon2 \
        --with-sodium=shared \
        --with-pdo-sqlite=/usr \
        --with-sqlite3=/usr \
        --with-curl \
        --with-iconv \
        --with-openssl \
        --with-readline \
        --with-zlib \
        --enable-phpdbg \
        --enable-phpdbg-readline \
        --with-libdir="lib/$debMultiarch" \
        --enable-embed \
        --enable-zts \
        --disable-zend-signals \
    ; \
    make -j "$(nproc)"; \
    make install; \
    make clean

# =============================================================================
# Stage 2: Rebuild the FrankenPHP binary against the freshly compiled PHP.
#
# The dunglas/frankenphp:builder image ships Go source at /go/src/app.
# xcaddy is copied from the official caddy builder image.
# We link against the new libphp installed in stage 1 (/usr/local/lib/libphp.so).
#
# IMPORTANT: rebuilding the binary with xcaddy only bakes in the modules listed
# below — it does NOT inherit the modules compiled into the stock
# dunglas/frankenphp binary. The stock binary ships the Brotli encoder
# (caddy-cbrotli), which Laravel Octane's Caddyfile requires via
# `encode zstd br gzip`. Omitting it makes Caddy fail config adaptation with
# "module not registered: http.encoders.br" and the server crash-loops on boot.
# Keep --with github.com/dunglas/caddy-cbrotli in sync with upstream frankenphp.
# =============================================================================
FROM php-recompile AS frankenphp-build

# Re-declare ARG so it is visible inside this stage's RUN commands.
ARG FD_SETSIZE=8192

COPY --from=caddy:builder@sha256:409a9e515de42fb07fda78ac23b0c37f75d6a039858c399cad3de5c1c97eeeeb /usr/bin/xcaddy /usr/bin/xcaddy

# GOTOOLCHAIN=auto: the builder image's Go can lag behind what the (version-pinned, bump deliberately)
# modules require (mercure/caddy needs go >= 1.27 since v1.0.2), so let Go fetch it.
RUN set -eux; \
    GOTOOLCHAIN=auto \
    CGO_ENABLED=1 \
    XCADDY_SETCAP=1 \
    CGO_CFLAGS="-DFD_SETSIZE=${FD_SETSIZE} $(php-config --includes)" \
    CGO_LDFLAGS="$(php-config --ldflags) $(php-config --libs)" \
    xcaddy build \
        --output /usr/local/bin/frankenphp \
        --with github.com/dunglas/frankenphp=/go/src/app/ \
        --with github.com/dunglas/frankenphp/caddy=/go/src/app/caddy/ \
        --with github.com/dunglas/mercure/caddy@v1.1.9 \
        --with github.com/dunglas/vulcain/caddy@v1.4.6 \
        --with github.com/dunglas/caddy-cbrotli@v1.0.1; \
    setcap cap_net_bind_service=+ep /usr/local/bin/frankenphp; \
    frankenphp version

# =============================================================================
# Stage 3: Runtime image — standard dunglas/frankenphp with the patched binary
#           and libphp.so replaced. PHP extensions are installed as before.
# =============================================================================
FROM dunglas/frankenphp:1-php8.6@sha256:5fd550203a558a149774bc2c7e11cb5335b8f0f0942d331d13cddcadb1c978ad

# Replace the prebuilt frankenphp binary and libphp.so with the
# FD_SETSIZE=8192 variants built in the stages above.
# libphp.so may be versioned (e.g. libphp8.6.so) or unversioned; copy both
# the shared object and any symlinks so ldconfig can resolve them.
COPY --from=frankenphp-build /usr/local/bin/frankenphp /usr/local/bin/frankenphp
COPY --from=frankenphp-build /usr/local/lib/libphp.so /usr/local/lib/libphp.so
RUN setcap cap_net_bind_service=+ep /usr/local/bin/frankenphp && \
    ldconfig && \
    frankenphp version

# Make install-php-extensions retry: pecl.php.net returns intermittent 504s
# (e.g. 2026-10-21), which used to fail the whole build on one download.
# The wrapper is kept in the image, so docker-extra (pcov/xdebug/oci8) and any
# image built FROM this one retry too. 4 attempts, 20/40/60 s apart.
RUN set -eux; \
    mv /usr/local/bin/install-php-extensions /usr/local/bin/install-php-extensions.real; \
    printf '%s\n' \
      '#!/bin/sh' \
      'n=1' \
      'while :; do' \
      '  /usr/local/bin/install-php-extensions.real "$@" && exit 0' \
      '  [ "$n" -ge 4 ] && exit 1' \
      '  echo "install-php-extensions failed (attempt $n), retrying in $((n * 20))s" >&2' \
      '  sleep $((n * 20)); n=$((n + 1))' \
      'done' > /usr/local/bin/install-php-extensions; \
    chmod 755 /usr/local/bin/install-php-extensions

# Install PEAR (pear + pecl) ourselves instead of letting install-php-extensions fetch it.
# The PHP 8.6 image ships without PEAR, so install-php-extensions downloads
# https://pear.php.net/install-pear-nozlib.phar on every build; on 2026-12-17 that URL answered 200 with an
# empty body and the build died with "pecl: not found". The same installer (PEAR 1.10.26) is taken from the
# official pear/pearweb_phars repository at a fixed commit and verified by checksum (ADD --checksum), so the
# build neither depends on pear.php.net nor runs an unverified download. The php flags are the ones
# install-php-extensions uses. Bump commit + checksum together when PEAR releases.
ADD --checksum=sha256:a71349da29f1a6e3f0792695b167e582375a93c70c0e9d35e7c4675697c5f039 \
    https://raw.githubusercontent.com/pear/pearweb_phars/72aa5f771f56aaf826641b21159453f993e44450/install-pear-nozlib.phar \
    /tmp/install-pear-nozlib.phar
RUN set -eux; \
    prefix="$(php-config --prefix)"; \
    php -n -dshort_open_tag=0 -dopen_basedir= -derror_reporting=1803 -dmemory_limit=-1 \
        /tmp/install-pear-nozlib.phar -d "$prefix/lib/php" -b "$prefix/bin"; \
    rm -f /tmp/install-pear-nozlib.phar; \
    pecl version

# Install PHP Extensions
# redis is pinned to 6.4.0RC2: phpredis 6.3.0 (latest stable as of 2026-12-02) does not compile on PHP 8.6.
# Switch back to plain `redis` once a stable 6.4.0 is on PECL.
RUN install-php-extensions \
    bcmath \
    core \
    ctype \
    curl \
    date \
    dom \
    exif \
    fileinfo \
    filter \
    gd \
    gmp \
    hash \
    iconv \
    intl \
    json \
    libxml \
    mbstring \
    mongodb \
    mysqli \
    mysqlnd \
    openssl \
    pcntl \
    pcre \
    pdo \
    pdo_mysql \
    pdo_pgsql \
    pdo_sqlite \
    pgsql \
    phar \
    posix \
    random \
    redis-6.4.0RC2 \
    reflection \
    session \
    simplexml \
    sockets \
    sodium \
    sqlite3 \
    standard \
    tokenizer \
    xml \
    xmlreader \
    xmlwriter \
    opcache \
    zip \
    zlib \
    && \
# Test if PHP is working
    php -v && \
    php -m

# Site-wide security headers and path filtering for Octane apps (see security-headers.caddy,
# which imports path-filter.caddy).
COPY ./security-headers.caddy /etc/frankenphp/security-headers.caddy
COPY ./path-filter.caddy /etc/frankenphp/path-filter.caddy
ENV CADDY_SERVER_EXTRA_DIRECTIVES="import /etc/frankenphp/security-headers.caddy"
