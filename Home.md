See the topics in the sidebar.

## Quick setup

    git clone git@github.com:oTree-org/oTree.git
    cd oTree
    pip install -r requirements.txt
    python recreate_environment.py
    python manage.py runserver

## Writing an app

### Modify an existing app
Modify one of the apps in the library by modifying its `models.py`, `forms.py`, `views.py`, and templates as necessary.

### Create a new app

    otree startapp myappname
    
* In `_otree_experiments/settings.py`, add `myappname` to `INSTALLED_PTREE_APPS`.
* Edit the app's `models.py`, `forms.py`, `views.py`, and templates. 
* Add an entry to `_otree_experiments/settings.py`

### Test your new app

* `python recreate_environment.py`
* `python manage.py runserver`
* Launch your browser to `http://127.0.0.1:8000/` and click on your session.