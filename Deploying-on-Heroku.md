TODO: add content about:

* Procfile
* requirements.txt
* env vars (heroku config)
* add-ons (Sentry, PG backups)

To add an existing remote:

`heroku git:remote -a ancient-coast-2653 -r demo`

To create new remote:
```
heroku login  # if not yet
heroku create
git push heroku master
heroku config:set HEROKU=1
heroku run python manage.py syncdb
```