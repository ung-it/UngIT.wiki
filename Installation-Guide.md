**Skalvi.no** is super easy to install!

## Requirements
* Python > 3.X
* Python Django > 1.5
* Node > 6.9.X
* npm >  3.10.X
* Python virtualenv (optional, recommended)
* Python virtualenvwrapper (optional, recommended)

## Installation

**Installing Python virtualenv and Python virtualenvwrapper**
* [Installing virtualenv and virtualenvwrapper (Windows & Mac)](https://docs.google.com/document/d/1lBdWKDM_5CbG6x29v_ugWBzu4tOjrQ6DQEQS5pmtMCA/edit)
* [Installing Django in an virtaulenv](https://docs.google.com/document/d/1aVRHGlPqTPi0m2Q2QIqV3Upt_8wXmYw9gP8ICO0qlpo/edit)

**How to setup project**

1. If first time, you must create a virtualenv and install Django into the virtualenv. (see above)
2. Activate the virtualenv where you installed Django
3. Clone/Download project
4. Open terminal in project folder and type: `npm install`

***

**How to run server**

1. Navigate to project folder in terminal
2. (To be done when this functionallity is implemented in the package.json file) Run `node run build:production` to build the production React bundle. 
3. Be sure to activate your virtual environment at this point. If not, all dependencies will be installed at an OS-level, which is not recommended. With virtualenvwrapper this is achevied with `workon <ENV_NAME>`. If the virtual environment is not activated, the Python executable will be symlinked to the OS-level Python, and not the one isolated in the virtual environment.
4. Run (only required the first time): `pip install -r py-requirements.txt`
5. To start django-server type: `python manage.py runserver`
6. Navigate to "localhost:8000" in a browser

***

**Development**

*NB: All the below steps assumes the virtual environment to be activated. Why? See step 2 above*

1. Navigate to project folder in terminal
2. Run (only required the first time or in case of the addition of new requirements): `pip install -r py-requirements.txt`
3. Run: `node server.js`
4. Open a second terminal window and navigate to project folder
5. If any migrations need to be applied, do so now. This is done acheived with `python manage.py migrate`
6. Run: `python manage.py runserver`
7. Navigate to "localhost:8000" in a browser
