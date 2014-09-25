This wiki contains the information you need to create and run your own economics experiments with [oTree](http://www.otree.org/).

See the topics in the sidebar. Below is a summary of the steps in oTree development.

### Setup

    git clone git@github.com:oTree-org/oTree.git
    cd oTree
    # if you are using Mac ("pip install -r" sometimes fails to install psycopg2, which is unnecessary locally)
    cat requirements.txt | while read PACKAGE; do pip install "$PACKAGE"; done
    # if you are using Windows
    gc .\requirements.txt | foreach {pip install $_}
    python recreate_environment.py
    python manage.py runserver

### Developing an app

#### Modify an existing app
Modify one of the apps in the library by modifying its `models.py`, `forms.py`, `views.py`, and templates as necessary.

#### Test your changes

* `python recreate_environment.py`
* `python manage.py runserver`
* Launch your browser to `http://127.0.0.1:8000/` and click on your session.

#### Create a new app

    otree startapp myappname
    
* In `_otree_experiments/settings.py`, add `myappname` to `INSTALLED_PTREE_APPS`.
* Edit the app's `models.py`, `forms.py`, `views.py`, and templates. 
* Add an entry to `_otree_experiments/settings.py`