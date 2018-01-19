# Database

To set DBMS, set the `DB_TYPE` environment variable to `mysql` or `pgsql`. 

See the [dedicated environment variable page.](https://github.com/benIT/e-media/wiki/Environment-variables)

## mySQL

### Server requirement

    sudo apt-get install -y mariadb-server mariadb-common mariadb-client
    sudo mysql -uroot -e "CREATE USER 'emedia'@'localhost' IDENTIFIED BY 'emedia';"
    sudo mysql -uroot -e "GRANT ALL ON *.* TO 'emedia'@'localhost';"
    
                
## PostgreSQL

### Server requirement
                        
    sudo apt-get -y install postgresql phppgadmin php7.0-pgsql
    sudo phpenmod pdo_pgsql
    sudo -u postgres psql -c "CREATE USER emedia WITH PASSWORD 'emedia' CREATEDB;"