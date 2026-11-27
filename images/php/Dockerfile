FROM php:8.2.34-apache

RUN apt-get update && \
    apt-get install -y iproute2 && \
    rm -rf /var/lib/apt/lists/*

COPY index.php /var/www/html/index.php
