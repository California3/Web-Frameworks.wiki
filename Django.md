## Say Hi
This page is about Django.

## Origin And Development

Django is an open-source Web development framework written in Python language and designed according to MVC. It was written by a network development team in Lawrence City, Kansas State. It was born in the fall of 2003, when Adrian holovaty and Simon Willison, programmers of the Lawrence journal world newspaper, began programming in Python.

At that time, their world online team produced and maintained several local news sites, and gradually developed in a fast-paced development environment unique to the press.

These sites include ljworld.com, lawrence.com and kusports.com. The management requires that the whole program can be established quickly within the planned time. Therefore, Adrian and Simon have developed a time-saving network program development framework, which is the only way to complete the program before the deadline.

In the summer of 2005, when the framework was developed, it had been used to build many world online sites. At that time, Jacob Kaplan moss in the world online group decided to release the framework as an open source software.

In the next few years, Django is a perfect open source project with tens of thousands of users and contributors and widely spread in the world.

The original world online developers (Adrian and Jacob) still master Django, but the development direction of Django is more affected by the community team.

Django was born in the environment of news websites, so it provides many features (such as management background), which are very suitable for content websites, such as amazon.com, craigslist.org and washingtonpost.com, which provide dynamic, database driven information.

(although Django is good at dynamic content management system, it doesn't mean that Django's main purpose is to create websites for dynamic content. There is a difference between being particularly efficient in some areas and being inefficient in others, and Django is equally efficient in others.)

Django's origins have shaped the culture of its open source community. Because Django comes from real world code, not from a scientific research project or commercial product, it mainly focuses on solving problems encountered in web development and problems often encountered by Django developers.

In this way, Django makes progress every day on the basis of the existing. The developers of the framework are very interested in making developers save time, write programs that are easier to maintain, and ensure the efficiency of program operation.

Developers are motivated by their goals: save time and work happily.

## Application

### Basic Infomation
Django mainly serves for Web development, so Django's future is closely related to the future development trend of Web development. Django, a traditional framework based on MVC development pattern, is very suitable for developing traditional websites based on PC, because it includes both back-end development (logic layer, database layer) and front-end development (such as template language, style). PC-based websites and responsive mobile websites will not disAPPear, but their importance will gradually decrease with the popularity of mobile app and small programs. Even for the development of traditional websites, Django has some advantages only in the background development. In the front end, it is still necessary to use popular JS frameworks such as Vue.js to develop excellent websites with strong interactivity and in line with future aesthetic trends.

The Django framework was originally mainly used to develop websites, but with the development of mobile Internet, Python and Django are increasingly used in the background development languages of various mobile APP. There is usually only one background for modern Web APPlication web app, and then the clients are various (iOS, android, browser), and the development language of the clients is probably different from that of the background. At this time, we need the background to provide a standard data exchange format (JSON or XML) that can cross platforms and languages for front-end and back-end communication. This is the Web API (Network Interface). With the maturity of django-rest-framework, it becomes very easy to use Django as the background to provide REST-compliant Web API(json format data) to interact with different clients (iOS, android). The more popular development mode in recent years and the next few years is definitely separation of front and back ends. Modern Web APPlications such as web app or large websites are usually a backstage and then correspond to various clients (iOS, android, browser). Since the development language of the client is often different from that of the background, the background is required to provide a standard resource or data (such as Json format) that can cross platforms and languages for communication between the front and back ends. This is the role of Web API (Web Application Interface). Django itself cannot develop a Web API conforming to REST specifications, but with the help of django-rest-framework (DRF), it can quickly develop a Web API of excellent specifications. Therefore, we would like to thank DRF here, because it has a wider application prospect for Django and reduces the risk of being eliminated. Python is the soil Django lives on. At present, Python is still very hot in various fields of Web development, scientific computing and artificial intelligence. From this point of view, Django should have no crisis in the next five years.

### Examples

Due to Django's unique advantages, there are many popular websites built using Python on the Django framework. The following are some major sites built entirely or partially on Django.

#### Disqus 

![79184-5v4lc0trqga.png](https://www.6zgm.com/usr/uploads/2020/05/3789890040.png)

It is one of the world's most popular hosting websites for blog comments. Disqus allows easy integration with most popular CMS (content management systems), such as WordPress. Django has more than 50 million users and can meet the needs of site owners to contact the community.

#### Onion 

![91288-e6hm6hpkbra.png](https://www.6zgm.com/usr/uploads/2020/05/1429815546.png)

Onion website provides an online place for their satirical newspaper and Django provides a framework for it.

#### Bitbucket 

![65416-gi9gar8rbd9.png](https://www.6zgm.com/usr/uploads/2020/05/1632863223.png)

Bitbucket is like GitHub, a version control repository hosting service. The only difference between Bitbucket and GitHub is that Bitbucket hosts the Mercurial repository while GitHub hosts the git repository. As millions of users are associated with BITBUCK, all services provided by BITBUCK (such as creating repositories, pushing code, adding collaborators, submitting, pulling requests, etc.) must be stable. Django runs the bitbucket website.

#### Instagram

![25041-g0e9kuhoy4v.png](https://www.6zgm.com/usr/uploads/2020/05/2749237800.png)

Instagram is a social networking application specially created for those who like to share photos and videos with all their friends. At present, Instagram has many celebrities to keep in touch with fans. The Django framework is also running Instagram.

#### Mozilla's help page

![43518-z1jgrjkzl8j.png](https://www.6zgm.com/usr/uploads/2020/05/3976634205.png)

Mozilla browser is the second most widely used browser in the world after Google Chrome. Now Mozilla's help page is built using the Django framework.

#### Pinterest

![22471-xbggvnwpboc.png](https://www.6zgm.com/usr/uploads/2020/05/224573907.png)

Millions of users around the world have discovered their new ideas and inspiration from Pinterest. Pinterest is using the Django framework (modified according to its requirements) to run it.

#### NASA's official website

![84599-q8crck6vo3j.png](https://www.6zgm.com/usr/uploads/2020/05/2600706726.png)

NASA's official website is a place where thousands of users visit and view news, images, videos and podcasts provided by premiere agencies. Django has developed specific parts of NASA's official website.

#### Washington Post website

![97058-lz03wfxaweo.png](https://www.6zgm.com/usr/uploads/2020/05/1772046197.png)

If there is only one influential newspaper in the world, it must be the Washington Post. The Washington Post website is a popular online news source accompanying their daily newspapers. The Django Web framework can easily handle its large number of views and traffic.

#### Reddit 

![96178-2vneap51ph8.png](https://www.6zgm.com/usr/uploads/2020/05/2025552160.png)

The popular Reddit website has launched an online anonymous gift exchange and gathering platform called Reddit Gifts. The website connects users from all over the world and promotes gift exchange between them. Django Web framework enhances its functions.

#### Prezi 

![11984-v0l37mn33l.png](https://www.6zgm.com/usr/uploads/2020/05/799967662.png)

Prezi is a cloud-based alternative to Microsoft PowerPoint based on Django framework. The site provides a virtual canvas that can be manipulated and zoomed in and out. This provides an entire view of the presentation, not a single slide.



## Design Philosophies

### Overall
##### Loose coupling
A fundamental goal of Django’s stack is loose coupling and tight cohesion. The various layers of the framework shouldn’t “know” about each other unless absolutely necessary.

For example, the template system knows nothing about Web requests, the database layer knows nothing about data display and the view system doesn’t care which template system a programmer uses.

Although Django comes with a full stack for convenience, the pieces of the stack are independent of another wherever possible.

##### Less code
Django apps should use as little code as possible; they should lack boilerplate. Django should take full advantage of Python’s dynamic capabilities, such as introspection.

##### Quick development
The point of a Web framework in the 21st century is to make the tedious aspects of Web development fast. Django should allow for incredibly quick Web development.

##### Don’t repeat yourself (DRY)
Every distinct concept and/or piece of data should live in one, and only one, place. Redundancy is bad. Normalization is good.

The framework, within reason, should deduce as much as possible from as little as possible.

##### Explicit is better than implicit
This is a core Python principle listed in PEP 20, and it means Django shouldn’t do too much “magic.” Magic shouldn’t happen unless there’s a really good reason for it. Magic is worth using only if it creates a huge convenience unattainable in other ways, and it isn’t implemented in a way that confuses developers who are trying to learn how to use the feature.

##### Consistency
The framework should be consistent at all levels. Consistency applies to everything from low-level (the Python coding style used) to high-level (the “experience” of using Django).

### Models
##### Explicit is better than implicit
Fields shouldn’t assume certain behaviors based solely on the name of the field. This requires too much knowledge of the system and is prone to errors. Instead, behaviors should be based on keyword arguments and, in some cases, on the type of the field.

##### Include all relevant domain logic
Models should encapsulate every aspect of an “object,” following Martin Fowler’s Active Record design pattern.

This is why both the data represented by a model and information about it (its human-readable name, options like default ordering, etc.) are defined in the model class; all the information needed to understand a given model should be stored in the model.

## Architecture

Django follows a MVC- MVT architecture.

### MVC

MVC stands for *Model View Controller*. It is used for developing the web publications, where we break the code into various segments. Here we have 3 segments, model view and a controller.

![mvc - Django Tutorial - Edureka](https://d1jnx9ba8s6j9r.cloudfront.net/blog/wp-content/uploads/2017/08/mvc-django-tutorial-Edureka-300x200.png)

Model --  Model is used for storing and maintaining your data. It is the backend where your database is defined.

Views -- In Django templates, views are in html. View is all about the presentation and it is not at all aware of the backend. Whatever the user is seeing, it is referred to a view.

Controller -- Controller is a business logic which will interact with the model and the view.

#### Django's MVC based design

The core components of the Django framework are:
1. Object relational mapping used to create the model;

ORM (object-relational mapping) : define your data model as a Python class. ORM connects the model to a relational database, and you get a database API that is very easy to use. You can also use raw SQL statements in Django.

2. Design a better management interface for end users;

Automated management interface: you don't have to spend a lot of work creating people management and updating content. Django comes with an ADMIN site, similar to a content management system.

3. URL design;

URL dispatch: using regular expressions to match urls, you can design arbitrary urls without the framework's specific constraints. Be as flexible as you like.

4. Designer friendly template language;

Template system: use Django's powerful and extensible template language to separate design, content, and Python code. And it's inheritable.

5. Caching system.

Cache system: can be hung in memory buffer or other framework to achieve super buffer - achieve the granularity you need.
Session, user login and permission check, rapid development of user session function.

6. Other

Form processing: you can easily generate a variety of form models to achieve form validation. You can easily generate the corresponding form from the model instance you define.

Internationalization: the built-in internationalization system facilitates the development of multi-language websites.


### MVT

MVT stands for *Model View Template*. In MVT, there is a predefined template for user interface. With template, you will be having only one file that prints hello along with the variable name. Now this variable will be substituted in that particular template using some jinja logic. That's the magic of template, you don't need to rewrite the code again and again!

![Architecture - Django Tutorial - Edureka](https://d1jnx9ba8s6j9r.cloudfront.net/blog/wp-content/uploads/2017/08/Architecture-Django-Tutorial-Edureka-1.png)

In the above image, template is your front end which will interact with the view and the model will be used as a backend. Then view will access both the model and the templates and maps it to a url. After that, Django plays the role of controller and serves it to the user.

In Django, the part of the controller that accepts user input is handled by the framework itself, so Django focuses more on models, templates, and Views, known as the MTV pattern. Their respective responsibilities are as follows:

| Hierarchical                                                                                                   | responsibility                                                                                                                                               |
|----------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|
| The Model, or data access layer                                                                                | handles all transactions related to the data: how it is accessed, how it is validated, what behaviors are included, and the relationships between the data\. |
| Templates, or presentation layers                                                                              | handle performance\-related decisions about how to display in a page or other type of document\.                                                             |
| View, the logic that allows the business logic layer to access the model and retrieve the appropriate template | Bridge between model and template\.                                                                                                                          |


## Experience

Along with the rising of Python, Django has become popular too. Thanks to some superficial development experience, I would like to share my superficial views on some common problems in development by Django.

### Structure

the relative definition of Java can be their own constraints and configuration, can completely according to their own company's structure and habits to write, so there is no such thing as flexibility. Django is also relatively similar, for static directory through the system's OS, path and setting configuration can specify the corresponding directory as a static directory or file upload directory and similar functions. In terms of system function planning, the working directory generated through Django will provide basic programs, including the initial **wsgi, setting, url and other basic project files**. In addition, Django manager startapp will generate the corresponding app directory structure in the same directory. Generally speaking, the file structure is generally fixed. It is worth mentioning that Python's **TAB spacing habit** makes the code clear at a glance, which improves the readability of the code.

![Experience](https://www.6zgm.com/usr/uploads/2020/05/636088940.png)

### Common development scenarios

Django can build projects from scaffolding, build modules, create databases from models, and **create database migration tasks**.

### Development processes and templates

Django can generate module code by command, while Java can’t. Some common ListView, DetailView, and TemplateView are also encapsulated in the development of Django to reduce the amount of code being developed. After generating the module code, Django can register with admin.py in app via @through the definition of the built-in Model layer to enter the background management of the system. The web interface can manage data without any development. This, I believe, is one of the most powerful and maligned aspects of Django. The advantage is that the model can be injected into the management platform without any code development. Only need to configure the fields of the model to achieve the CURD of the model, List page filter search. 

The disadvantage is that the management platform is very rigid and difficult to modify, such as modifying the template style in the background and adding some common processing to template variables (such as replacing {{temp}} from 1 to "male", which requires writing code to achieve). You can't use Python's functionality in a template; you need to **conform to the template's Api syntax**.

### Related plugins and so on

Java's strength is in the system architecture, such as: workflow module, system permission module, data cache, sharding, microservices and other architecture levels. As a result, Django is more approachable for everyday business code development, and it is more advantageous for developing **mid-to-low scale systems**.
