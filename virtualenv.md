## Create venv
    $ mkdir myproject
    $ cd myproject
    $ virtualenv venv
    New python executable in venv/bin/python
    Installing setuptools, pip............done.

## Install Flask in venv
### Windows:  

    $ venv\Scripts\activate
    (venv) $ pip install Flask
    (venv) $ deactivate

## Usage
### Windows:  

    $ cd myproject
    $ venv\Scripts\activate
    (venv) $ set FLASK_APP=hello.py
    (venv) $ flask run
     * Serving Flask app "hello"
     * Running on http://127.0.0.1:5000/ (Press CTRL+C to quit)
    CTRL+C
    (venv) $ deactivate

## Issues
### Windows:  
* If you use PowerShell there might be an error:  

        $ venv\Scripts\activate
        ...cannot be loaded because the execution of scripts is disabled on
        this system. Please see "get-help about_signing" for more details.
In that case you need to change the PowerShell Script Execution Policy:  
`Set-ExecutionPolicy Unrestricted -Force`

* If you use PowerShell there might be an error:

        $ set FLASK_APP=hello.py
        $ flask run
        Error: Could not locate Flask application. 
        You did not provide the FLASK_APP environment variable.
In that case instead of using `set FLASK_APP = hello.py`, try `$env:FLASK_APP = "hello.py"`


    