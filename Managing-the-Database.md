You can view and manage the database through [phpMyAdmin](https://www.phpmyadmin.net/) which should be available at `http://localhost:9082`, by default. Unless you've changed the `PHPMYADMIN_PORT` value in the `.env` file

In addition, a couple of utility script is included to import and export the database. If you'd like to import a database, put it inside the `dump` directory in the `wp-locker` directory, and run the following command; replace the `{{ database-name }}` with the SQL filename given.

```
bash bin/mysql-import.sh dump/{{ database-name }}.sql
```

> **NOTE**: Replace the `{{ database-name }}` with the filename given. This process may take a while (perhaps, some minutes to almost an hour) to complete. However, If the process is hanging or unreasonably too long, you might be better to terminate the operation and import the database through an app like [Sequel Pro](https://github.com/tfirdaus/wp-locker/wiki/Using-Sequel-Pro) or [Navicat for Windows](https://www.navicat.com/en/products).

Run the following command to export the database. The database will be added to the `dump` directory.

```
bash bin/mysql-export.sh
```