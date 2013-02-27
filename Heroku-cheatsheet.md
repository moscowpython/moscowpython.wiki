Some useful commands.

## Deploy staging

git push staging master

## Add new instance for git deploy

```bash
git remote add staging git@heroku.com:appname.git
```

## Scale web dynos

```bash
$ heroku ps:scale web=0
Scaling web processes... done, now running 0
```