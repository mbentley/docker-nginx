FROM mbentley/nginx:latest
LABEL maintainer="Matt Bentley <mbentley@mbentley.net>"

RUN apk add --no-cache bash bind-tools imagemagick imagemagick-svg openssl php85 php85-bcmath php85-bz2 php85-ctype php85-curl php85-exif php85-fileinfo php85-gd php85-fpm php85-ftp php85-gettext php85-gmp php85-iconv php85-intl php85-imap php85-json php85-ldap php85-mbstring php85-mysqli php85-pecl-apcu php85-pecl-igbinary php85-pecl-imagick php85-pecl-memcached php85-pecl-redis php85-pecl-smbclient php85-pdo php85-pdo_mysql php85-pdo_pgsql php85-phar php85-pgsql php85-pcntl php85-posix php85-simplexml php85-sodium php85-sysvsem php85-xml php85-xmlreader php85-xmlwriter php85-zip s6 ssmtp wget whois &&\
  mkdir /etc/supervisor.d &&\
  sed -i 's/post_max_size = 8M/post_max_size = 16M/g' /etc/php85/php.ini &&\
  sed -i "s#upload_max_filesize = 2M#upload_max_filesize = 8M#g" /etc/php85/php.ini &&\
  sed -i "s#listen = 127.0.0.1:9000#listen = /var/run/php/php-fpm85.sock#g" /etc/php85/php-fpm.d/www.conf &&\
  sed -i "s#^;listen.owner = nobody#listen.owner = www-data#g" /etc/php85/php-fpm.d/www.conf &&\
  sed -i "s#^;listen.group = nobody#listen.group = www-data#g" /etc/php85/php-fpm.d/www.conf &&\
  sed -i "s#^;listen.mode = 0660#listen.mode = 0660#g" /etc/php85/php-fpm.d/www.conf &&\
  sed -i "s#^user = nobody#user = www-data#g" /etc/php85/php-fpm.d/www.conf &&\
  sed -i "s#^group = nobody#group = www-data#g" /etc/php85/php-fpm.d/www.conf

ENV FASTCGI_PASS="unix:/var/run/php/php-fpm85.sock"
COPY default /etc/nginx/sites-available/default
COPY s6 /etc/s6

RUN mkdir /var/run/php &&\
  chown -R www-data:www-data /var/log/php85 /var/run/php

EXPOSE 80
CMD ["s6-svscan","/etc/s6"]
