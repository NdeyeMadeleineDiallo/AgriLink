
# Étape 1 : Node.js pour compiler les ressources Vite
FROM node:22-bookworm-slim AS node

# Étape 2 : PHP et Apache
FROM php:8.3-apache

# Installer Node.js et npm
COPY --from=node /usr/local/ /usr/local/

# Installer les dépendances et extensions PHP
RUN apt-get update && apt-get install -y \
    git \
    unzip \
    libonig-dev \
    libpng-dev \
    libjpeg62-turbo-dev \
    libfreetype6-dev \
    libzip-dev \
    libicu-dev \
    libxml2-dev \
    && docker-php-ext-configure gd --with-freetype --with-jpeg \
    && docker-php-ext-install -j$(nproc) \
        pdo_mysql \
        mbstring \
        exif \
        pcntl \
        bcmath \
        gd \
        zip \
        intl \
    \
    && rm -f /etc/apache2/mods-enabled/mpm_*.load \
              /etc/apache2/mods-enabled/mpm_*.conf \
    && a2enmod mpm_prefork rewrite headers \
    && echo "=== MODULES MPM ACTIFS ===" \
    && apache2ctl -M 2>&1 | grep mpm \
    && test "$(apache2ctl -M 2>&1 | grep -Ec 'mpm_(event|worker|prefork)_module')" -eq 1 \
    && apache2ctl configtest \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

# Installer Composer
COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

# Répertoire Laravel
WORKDIR /var/www/html

# Copier le projet
COPY . .

# Installer les dépendances Laravel
RUN composer install \
    --no-dev \
    --no-interaction \
    --prefer-dist \
    --optimize-autoloader
    
RUN php artisan config:clear

# Compiler les ressources Vite
RUN npm install && npm run build

# Configurer Apache pour Laravel
ENV APACHE_DOCUMENT_ROOT=/var/www/html/public

RUN sed -ri \
    -e 's!/var/www/html!${APACHE_DOCUMENT_ROOT}!g' \
    /etc/apache2/sites-available/000-default.conf \
    && sed -ri \
    -e 's!/var/www/!${APACHE_DOCUMENT_ROOT}/../!g' \
    /etc/apache2/apache2.conf


# Configuration CORS directement dans Apache
RUN printf '%s\n' \
    '<IfModule mod_headers.c>' \
    '    Header always set Access-Control-Allow-Origin "https://agri-link-nu.vercel.app"' \
    '    Header always set Access-Control-Allow-Credentials "true"' \
    '    Header always set Access-Control-Allow-Methods "GET, POST, PUT, PATCH, DELETE, OPTIONS"' \
    '    Header always set Access-Control-Allow-Headers "Content-Type, Authorization, X-Requested-With, X-XSRF-TOKEN, Accept, Origin"' \
    '    Header always set Vary "Origin"' \
    '</IfModule>' \
    > /etc/apache2/conf-available/cors.conf \
    && a2enconf cors \
    && apache2ctl configtest

    
# Autoriser Apache à lire le .htaccess de Laravel
RUN printf '<Directory /var/www/html/public>\n\
    AllowOverride All\n\
    Require all granted\n\
</Directory>\n' > /etc/apache2/conf-available/laravel-public.conf \
    && a2enconf laravel-public \
    && apache2ctl configtest


# Permissions Laravel
RUN chown -R www-data:www-data storage bootstrap/cache \
    && chmod -R 775 storage bootstrap/cache

# Port
EXPOSE 10000

# Démarrage Apache
CMD ["bash", "-c", "set -e; echo '===== CORRECTION MPM AU DEMARRAGE ====='; rm -f /etc/apache2/mods-enabled/mpm_*.load /etc/apache2/mods-enabled/mpm_*.conf; a2enmod mpm_prefork rewrite headers; echo '===== VERIFICATION MPM ====='; apache2ctl -M 2>&1 | grep mpm; apache2ctl configtest; sed -i \"s/Listen 80/Listen ${PORT:-10000}/\" /etc/apache2/ports.conf; sed -i \"s/<VirtualHost \\*:80>/<VirtualHost *:${PORT:-10000}>/\" /etc/apache2/sites-available/000-default.conf; echo '===== DEMARRAGE APACHE ====='; exec apache2-foreground"]
