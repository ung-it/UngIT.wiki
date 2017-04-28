![Logo](http://folk.ntnu.no/thomawol/Wiki%20resources/logoSmall.png)

**Skalvi.no** is a modern web portal product developed under the project Ung IT[Ung IT], that addresses the problem:

>“Children with special needs often have difficulties finding and getting involved in leisure activities outside school”. 

The web portal is primarily for children with special needs between the age 10 to 15 years old. The activities that will be hosted on the web portal is within the region Trondheim Municipality.

The project is developed by a group of Bachelor Informatics students at NTNU (Norwegian University of Science and Technology), as a bachelors thesis on behalf of Sintef Digital[Sintef] and Trondheim Municipality[Trondheim], 
   
## Resources

* [Ung IT](http://www.sintef.no/prosjekter/ungit/)
* [Sintef](http://www.sintef.no/en/information-and-communication-technology-ict/)
* [Trondheim](https://www.trondheim.kommune.no/kommuneweb2/)

### Translations (Unofficial)

* [Norsk](wiki/page/file.html)

## Technologies

* Python Django web framework
* Reactjs 
* Node and Node packages manager

## Installing and Contributions

### How to setup project

1. Clone/Download project
2. Open terminal in project folder and type: `npm install`

### How to run server

1. Navigate to project folder in terminal
2. (To be done when this functionality is implemented in the package.json file) Run `node run build:production` to build the production React bundle. 
3. Be sure to activate your virtual environment at this point. If not, all dependencies will be installed at an OS-level, which is not recommended. With virtualenvwrapper this is achevied with `workon <ENV_NAME>`. If the virtual environment is not activated, the Python executable will be symlinked to the OS-level Python, and not the one isolated in the virtual environment.
4. Run (only required the first time): `pip install -r py-requirements.txt`
5. To start django-server type: `python manage.py runserver`
6. Navigate to "localhost:8000" in a browser

### Local Development
Browsers enforce strict security permissions to prevent you from reading files out of the local file system. To develop locally, you must run a local web server. Luckily all you need to do, to be able to develop locally is already in the project source code. All you need to do is the following; 

*NB: All the below steps assumes the virtual environment to be activated. Why? See step 2 above*

1. Navigate to project folder in terminal
2. Run (only required the first time or in case of the addition of new requirements): `pip install -r py-requirements.txt`
3. Run: `node server.js`
4. Open a second terminal window and navigate to project folder
5. If any migrations need to be applied, do so now. This is done acheived with `python manage.py migrate`
6. Run: `python manage.py runserver`
7. Navigate to "localhost:8000" in a browser

## Supported Environments

skalvi.no supports so-called “modern” browsers, which generally means everything _except_ IE8 and older versions. skalvi.no is tested against Firefox, Chrome, Safari, Opera, IE9+, Android and iOS. Parts of skalvi.no may work in older browsers, as the skalvi.no core has minimal requirements: JavaScript.

