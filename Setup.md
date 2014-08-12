## Choose a location for your pTree work

Choose where on your computer you want to store your pTree work.
It can be anywhere, like a folder in "My Documents" or "Documents".

Create a directory called 'pTree'.

## Create a virtualenv

Open the 'pTree' directory in your command line,
and type the following command:

    virtualenv venv

This will create an isolated Python environment.
This means you won't need administrator permissions to install libraries.
It also means that your your pTree programs will not break when a system-wide Python library is updated,
so your pTree experiment will still run the same way a year from now.

### Mac

Go to your home directory (which appears in the sidebar of Finder windows),
and create a new file in TextEdit called '.bash_profile' (or open it if it already exists).
Add the following line::

    source /home/[path to your pTree directory]/venv/bin/activate

Then save and close the file. Open a new Terminal window.
You should see ``(venv)`` at the beginning of your prompt.

### Windows

In PowerShell, type::

    notepad $profile

(You may be prompted to create a new file, which you should do.)
Add the following line (including the dot at the beginning)::

    . "C:\[path to your virtual environment]\venv\Scripts\activate.ps1"
    
Then save and close the file. Open a new PowerShell window.
You should see ``(venv)`` at the beginning of your prompt.

If you get an error stating that "the execution of scripts is disabled," run the command

`Set-ExecutionPolicy Unrestricted`

and try again.


## Install pTree

On your command line, type ``pip install django-ptree``.

pTree is built on top of Django,
which is the most popular web development framework for Python.
When you install pTree, Django will get installed automatically.

## Create your project

Run the following command:

`ptree startproject _ptree_experiments`

On Windows, you may have to do `python venv\Scripts\ptree startproject _ptree_experiments`
    
This will create a `_ptree_experiments` directory in your current directory. If it didn't
work, see the [Django troubleshooting](https://docs.djangoproject.com/en/dev/faq/troubleshooting/#troubleshooting-django-admin-py) page.

Then change into that directory and run the following command (which creates the database):

`python manage.py syncdb`
	
## Test that it worked

Let's verify this worked. Change into the outer `_ptree_experiments` directory and run the command `python manage.py runserver`. 
You'll see the following output on the command line::

    Validating models...

    0 errors found
    |today| - 15:50:53
    Django version |version|, using settings None
    Starting development server at http://127.0.0.1:8000/
    Quit the server with CONTROL-C.

Now that the server's running, visit `http://127.0.0.1:8000/` with your Web
browser. You should see a pTree login page. The username and password are defined in `_ptree_experiments/settings.py`.