To do a full setup with an existing database from your magento project you must complete some steps that are detailed here:

1. First ou have to dump the db of your existing project.
```
mysqldump -u user -p database | gzip > db-dump-latest.sql.gz
```

2. You'll also need your crypted key under app/etc/env.php:
```
 'crypt' =>
  array (
    'key' => '***************************',
  )
```

3. Put your dump in extra directory.

4. Create extra/100-pre-build.sh sequence and add this script to import your dump:
```
#!/bin/bash

if [ $PROJECT_SOURCE == "composer" ]; then
	exit 0;
fi

# Execute import sql
if [ -f /home/vagrant/extra/db-dump-latest.sql.gz ]; then
	rm -f /home/vagrant/extra/db-dump-latest.sql
	gunzip /home/vagrant/extra/db-dump-latest.sql.gz
fi
if [ -f /home/vagrant/extra/db-dump-latest.sql ]; then
	echo '--- Magento db dump import ---'
	mysql -u vagrant -pvagrant -e "USE ${PROJECT_NAME};SET FOREIGN_KEY_CHECKS = 0;source /home/vagrant/extra/db-dump-latest.sql;SET FOREIGN_KEY_CHECKS = 1;"
	mysql -u vagrant -pvagrant -e "USE ${PROJECT_NAME};SET FOREIGN_KEY_CHECKS = 0;TRUNCATE TABLE admin_passwords;TRUNCATE TABLE admin_user;SET FOREIGN_KEY_CHECKS = 1;"
fi
```

5. Create extra/120-post-build.sh and add this script with your crypted key:
```
#!/bin/bash

if [ $PROJECT_SOURCE == "composer" ]; then
	exit 0;
fi

# Crypted Key
sudo -u "$PROJECT_SETUP_OWNER" bin/magento setup:config:set -n --key "put here the value of your crypted key"
```

6. Once it's done you just have to add this in your Vagrantfile in order to upload the dump to guest machine.
```
# Extra provisionner
  ...
  process_extra_file(config, 'extra/db-dump-latest.sql.gz')
  ...
```

7. Run vagrant provision and everything should work.