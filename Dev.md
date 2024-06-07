# Build in local and launch project

```bash
    $ make test
```

# Delete all apps containers
```bash
    $ make test-down
```

# Change lutece dump
If you have a new dump, go into mysql and replace the content of 1-dump.sql by the new one.

You must do some actions :

* Check that you dump is correct for special french character ( like ├⌐ )

* In your dump file, at top of the file add  CREATE DATABASE/ USE instruction 

```bash
CREATE DATABASE lutece;
USE lutece;
```

* Replace matomo info
  
```bash
	('matomo.site_property.server.http.url', 'http://localhost/'),
	('matomo.site_property.server.https.url', 'http://localhost/'),
	('matomo.site_property.site.id', '1'),
        ('matomo.site_property.widget.auth.token', 'cfa9a798abd584817e2eb94d7bc14bb0'),
``` 

* Replace adminpack instruction by admin and password admin (in html section)
  
```bash
<p class="p-small">Demo user access-code is <strong>"admin"</strong> and the password is <strong>"adminadmin"</strong>
``` 

* replace user admin with correct password and change the expiration date (in this sample i use 2023-02-08 09:58:00)
```bash
	(1, 'admin', 'AdminNom', 'adminPrénom', 'lutece@paris.fr', 0, 'PLAINTEXT:adminadmin', 'fr', 0, 0, 0, '2023-02-08 09:58:00', 1698479072663, 0, '2022-10-28 09:44:32', 'all'),
``` 

* verify  admin user role : he must have the Matomo stats roles (in User menu => configure permission => at the end of the list)

# Edit properties

You can edit properties in the citelibre-rendezvous/webapp folder.

If you edit in the citelibre-rendezvous/src you can **lose** this settings because webapp erased src settings with his own and maven relaunch the project build when you edit src folder or pom file.


# Recompile citelibre

Go into citelibre-rendezvous directory

```bash
    cd citelibre-rendezvous
```

Update pom.xml file with the new version

## Build the new image

```bash
    docker build -t <name of your image> .
```
For the first build, takes a coffee ... or four :-) (compilation time is about 20 minutes, maven download dependencies is very time expensive)

## Launch

```bash
    docker run <your optional configuration> -t <name of your image> 
```

# Publish on the Docker Hub
After you can launch Makefile task (you need to install make utility in utils/outils directory and edit the name of repositories with yours)  :

* Log into docker hub

```bash
    docker login
```

* Building all images 

```bash
    make build
```

* Publish images into docker hub

```bash
    make publish
```