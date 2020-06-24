# Services running 

```
      Name                     Command               State          Ports        
---------------------------------------------------------------------------------
test-matomo_app_1   /entrypoint.sh apache2-for ...   Up      0.0.0.0:8080->80/tcp
test-matomo_db_1    docker-entrypoint.sh --max ...   Up      3306/tcp


```

## Login to database

` docker exec -it test-matomo_db_1 bash `