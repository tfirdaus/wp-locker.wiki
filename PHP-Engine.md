By default, WP-Docker will run the localhost with PHP 7.2. If you'd like to switch the PHP version, you can change image defined in the `Dockerfile` to another PHP-Apache image available in [WP Docklines](https://hub.docker.com/r/tfirdaus/wp-docklines/) lineup.

- `tfirdaus/wp-docklines:php5.6-apache`
- `tfirdaus/wp-docklines:php7.0-apache`
- `tfirdaus/wp-docklines:php7.1-apache`
- `tfirdaus/wp-docklines:php7.2-apache`

Here is an example of changing it to PHP 5.6:

```
FROM tfirdaus/wp-docklines:php5.6-apache

# Site configuration.
COPY ./config/wp-locker-php.ini /usr/local/etc/php/conf.d/
COPY ./config/wp-config-sample.php /usr/src/wordpress/
COPY ./config/wp-locker.conf /etc/apache2/sites-available/
COPY ./config/wp-locker-ssl.conf /etc/apache2/sites-available/

# SSL cert.
COPY ./ssl/certs/wp-locker-crt.pem /etc/ssl/certs/
COPY ./ssl/certs/wp-locker-key.pem /etc/ssl/private/

# Enable and activate SSL.
RUN a2enmod ssl \
	&& a2ensite wp-locker \
	&& a2ensite wp-locker-ssl

EXPOSE 80 443
```

Then, run `bash bin/up.sh -d` to rebuild the Docker image.