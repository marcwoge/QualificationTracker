# MantisBT test image for trying out the QualificationTracker plugin.
# PHP 8.4 (security support until 2028-12-31); 8.2 reaches EOL on 2026-12-31.
FROM php:8.4.29-apache

# Keep at 2.29.0 or newer: 2.29.0 fixes CVE-2026-47156 (CVSS 9.3), a SOAP API
# authentication bypass allowing privilege escalation to administrator, present
# in 2.28.4 and earlier (the first fix in 2.28.3 was incomplete). Only the SOAP
# API is affected (REST API and web UI are not), so the plugin's own REST
# endpoints are unaffected either way.
ENV MANTIS_VERSION=2.29.0
# SHA-256 of mantisbt-${MANTIS_VERSION}.tar.gz, taken from the official
# mantisbt-2.29.0.tar.gz.digests file on SourceForge. Update together with MANTIS_VERSION.
ENV MANTIS_SHA256=bf878d36e241e46084e524a3364647471a8446780aff6d77447e4c5475ed2c9d

# PHP extensions required by MantisBT (mysqli, gd, mbstring, zip).
RUN apt-get update \
	&& apt-get install -y --no-install-recommends \
		curl ca-certificates \
		libpng-dev libjpeg-dev libfreetype6-dev libonig-dev libzip-dev \
	&& docker-php-ext-configure gd --with-freetype --with-jpeg \
	&& docker-php-ext-install -j"$(nproc)" mysqli gd mbstring zip \
	&& rm -rf /var/lib/apt/lists/*

# Download and unpack the official MantisBT release (bundles PHPMailer/ADOdb).
RUN set -eux; \
	curl -fSL "https://downloads.sourceforge.net/project/mantisbt/mantis-stable/${MANTIS_VERSION}/mantisbt-${MANTIS_VERSION}.tar.gz" -o /tmp/mantis.tar.gz; \
	echo "${MANTIS_SHA256}  /tmp/mantis.tar.gz" | sha256sum -c -; \
	tar -xzf /tmp/mantis.tar.gz -C /tmp; \
	rm -rf /var/www/html; \
	mv "/tmp/mantisbt-${MANTIS_VERSION}" /var/www/html; \
	chown -R www-data:www-data /var/www/html; \
	rm /tmp/mantis.tar.gz

RUN printf 'date.timezone=Europe/Berlin\nmemory_limit=256M\n' \
	> /usr/local/etc/php/conf.d/mantis.ini

# The repository root (incl. a local .env with sandbox secrets) is mounted as the
# plugin directory - never serve dotfiles such as .env over HTTP.
RUN printf '<FilesMatch "^\\.">\n\tRequire all denied\n</FilesMatch>\n' \
	> /etc/apache2/conf-enabled/deny-dotfiles.conf

EXPOSE 80
