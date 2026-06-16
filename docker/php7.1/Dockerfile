FROM php:7.1.3-fpm

# === Debian Jessie archive fixes (EOL) ===
RUN sed -i -e 's|deb.debian.org|archive.debian.org|g' \
           -e 's|security.debian.org|archive.debian.org|g' /etc/apt/sources.list

RUN sed -i '/jessie-updates/d' /etc/apt/sources.list \
    && sed -i '/jessie\/updates/d' /etc/apt/sources.list

# GPG check kapatma (zorunlu)
RUN echo 'Acquire::Check-Valid-Until "false";' > /etc/apt/apt.conf.d/99no-check-valid-until \
    && echo 'Acquire::AllowInsecureRepositories "true";' >> /etc/apt/apt.conf.d/99no-check-valid-until \
    && echo 'Acquire::AllowDowngradeToInsecureRepositories "true";' >> /etc/apt/apt.conf.d/99no-check-valid-until

# Paket imza doğrulamasını kapat (Jessie için zorunlu)
RUN echo 'APT::Get::AllowUnauthenticated "true";' > /etc/apt/apt.conf.d/allow-unauth \
    && echo 'Acquire::AllowInsecureRepositories "true";' >> /etc/apt/apt.conf.d/allow-unauth \
    && echo 'Acquire::AllowDowngradeToInsecureRepositories "true";' >> /etc/apt/apt.conf.d/allow-unauth

# Paket listelerini güncelle
RUN apt-get update

# === İmzalanmamış paket yüklemeleri (Jessie gereği) ===
RUN apt-get install -y --allow-unauthenticated libzip-dev zlib1g-dev
RUN apt-get install -y --allow-unauthenticated zip unzip curl git

# === PHP Extensions ===
RUN docker-php-ext-install zip
RUN docker-php-ext-install mysqli
RUN docker-php-ext-install bcmath
RUN docker-php-ext-install ctype
RUN docker-php-ext-install fileinfo
RUN docker-php-ext-install pdo
RUN docker-php-ext-install pdo_mysql
RUN docker-php-ext-install tokenizer

# === Composer ===
RUN curl -sS https://getcomposer.org/installer | php -- --install-dir=/usr/local/bin --filename=composer
