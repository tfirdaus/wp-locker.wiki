It's also possible to make a direct connection to the database with [Sequel Pro](https://www.sequelpro.com/). Using an app like Sequel Pro is preferable as it's often more reliable to perform a heavy task on MySQL rather than through phpMyAdmin or the CLI. In **TCP/IP** section, enter the following credentials to connect to the database.

* **Host**: `127.0.0.1`
* **Username**: `root`
* **Password**: `root`
* **Database**: `wordpress`
* **Port**: `3062` (or find the port in the `DB_PORT` variable in `.env` file)

