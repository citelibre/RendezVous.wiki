If you need to persist your data with an embedded database and solr you can use a local directory.
In docker-compose.yml uncomment the volumes section

For example for the following volume
```
        volumes:
            - ./mysql-data:/var/lib/mysql
```

 Create the local directory mysql-data
 ```
    mkdir mysql-data
 ```

For solr, uncomment 
```
        volumes:
            - ./solr-data:/var/solr/data/citelibre/data
```
 Create the local directory solr-data
 ```
    mkdir solr-data
 ```


You can then launch docker compose 
```bash
    docker-compose up -d
```

in the local directory mysql-data and solr-data you will see some files and directory being created.