# syntax=docker/dockerfile:1
# prm/cli: PHP tools that prm runs in a container (ADR 0001), so the host needs only Docker.
# Today that's updatealldrupals, run by `prm update-drupals`. Built on first use;
# `prm update` rebuilds it, which also picks up a new updatealldrupals. Both build with
# --no-cache, so `docker rmi prm/cli` is enough to get the newest tool.
#
# The tools drive the sites through bin/prm, so the image carries the docker CLI and
# compose plugin, and prm mounts the docker socket. That is root-equivalent: this image
# is for the operator's CLI only. Never mount the socket into a site's containers.
FROM php:8.4-cli-trixie

RUN apt-get update \
 && DEBIAN_FRONTEND=noninteractive apt-get upgrade -y \
 && apt-get install -y --no-install-recommends git unzip \
 && apt-get clean && rm -rf /var/lib/apt/lists/*

COPY --from=docker:cli /usr/local/bin/docker /usr/local/bin/docker
COPY --from=docker:cli /usr/local/libexec/docker/cli-plugins/docker-compose /usr/local/libexec/docker/cli-plugins/docker-compose
# compose builds a site's missing image (e.g. prm/php-tools on first use) through buildx; without
# it the classic builder runs and fails on BuildKit-only syntax (images/php: ADD --chmod)
COPY --from=docker:cli /usr/local/libexec/docker/cli-plugins/docker-buildx /usr/local/libexec/docker/cli-plugins/docker-buildx
COPY --from=composer:2 /usr/bin/composer /usr/local/bin/composer

WORKDIR /opt/prm-cli
COPY composer.json ./
# composer.lock, when there is one, pins the tools' versions; without it, the newest of each
RUN --mount=type=bind,source=.,target=/tmp/ctx \
    if [ -f /tmp/ctx/composer.lock ]; then cp /tmp/ctx/composer.lock .; fi \
 && composer install --no-dev --no-interaction --no-progress --prefer-dist --optimize-autoloader \
 && rm -rf /root/.composer /root/.cache

# prm runs the container as the calling user, with HOME=/tmp
ENV PATH=/opt/prm-cli/vendor/bin:$PATH
ENTRYPOINT ["robo", "--load-from", "/opt/prm-cli/vendor/koppie/updateallthedrupals"]
CMD ["list"]
