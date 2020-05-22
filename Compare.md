## Our Choice
Django.

## Our Reasons

* Django is in itself a highly customizable web framework. The database, template framework and ORM can all be swapped out. However, if you are looking to build a quick prototype fast and easy, SpringMVC isn't going to help much. It's very large and quite hard to grasp if you are just beginning with it. 

* Django's philosophy of batteries included means that experienced developers won't have to plan too much ahead on what kind of application infrastructure they need and instead just start developing web applications quickly. However, when using SpringMVC, updating and code maintenance can be a grueling task if you are a beginner.

* Using Django, just a few lines of code can instruct Django to create all the tables and fields required in your database automatically. Schemas are managed with "migrations", that are also created automatically, and can be rolled out from your development box and implemented on production systems with just a single command.

* SpringMVC is convoluted and XML-ridden. Deploying things on the JVM has always been a pain in the nipple and nothing has changed much since the 90s. All things Java-related are wordy, verbose, and a waste of developer time.

* Django's philosophy of batteries included means that experienced developers won't have to plan too much ahead on what kind of application infrastructure they need and instead just start developing web applications quickly. 

* Django has a powerful database access component. Django's Model layer comes with a database ORM component, so that developers can operate the database without learning the SQL language.

* Django comes with its own platform management system admin: only a few lines of configuration and code are needed to achieve a complete background data management control and the platform Django debug information is exhaustive, it is easy to find out where the code is wrong.

* Django has many powerful plugins which are good with  UI development. While the SpringMVC is actually very good and with a very complete and rich feature set to develop and maintain code on the server side, it still doesn't provide any rich framework for building good user interfaces. 

* Django has a great authentication and authorization system. It's easy to use and powerful. If using SpringMVC, it will be really complex and bloated.

* Django has the advantages of perfect functions and complete elements: it comes with a large number of commonly used tools and frameworks (such as paging, auth, permission management) and is suitable for rapid development of enterprise websites.

* Perfect Documents: After more than ten years of development and improvement, Django has a wide range of practical cases and perfect online documents. Developers can search online documents for solutions when encountering problems.

* Powerful database access component: Django's Model layer has its own database ORM component, which enables developers to operate the database without learning SQL language. 

* DJango's Advanced App Design Concept: App is pluggable and is a rare thought. No need, it can be deleted directly and has little influence on the whole system.

* Bring your own platform management system admin: Only a few simple lines of configuration and code are needed to realize a complete background data management and control platform.

* Django debug has detailed information: it is easy to find out where the code error is.


## coding experience
* In terms of program structure, the relative definition of Java can be their own constraints and configuration, and can completely according to our own company's structure and habits to write. Django is also relatively similar, for static directory through the system's OS, path and setting configuration can specify the corresponding directory as a static directory or file upload directory and similar functions. 

* In terms of system function planning, the working directory generated through Django will provide basic programs, including the initial wsgi, setting, url and other basic project files. In addition, Django manager startapp will generate the corresponding app directory structure in the same directory. Generally speaking, the file structure is generally fixed. 

* It is worth mentioning that Python's TAB spacing habit makes the code clear at a glance, which improves the readability of the code.

* Development processes and templates: Django can generate module code by command, while Java can’t. Some common ListView, DetailView, and TemplateView are also encapsulated in the development of Django to reduce the amount of code being developed. After generating the module code, Django can register with admin.py in app via @through the definition of the built-in Model layer to enter the background management of the system. The web interface can manage data without any development. This, I believe, is one of the most powerful and maligned aspects of Django. The advantage is that the model can be injected into the management platform without any code development. The disadvantage is that the management platform is very rigid and difficult to modify, such as modifying the template style in the background and adding some common processing to template variables (such as replacing {{temp}} from 1 to "male", which requires writing code to achieve). You can't use Python's functionality in a template because you need to conform to the template's Api syntax.

* Related plugins and so on: Java's strength is in the system architecture such as workflow module, system permission module, data cache, sharding, microservices and other architecture levels. However Django is more approachable for everyday business code development, so it is more advantageous for developing mid-to-low scale systems.