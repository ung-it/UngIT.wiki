The following section will contain information about all tools used in this project, including tools for project management, communication, document sharing and product development.

Project Management and Communication
------------------------------------

### Slack

The group chose Slack as the main communication channel within the group. Slack allows members to create distinct threads, where discussions about different subjects can be discussed. This makes communication easier and organized, compared to other chat-applications like Facebook Messenger. Slack also provides great integration with GitHub, which kept all group members updated on changes in the GitHub repository.

### Email

The selected communication channel between the group, the group supervisor and the customer, was email. Email was chosen because it is easy to maintain; and sender and receiver have their own copies. Also the possibility to send attachments, categorise on subject and has unlimited amount of characters has been a motivation to use email. Both the customer and supervisor preferred email as their main channel to communicate with the group.

### Toggl

Toggl was chosen as the group’s time tracking tool. It makes it easy to track time, and specify what each group member had been working on. Toggl provides great visualization of time spent on different tasks, with different types of charts and diagrams. It is also open for the entire group, which means every group member can see what other members are working on. Toggl also uses tags so it is easy to divide group tasks. This allows for tracking progress and what type of tasks is most time consuming.

### Git

The group chose to use Git as their version control system. Git is an open source version control system, that allows teams to work on projects with speed and efficiency. Git makes it easy to manage project source code history and replaces Source Code Management (denoted as SCM) tools, because of cheap local branching, convenient staging areas, and multiple workflows.

### GitHub

GitHub is a hosting service for distributed revision- and version control systems. GitHub offers SCM functionality and access control, in addition to many more collaboration and project features. Such as wiki-pages, task management tools, and different types of repositories for your projects such as public and private. The groups decision to use Github was based on customer’s demand, that the project was to be open source and hosted on Github.

### Waffle.io

The group has chosen Waffle.io as the main task manager tool. The entire product backlog and all sprint backlogs, were managed through Waffle.io. Waffle.io has great integration with GitHub, and will automatically synchronize tasks with issues on GitHub. The opportunity to create burndown-charts in relation

### Google Drive

For document sharing, the group decided to use Google Drive . Google Drive has a great way to share documents and information between a group. It also allows the group members to write in the same document, and edit the same files in real time. That makes it easy for all members to collaborate. Google Drive was mainly chosen because of the easy collaboration opportunities, which other competitors like Dropbox or OneDrive does not support. Other features that Google Drive supports and offers is the integration with other applications and document types, such as docx, spreadsheets, powerpoints. These document types are essential in a product development, and therefore a natural choice for the group, as of having different file types in different locations were considered inconvenient.

### ShareLaTeX and LaTeX

ShareLatex is an online editor for writing text documents, which allows collaborative work in real time. Latex is a typesetting system, created for writing scientific and technical documents.

The group selected Latex and ShareLatex due to the fact that it is easy to construct and maintain the document, even when the document becomes large. Here Latex are a better choice than for example Google Docs. The group also chose Latex, because of the possibility to store back-ups in GitHub and Dropbox.

### Gantt Project

Gantt Project is a free desktop scheduling and management app, which provided the group a convenient approach to create a Gantt Diagram (see section ).

The group selected to utilise Gantt Project to create the Gantt Diagram because of the many features provided by the app; such as efficiently adding tasks and sub-tasks, set start and finish dates for each specific task. The app supplied the group with a visualisation of the project life cycle based on tasks and dates added.

### PyCharmIDE

PyCharm is a Integrated Development Environment for professional Python developers. The group chose to use PyCharm, because it helped produce code more effectively, and provided good error checking. The entire group also used the professional edition of PyCharm, providing additional support for web development and the Django framework, resulting in an IDE supporting the entire project.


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


