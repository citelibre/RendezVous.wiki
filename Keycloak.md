Keycloak is an openId connect authentication tools that allows single-sign-on features.

For now, it is set so that only front-end users (citizens) can connect. Back-end users log in directly thanks to the Lutece local database. BO authentication will soon be possible with Keycloak as well (WIP).

It uses the given MariaDB database for its own purpose.

# Administrate

One can access the keycloak admin interface via http://localhost:8081/ and log in with the following credentials: login:admin, password:admin1234

Users can be managed in the administration interface under Manage / Client.

A demo front office user is already set: login: test@paris.fr, password: test1234=TEST1234.

# Use

To test the openid-based connection, follow the link "Log in" provided in the main menu in the front office pages and simply fill the form fields.  

# Other uses

## Deactivate to use your own OpenID-based authentication system
If you want to use an external keycloak or an another OpenID provider please change its configuration in _oauth2_context.xml_ in
citelibre-rendezvous/webapp/WEB-INF/conf/override/plugins (for change callbackurl, client id, client secret...)
and in docker compose delete keycloak entry.

## Connect it to your own company directory
You can directly configure Keycloak so it connects with your enterprise directory. Follow the official documentation here : https://www.keycloak.org/docs/latest/server_admin/