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

    heroku addons:add pgbackups --remote staging
    heroku addons:add pgbackups --remote production
    heroku pgbackups:capture --remote production
    heroku pgbackups:restore DATABASE `heroku pgbackups:url --remote production` --remote staging