This page is written for people who may not have Python development experience, and covers the basics of the command line, Python, pip, virtualenv, and an IDE. If you know about these tools, you can skip this page, except note that it's highly encouraged to develop your oTree apps with PyCharm, since oTree has special integration with PyCharm's autocompletion features.

## Basic understanding of command line

You need a basic understanding of your operating system's command prompt.
You should know common commands like ``ls``, ``cd``, and ``mv``,
and how to launch a program by entering its name at the command prompt.
Here is how to open your command prompt.

### Windows

- Click Start.
- In "Search programs and files" type: powershell
- Right-click on the app icon, then click "Run as administrator"

### Mac OS X

- Hold down COMMAND and hit the spacebar.
- In the top right the blue "search bar" will pop up.
- Type: terminal
- Click on the Terminal application that looks kind of like a black box.
- This will open Terminal.
- You can now go to your Dock and CTRL-click to pull up the menu, then select Options->Keep In Dock.

## Python installation

You will write your oTree apps in [Python](http://www.python.org/).

Python is an easy-to-learn yet powerful and versatile programming language.
It is very popular and has a great ecosystem of tutorials, libraries, and tools.

### Installation

#### Python interpreter

Install [Python](http://www.python.org/) version 2.7 (not 3.X).

On Windows, be sure to check the option to add Python to your PATH while installing.

On Mac/Unix, it is very likely that Python is already installed. Open the Terminal and write ``python`` and hit Enter. If you get something like `-bash: python: command not found` you will have to install it yourself. Otherwise, you're good.

#### Pip

You will need a program called Pip in order to install packages.

Then, download [get-pip.py](https://raw.github.com/pypa/pip/master/contrib/get-pip.py).

On Windows, right-click the Windows PowerShell app icon, then click "Run as administrator" and run this command:

`python get-pip.py`

On Mac/Unix, run:

`sudo python get-pip.py`

You will be asked to enter the admin password.
	
## virtualenv

### Setup 

Run ``pip install virtualenv`` on your command line. 

On Mac/Unix, if you get an error, use ``sudo pip install virtualenv``.

On Windows, if the system cannot find Pip, you might need to add it to your PATH. Assuming Python is installed in the standard location, the command is

`setx PATH "%PATH%;C:\Python27\Scripts"`

### Create a virtualenv

Choose a location where you will do your oTree work (could be a directory named `oTree Projects`), and run the following command:

    virtualenv venv

This will create an isolated Python environment.
This means you won't need administrator permissions to install libraries.
It also means that your your oTree programs will not break when a system-wide Python library is updated,
so your oTree experiment will still run the same way a year from now.

#### Mac

Go to your home directory (which appears in the sidebar of Finder windows),
and create a new file in TextEdit called '.bash_profile' (or open it if it already exists).
Add the following line::

    source /home/[path to your oTree directory]/venv/bin/activate

Then save and close the file. Open a new Terminal window.
You should see ``(venv)`` at the beginning of your prompt.

#### Windows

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


### PyCharm

Install [PyCharm](http://www.jetbrains.com/pycharm/).

The free 30-day trial of the Professional Edition is recommended, 
since it has features that make Django development much easier,
and thus ease the learning curve of oTree.

After 30 days, you can either get a free Classroom License
(as explained [here](http://www.jetbrains.com/pycharm/buy/index.jsp),
or downgrade to the free Community Edition, 
or buy an Academic License for $29.

You can use any Python editor you want,
but this documentation gives instructions assuming you are using PyCharm.
	
### Learning

You should have intermediate knowledge of Python to use oTree.

If you have programmed before in another programming language like Java, C#, C++, or Ruby,
Python will be very easy for you to pick up. Experience with scientific computing languages like R, Matlab, or Stata can also help,
but there will be more new concepts to learn.

You should at least understand the basics: 

* Variables
* Functions and return statements
* `if` statements, boolean logic (`and`, `or`), and equality testing (`==`)
* Lists
* Dictionaries
* `for` loops (or even better, list comprehensions)
* Classes: you don't need deep understanding of classes and objects, but should know how attributes and methods work, and the meaning of `self`.

If you need to learn Python, there are many good tutorials on the web you can choose from, such as:

* The [Codecademy](http://www.codecademy.com/tracks/python) interactive tutorial that runs in your browser.
* [Learn Python the Hard Way](http://learnpythonthehardway.org/book/) (You can skip Exercises 11-17.)

Though you don't necessarily need to complete the entire tutorials. You might want to try diving into oTree and seeing what concepts you understand and don't understand, and then educating yourself on those.