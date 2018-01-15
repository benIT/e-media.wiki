This project uses [symfony's Dotenv Component.](https://symfony.com/doc/current/components/dotenv.html)

> Symfony Dotenv never overwrites existing environment variables.

## Testing and development
Setup config variable in [.env](https://github.com/benIT/e-media/blob/master/.env) file:

`DB_NAME=emedia`

`DB_USER=emedia`

`DB_PWD=emedia`

`DB_PORT=`

`DB_HOST=localhost`

set the following variable to true, if you want to use webserver to stream file instead of php. But you must [configure your webserver](https://github.com/benIT/e-media/wiki/Webserver) to use it.

`USE_X_SENDFILE_MODE=true`

set the following variable to the nginx location for serving large files. [see configure your webserver](https://github.com/benIT/e-media/wiki/Webserver)

`NGINX_LOCATION_X_SEND_FILE=stream-files`

## Production

You should set up [real environment variables](http://symfony.com/doc/master/configuration/external_parameters.html#configuring-environment-variables-in-production).



