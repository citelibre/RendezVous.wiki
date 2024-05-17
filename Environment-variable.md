Copy the `external.env` file as `.env` in the root directory. There you should assign values for
environment variables containing sensitive data, such as external database connection information.

These variables should be manually set. 

Here is a list of variables (key) that
need to be set in the `.env` file (key with = as separator):

 * `LUTECE_DB_USER`   : Set the user for the database connection
 * `LUTECE_DB_PWD`    : Set the password for the database connection
 * `LUTECE_DB_NAME`   : Set db name (schema) where your lutece tables are created
 * `LUTECE_DB_HOST`   : Set the mysql host where your database is hosted
 * `LUTECE_DB_PORT`   : Set the mysql port (if no set use by default 3306)
 * `LUTECE_MAIL_HOST` : Set the SMTP host
 * `LUTECE_MAIL_PORT` : Set the SMTP port
 * `LUTECE_MAIL_USER` : Set user authentification if your SMTP proivder required an authent
 * `LUTECE_MAIL_PWD`  : Set password authentification if your SMTP proivder required an authent
 * `KEYCLOAK_USER`    : Set user admin for keycloak (default is admin)
 * `KEYCLOAK_PASSWORD`: Set admin password (default admin1234)
 * `DB_VENDOR`        : db type for keycloak (default mysql)
 * `DB_ADDR`          : db host (by default we use db container)
 * `DB_DATABASE`      : database name for keycloak (default keycloak)
 * `DB_USER`         : database user for keycloak 
 * `DB_PASSWORD`     : database password for keycloak 