This page describes how to write a pTree app.

## Creating the app

First, choose a name for your app that is descriptive and short,
since you will be typing it and using it frequently.
For example, if you are implementing the [prisoner's dilemma](http://en.wikipedia.org/wiki/Prisoner's_dilemma),
you can choose the name `prisoner`.
If you are implementing the [public goods game](http://en.wikipedia.org/wiki/Public_goods_game),
you can choose the name `publicgoods`.

At your command line, go inside your project directory (the directory containing `manage.py`),
and run this command, where `your_app_name` is the name you have chosen for your app:

    ptree startapp your_app_name

Note: nn Windows, you may have to do:

    python ..\venv\Scripts\ptree startapp your_app_name
    
This will create a new app based on a pTree template, with most of the structure already set up for you.

Think of this as a skeleton to which you can add as much as you want.
You can add your own classes, functions, methods, and attributes,
or import any 3rd-party modules.

## Open your project for editing


Launch PyCharm, and select "Open Directory".
Navigate to the outer `_ptree_experiments` directory (not the subfolder that has the same name) and click OK.
When the project opens, on the left-hand site you should see a directory tree that expands to the following::

    ptree_experiments/
        manage.py
        ptree_experiments/
            __init__.py
            settings.py
            urls.py
            wsgi.py    
        <your_app_name>
            static/
            templates/
            utilities/
                __init__.py
                admin.py                
            __init__.py
            forms.py
            models.py
            views.py

## Install your new app
          
Go to ``_ptree_experiments/settings.py`` and append your app's name (as a string) to ``INSTALLED_PTREE_APPS``, like this::
    
    INSTALLED_PTREE_APPS = [
        'myappname',
    ]

Then go to `_ptree_experiments/session.py` and append your app's name (as a string) to `subsession_names`.