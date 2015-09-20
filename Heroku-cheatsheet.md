Some useful commands.

## Deploy staging

    git push staging master


## Add new instance for git deploy


    git remote add staging git@heroku.com:appname.git


## Scale web dynos


    $ heroku ps:scale web=0
    Scaling web processes... done, now running 0


## Collectstatic

    heroku run python manage.py collectstatic --noinput

## Migrate

    heroku run python manage.py migrate --noinput

## Copy production db to staging

    heroku pg:backups capture --app=moscowdjango
    heroku pg:backups restore `heroku pg:backups public-url --app=moscowdjango -q` DATABASE --app=moscowdjango-staging