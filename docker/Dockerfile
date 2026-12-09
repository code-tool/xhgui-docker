FROM xhgui/xhgui:0.24.1
USER root
RUN set -eux \
 && apk del --no-cache php83-pecl-mongodb \
 && apk add --no-cache \
      --repository=https://dl-cdn.alpinelinux.org/alpine/v3.21/community \
      'php83-pecl-mongodb=1.20.1-r0'

RUN set -eux \
 && sed -i -e 's#^listen\s*=.*#listen = 127.0.0.1:9000#' \
           -e 's#^user\s*=#;user =#' \
           -e 's#^group\s*=#;group =#' \
           /etc/php83/php-fpm.d/www.conf \
 && sed -i 's|^user nginx;|# user nginx;|' /etc/nginx/nginx.conf \
 && sed -i -e 's#listen\s\s*80 default_server;#listen 8080 default_server;#' \
           -e 's#fastcgi_pass\s\s*[^;]*;#fastcgi_pass 127.0.0.1:9000;#' \
           /etc/nginx/http.d/default.conf \
 && install -d -o www-data -g www-data /run/nginx \
 && chown -R www-data:www-data /var/lib/nginx /var/log/nginx
USER 82
EXPOSE 8080