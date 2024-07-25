# Add/Update a plugin
## Add a plugin
To add a new plugin to your pom, add before the `</dependencies>` tag the block below.
```xml
    <dependencies>
        <dependency>
         ...
        </dependency> 
        <dependency>
            <groupId>fr.paris.lutece.plugins</groupId>
            <artifactId>**PLUGIN TECHNICAL NAME**</artifactId>
            <version>**[PLUGIN VERSION]**</version>
            <type>lutece-plugin</type>
        </dependency>
    </dependencies>
```

For example, adding the dependency information for the plugin htmlpage :
```xml
    <dependencies>
        <dependency>
         ...
        </dependency> 
        <dependency>
            <groupId>fr.paris.lutece.plugins</groupId>
            <artifactId>plugin-htmlpage</artifactId>
            <version>[5.1.2]</version>
            <type>lutece-plugin</type>
        </dependency>
    </dependencies>
```
Before spinning up your application, you have to change the dump in your mysql container, see the [Update your dump](https://github.com/citelibre/RendezVous/wiki/I-want-to-update-my-pom/_edit#update-your-dump) section.

***

## Update plugin
To update a new plugin to your pom, modify the version tag to set the plugin version you want to update it to.
```xml
    <dependencies>
        <dependency>
         ...
        </dependency> 
        <dependency>
            <groupId>fr.paris.lutece.plugins</groupId>
            <artifactId>**PLUGIN TECHNICAL NAME**</artifactId>
            <version>**[PLUGIN VERSION]**</version>
            <type>lutece-plugin</type>
        </dependency>
    </dependencies> 
```

Whilst updating a plugin may not necessarely result in changes to the database, we recommand you make a new dump to prevent any issues.

# Update your dump

Before spinning up your container, you have to make a new dump to ensure that your new plugin can run without any issues.

1. Copy the pom.xml file in another folder
```bash
mkdir repertoire_temporaire
cp pom.xml repertoire_temporaire/pom.xml
cd repertoire_temporaire
```

2. Modify your pom.xml and remove the dependency to site-theme-citelibre.

3. Run the command `mvn clean lutece:site-assembly` and wait for your app to be builded.

4. Go to the generated conf directory
```bash
cd target/<your site artifact Id>-<the version of your site>/WEB-INF/conf/
```

5. Edit db.properties
```sql
portal.url=jdbc:mysql://127.0.0.1:3307/temp_database?autoReconnect=true&useUnicode=yes&characterEncoding=utf8
portal.user=<your database username>
portal.password=<your database password>
```

6. Go back to the root directory and launch the following command and wait for completion.
```bash
cd ../../../..
mvn lutece:site-assembly antrun:run
```

7. Create a dump of the newly generated database.
```bash
mysqldump -u <your database user> -p<your password> --compatible=no_table_options --skip-set-charset --result-file=dump.sql temp_database
```

8. Replace the dump.sql file in your mysql container with the newly generated one. 😃 