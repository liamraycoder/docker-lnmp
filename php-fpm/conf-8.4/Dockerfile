FROM php:8.4-fpm-alpine

LABEL maintainer="YanlongMa <json_vip@163.com>"

# 阿里云 alpine 源
RUN sed -i 's/dl-cdn.alpinelinux.org/mirrors.aliyun.com/g' /etc/apk/repositories

# 构建依赖 + 运行依赖一次性装，编译完立刻删掉构建工具
RUN apk --no-cache add \
        autoconf \
        build-base \
        linux-headers \
        libaio-dev \
        zlib-dev \
        curl \
        git \
        freetype-dev \
        libjpeg-turbo-dev \
        libmcrypt-dev \
        libpng-dev \
        libtool \
        bzip2 \
        bzip2-dev \
        libstdc++ \
        libxslt-dev \
        openldap-dev \
        imagemagick-dev \
        libzip-dev \
        make \
        zip \
        unzip \
        wget \
        libmemcached-dev \
        gcc \
        libffi-dev \
        openssl-dev \
        libevent-dev \
        librdkafka-dev \
        # 运行期保留库
        libaio \
        zlib \
        libpng \
        freetype \
        libjpeg-turbo \
        libmcrypt \
        libzip \
        libxslt \
        openldap \
        imagemagick \
        libmemcached \
        librdkafka \
    && docker-php-ext-configure gd --with-freetype --with-jpeg \
    && docker-php-ext-install -j$(nproc) \
        bcmath \
        pdo_mysql \
        mysqli \
        sockets \
        pcntl \
        opcache \
        zip \
        gd \
    && pecl install \
        event-3.0.8 \
        redis \
        mongodb \
        memcached-3.2.0 \
        swoole \
        xlswriter-1.5.4 \
        rdkafka \
        xdebug \
    && docker-php-ext-enable \
        event \
        redis \
        mongodb \
        memcached \
        swoole \
        xlswriter \
        rdkafka \
        xdebug \
    && rm -rf /tmp/pear \
    # 清理构建工具
    && apk del --purge \
        autoconf \
        build-base \
        linux-headers \
        libaio-dev \
        zlib-dev \
        freetype-dev \
        libjpeg-turbo-dev \
        libmcrypt-dev \
        libpng-dev \
        bzip2-dev \
        libxslt-dev \
        openldap-dev \
        imagemagick-dev \
        libzip-dev \
        libmemcached-dev \
        libffi-dev \
        openssl-dev \
        libevent-dev \
        librdkafka-dev

# Xdebug 配置
RUN echo "xdebug.mode=debug" >> /usr/local/etc/php/conf.d/docker-php-ext-xdebug.ini \
    && echo "xdebug.client_host = host.docker.internal" >> /usr/local/etc/php/conf.d/docker-php-ext-xdebug.ini \
    && echo "xdebug.idekey = PHPSTORM" >> /usr/local/etc/php/conf.d/docker-php-ext-xdebug.ini

# Composer
RUN curl -sS https://getcomposer.org/installer | php \
    && mv ./composer.phar /usr/local/bin/composer \
    && composer config -g repo.packagist composer https://mirrors.aliyun.com/composer

VOLUME /var/www
WORKDIR /var/www
EXPOSE 9000
CMD ["php-fpm"]
