## Choose a location for your oTree work

Choose where on your computer you want to store your oTree work.
It can be anywhere, like a folder in "My Documents" or "Documents".


## Clone the repository

Create a GitHub account if you don't have one and install git, or the GitHub for Windows/Mac app.

Then clone this repository: `git@github.com:oTree-org/oTree.git`. If you are using GitHub for Windows, go [here](https://github.com/oTree-org/otree) and click "Clone in Desktop".

## Install dependencies
Change into the `oTree` directory (the one containing `requirements.txt`), and run the following command:

`pip install -r requirements.txt`

On Windows, this command will often fail because the `psycopg2` package often cannot be installed on Windows. However, this package is not necessary on Windows, so you can instead run the below PowerShell command, which will install all other packages in the list:

`gc .\requirements.txt | foreach {pip install $_}`

## Create the database

Run the following command (which creates the database):

`python recreate_environment.py`
	
## Test that it worked

Run the command `python manage.py runserver`.
You should see the following output on the command line::

    Validating models...

    0 errors found
    |today| - 15:50:53
    Django version |version|, using settings None
    Starting development server at http://127.0.0.1:8000/
    Quit the server with CONTROL-C.

Now that the server's running, visit `http://127.0.0.1:8000/` with your Web
browser. You should see a oTree login page. The username and password are defined in `_otree_experiments/settings.py`.