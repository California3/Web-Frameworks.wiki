## Say Hi
This page is about SpringMVC.

## What is SpringMVC
SpringMVC is a member of the Spring family. And Spring is a framework that combines the components that are popular in development now! It is used in the development layer based on MVC, similar to struts2 framework.


  
_**M**_    stands for ModelWhat is the model? Model is data, it is dao, bean
   
_**V**_    stands for ViewWhat is the view? Is the web page, JSP, used to display the data in the model
   
_**C**_    stands for controllerWhat is the controller? The role of the controller is to display different data (Model) on different views (View), Servlet plays such a role.


![](https://github.com/California3/Web-Frameworks/blob/master/001.png)


## SpringMVC workflow

User sends request
  
_**$**_Requests are handled by the core controller
  
**_$_**The core controller finds the mapper, and the mapper looks at the request path
  
_**$**_The core controller then finds the adapter and sees which classes implement the Controller interface or the corresponding bean objectConvert, format, etc. the brought data
  
_**$**_Find our controller Action and return a ModelAndView object after processing the business
  
Finally, use the view resolver to parse the ModelAndViewJump to the corresponding JSP / html page


## MVC design overview
In the early development of Java Web, the operations of the display layer, control layer, and data layer were all handed over to JSP or JavaBean for processing. We call it Model1:

![MVC design overview](https://github.com/California3/Web-Frameworks/blob/master/002.png)![](001.jpg)



## A question is about Why use SpringMVC?
I think this is a good question, every coin has two sides. So SpringMVC must have something which is very useful.
Below we make a comparison.
For these reasons, and now SpringMVC in the industry has gradually replaced Struts2 ... so we learn SpringMVC on the one hand can let us keep up with the industry's trend framework, on the one hand SpringMVC is really very easy to use!It can be said that what Struts2 can do, SpringMVC can also do ...






## Spring MVC architecture
In order to solve the programming of database transactions that have not been processed in the persistence layer, and in order to cater to the strong rise of NoSQL, Spring MVC provides a solution:The traditional model layer is split into a business layer (Service) and a data access layer (DAO, Data Access Object). Under the Service, you can operate the data access layer through Spring's declarative transactions, and the business layer also allows us to access NoSQL, which can meet the sudden use of NoSQL, which can greatly improve the performance of Internet systems.
  
Features:  
The structure is loose, almost all kinds of views can be used in Spring MVCLoosely coupled, separate modulesSeamless integration with Spring

![](https://github.com/California3/Web-Frameworks/blob/master/003..png)

## Core flow chart
This picture can clearly show the whole Framwork and how to work.

![](https://github.com/California3/Web-Frameworks/blob/master/004.png)
[Reprint, please indicate the source: This article address: http://elf8848.iteye.com/blog/875830](http://elf8848.iteye.com/blog/875830)






