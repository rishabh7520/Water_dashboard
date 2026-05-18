FROM php:8.2-apache

# Comment out compiled-in MPM LoadModule directives so a2dismod can fully disable them
RUN sed -i 's/^LoadModule mpm_prefork_module/# LoadModule mpm_prefork_module/' /etc/apache2/mods-available/mpm_prefork.load && \
    sed -i 's/^LoadModule mpm_worker_module/# LoadModule mpm_worker_module/' /etc/apache2/mods-available/mpm_worker.load

# Disable conflicting MPMs, keep only mpm_event
RUN a2dismod mpm_prefork mpm_worker 2>/dev/null || true \
    && a2enmod mpm_event 2>/dev/null || true

# Enable Apache mod_rewrite
RUN a2enmod rewrite

# Install PHP extensions
RUN docker-php-ext-install pdo pdo_mysql

# Set working directory
WORKDIR /var/www/html

# Copy all project files
COPY . /var/www/html/

# Set Apache DocumentRoot to /public
RUN sed -i 's|DocumentRoot /var/www/html|DocumentRoot /var/www/html/public|g' /etc/apache2/sites-available/000-default.conf

# Allow .htaccess overrides
RUN echo '<Directory /var/www/html/public>\n    AllowOverride All\n    Require all granted\n</Directory>' >> /etc/apache2/sites-available/000-default.conf

# Set permissions
RUN chown -R www-data:www-data /var/www/html \
    && chmod -R 755 /var/www/html

EXPOSE 80
