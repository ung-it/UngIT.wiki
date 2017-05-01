The following section will contain information about all tools used for product development and hosting in this project.

Front End
---------

### React

For front end development the group chose to use components defined in React library for Javascript combined with HTML-files created using Django templates. The React library offers easy creation of components that are dynamic, fast rendering, and is user friendly. This resulted in being able to create web pages that are responsive and load fast. Using React, the overall structure of the project also became organized, easy to understand and update. It also allowed much reuse of code, saving time and complexity.

### Redux

To ensure the application behaved consistently the group decided to use Redux. “Redux is a predictable state container for JavaScript apps” . By using Redux the group managed to cope with state mutations and asynchronicity, and manage the state of the data in the application. The group utilised Redux with the React components, and it was principally used to filter and serach for the activities presented to the users, and assure consistent state among the application.

### Bootstrap

Another tool used for front end development is Bootstrap . This is one of the most used HTML, CSS and Javascript frameworks to develop responsive and mobile websites. The group chose to use Bootstrap because it helps writing organized code, saving time writing CSS-code because of the many pre-written styles and components that group can reuse. This also reduces the code complexity and lines of code.

### Material Design Lite

Material Design Lite is a library for designing dynamic websites, and does not rely on any other Javascript frameworks. *“It aims to optimize for cross-device use, gracefully degrade in older browsers, and offer an experience that is immediately accessible.”* . The group chose to use Material Design Lite because it helps to create a clean and modern design, behaves consistent on different platforms, and provides a rich library of predefined components ready to use.

Back End
--------
#### Project Platform
>In IT, a platform is any hardware or software used to host an application or service. An application platform, for example, consists of hardware, an operating system and coordinating programs that use the instruction set for a particular processor or microprocessor. In this case, the platform creates a foundation that ensures object code will execute successfully. - `http://searchservervirtualization.techtarget.com/definition/platform`

Based on this definition the project platform is Amazon Web services (AWS) cloud server platform. With Python Django web framework. The project is hosted on this platform because Amazon is huge and can "survive" everything. This was a important factor in the decision to use AWS, because the customer want's the information and application to run without the risk of losing data, if a platform provider suddenly stops to exists.
Since the application is a "proof of concept" Django was chosen as web framework because it comes with a lot of the functionality the application needs and enables for fast development

### Amazon Web Services - EC2

Amazon Web Services (denoted as AWS) is a cloud services platform, offering compute power, database storage and much more . The group proposed to host the web portal on a Virtual Private Server (denoted as VPS) instead of web hotel to the customer. Based on the benefits and discussions; the customer decided to use VPS as hosting service, and to go with AWS as provider. The customer chose AWS as the VPS provider because they are one of the major providers on the market. A customer requirement was that the production data was safe and would not disappear. AWS, provide this security and thus fulfills the requirement.

The group choose to use Amazon Elastic Compute Cloud (denoted as EC2) . It is a web service that gives complete control of the computing resources and reduces time used to create a VPS instance. The decision was also given by the fact that part of the team have prior experience with EC2 technology.

### Nginx

The group chose to use Nginx as a reverse proxy and load balance between the EC2 instance and the web portal application. The use of reverse proxy can hide the existence of an origin server, and to reduce the stress-load on the web portal. The group decided to use Nginx instead of e.g. Apache2, because the member who was main responsible for the back end had prior experience with Nginx.

### uWSGI

uWSGI is a deployment option on servers like Nginx, and aims at full stack developing for building hosting services. WSGI stands for Web Server Gateway Interface. The reason uWSGI was used in this project is because “A traditional web server does not understand or have any way to run Python applications.” - Thus the group decided to use uWSGI because it can communicate with Nginx and the python application. Nginx takes the user request, passes it to uWSGI, which then passes the request to the application through Unix ports and then get the response from the application, gives it to Nginx which sends the response to the user. Thus, by using Nginx and uWSGI, the application gains more speed and faster responses for the users. The group decided to go with uWSGI instead of e.g gunicorn, because uWSGI is easier to get started with, allows for easier and more configuration and its speed.

### Python

The group chose to use Python as programming language for the server side of the web portal, because it is a one of the most common programming languages , thus Python meets the requirement for making the product easy to further develop for a new group. It is a simple programing language, and many know it in advance. Python is a programming language that integrates with many other programming languages like Java with Jython or C with CPython. Python also has a huge community and frameworks, such as Django for web devolpment.

### Django

Django was chosen as the main framework for writing the back end of the web portal. Django is a high-level framework for developing websites with a back end consisting of Python. All group members have experience with Python, and combined with the Django framework, this will allow for rapid development. Furthermore Django is a framework that takes care of a lot of the the backend specific programming, required by all websites. Such as login, database connection and routing. Since the product is a “proof of concept”, these features allows the group to concentrate on the application and rapid development.

### SQLite

SQLite was chosen as database type, and used as data store on the web portal. The web portal was developed as “proof of concept”, thus the portal does not need a full size database, where many client programs are sending data to the same database over a network as it would if the web portal was to be developed for production. The project to be developed only needed essential information, not raw table content and a database that would have many client programs with concurrent requests.

To illustrate what is possible, and to get the database configured fast, SQLite was chosen because it does not return generic SQL and raw table content. SQLite returns high-level and specific data that does only contain the essential information and suits the purpose of the web portal without excessive features. It is reported that SQLite is often faster than a client/server SQL database engine in this scenario.


