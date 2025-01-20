treenation

# How to setup

## To run the containers just do: 
```sh 
docker-compose up -d
```

To login to the admin panel the credentials are: 

- User: demo@prestashop.com
- Pass: prestashop_demo

## To stop the server 
```sh
docker-compose down
```

### Troubleshoot 
- `For security reasons, you cannot connect to the back office until you have:`
```sh
docker exec -it  <container_id> bash
mv admin admin329jwreis1ryykowiny
```
- To connect to the database
The *phpmyadmin* just use the username and password of the dockerfile in the http://localhost:8081/


## To deploy 
```sh
mkdir treenation
mv config.xml logo.png treenation.php views treenation/
zip -r treenation.zip treenation
````