# Installation 

Technical stack:
* language: >= php-7.0
* dbms: pgsql or mysql
* webserver: **nginx** (prefered) or apache2

## Prerequisites  

* [Configure webserver](https://github.com/benIT/e-media/wiki/Webserver)
* [Configure database](https://github.com/benIT/e-media/wiki/Database)


## Installation instructions

### Install sources

- Checkout a built version on the [releases page](https://github.com/benIT/e-media/releases). 

Fully built version bundled with all dependencies installed are available under `.tgz` archive.

OR
 
- Build the app from sources. [see building instructions](https://github.com/benIT/e-media/wiki/Building-the-app-from-sources). _This option is for developers only since you must rebuild the solution with all depencies and run then build jobs._

### Set environment variables 

[Checkout the dedicated page for setting up env vars](https://github.com/benIT/e-media/wiki/Environment-variables)


### Install database


#### Create database

    php bin/console doctrine:database:create
       

#### Create schema
    
    php bin/console doctrine:schema:create
    
#### Run migrations

    php bin/console doctrine:migrations:migrate -n

#### Load fixtures 

This will populate app with sample records: 
 
    php bin/console doctrine:fixtures:load --no-interaction --env=dev

#### Clear caches 

    php bin/console cache:clear --env=dev
    php bin/console cache:clear --env=prod

## Customisations


### Logo

To use your custom logo instead of the default one, put it as follow: `web/assets/dist/image/custom-logo.png`
