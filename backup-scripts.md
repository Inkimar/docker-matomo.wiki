# Services running 

```
      Name                     Command               State          Ports        
---------------------------------------------------------------------------------
test-matomo_app_1   /entrypoint.sh apache2-for ...   Up      0.0.0.0:8080->80/tcp
test-matomo_db_1    docker-entrypoint.sh --max ...   Up      3306/tcp


```

## Login to database

1. ` docker exec -it test-matomo_db_1 bash `
2. ` mysql -u matomo -pingimar matomo `

## Script

### test-1
```
#!/bin/bash
source ../.db.env
NOW=`date +"%Y-%m-%d"`
TARGET=../backups

docker exec test-matomo_db_1 bash -c \
	'mysqldump -u ${MYSQL_USER} -p${MYSQL_PASSWORD} ${MYSQL_DATABASE}' | gzip > ${TARGET}/${MYSQL_DATABASE}-${NOW}.sql.g

```

## set up cron

### test for user 'ingierli'
`crontab -e `

15 20 * * * cd /home/ingierli/repo/test-matomo/bin && ./backup-to-isit.sh
