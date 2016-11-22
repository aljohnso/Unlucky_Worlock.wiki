We are fallowing the blue print give at http://damyanon.net/flask-series-structure/

with the basic structure being 
`│   run.py`

`├───bin`

`├───POA

`│   │   __init__.py`

`│   ├───admin`

`│   │       controllers.py`

`│   │       __init__.py`

`│   └───main`

`│           controllers.py`

`│           __init__.py`

`├───docs`

`└───tests`

`__init__.py`

Brief Description of the Application Structure

bin – in this folder you could place your scripts, that will be executed on the command line;
docs – in this folder you could place project related documentation files;
tests – this folder contains your unit tests, I will prepare a blog post on this topic in the Flask Series;
[app_name] – contains the application itself, in this demo application I will name it a bookshelf;
run.py – this file is used to run the Flask application, where the contents of the file is: