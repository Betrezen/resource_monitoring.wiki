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
    (venv) $ ...
    (venv) $ deactivate

## Issues
### Windows:  
If you use PowerShell there might be an error:  

    ...cannot be loaded because the execution of scripts is disabled on
    this system. Please see "get-help about_signing" for more details.

In that case you need to change the PowerShell Script Execution Policy:  
`Set-ExecutionPolicy Unrestricted -Force`