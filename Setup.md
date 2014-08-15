## Choose a location for your oTree work

Choose where on your computer you want to store your oTree work.
It can be anywhere, like a folder in "My Documents" or "Documents".


## Clone the repository

Create a GitHub account if you don't have one and install git, or the GitHub for Windows/Mac app.

Then clone this repository: `git@github.com:oTree-org/oTree.git`. If you are using GitHub for Windows, go [here](https://github.com/oTree-org/otree) and click "Clone in Desktop".

Change into the `oTree` directory (the one containing `manage.py`), and run the following command (which creates the database):

`python manage.py syncdb`
	
## Test that it worked

Let's verify this worked. Change into the `oTree` directory and run the command `python manage.py runserver`.
You'll see the following output on the command line::

    Validating models...

    0 errors found
    |today| - 15:50:53
    Django version |version|, using settings None
    Starting development server at http://127.0.0.1:8000/
    Quit the server with CONTROL-C.

Now that the server's running, visit `http://127.0.0.1:8000/` with your Web
browser. You should see a oTree login page. The username and password are defined in `_otree_experiments/settings.py`.