# Cloud

## Environment variables 
[Checkout the dedicated page for setting up env vars](https://github.com/benIT/e-media/wiki/Environment-variables)

## Heroku

    heroku login
    heroku pg:reset --confirm e-media
    git push heroku master
    heroku run php bin/console doctrine:schema:update --force
    heroku run php bin/console doctrine:migrations:migrate -n
