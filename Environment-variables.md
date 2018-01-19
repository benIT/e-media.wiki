This project uses [symfony's Dotenv Component.](https://symfony.com/doc/current/components/dotenv.html)

> Symfony Dotenv never overwrites existing environment variables.

## Testing and development
Setup config variable in [.env](https://github.com/benIT/e-media/blob/master/.env) file located at the root of the project:

`DB_TYPE=pgsql`

`DB_NAME=emedia`

`DB_USER=emedia`

`DB_PWD=emedia`

`DB_PORT=`

`DB_HOST=localhost`

`USE_X_SENDFILE_MODE=true`

`NGINX_LOCATION_X_SEND_FILE=stream-files`

...

because project evolves and it is impossible to keep documentation up to date , don't trust the lines that are written above. The best thing to do is to check the  [.env file](https://github.com/benIT/e-media/blob/master/.env) and to set the same env variables.

## Production

You should set up [real environment variables](http://symfony.com/doc/master/configuration/external_parameters.html#configuring-environment-variables-in-production).



