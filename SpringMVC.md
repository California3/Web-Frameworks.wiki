## Say Hi
This page is about SpringMVC.


## What is SpringMVC
  
SpringMVC is a member of the Spring family. And Spring is a framework that combines the components that are popular in development now! It is used in the development layer based on MVC, similar to struts2 framework.



## Standard MVC model overview
  
MVC model: It is an architectural model, which does not introduce new functions itself, but only helps us to organize the developed structure more reasonably, so as to separate the presentation from the model, process control logic, business logic invocation and presentation logic.

  
_**M**_    stands for ModelWhat is the model? Model is data, it is dao, bean
   
_**V**_    stands for ViewWhat is the view? Is the web page, JSP, used to display the data in the model
   
_**C**_    stands for controllerWhat is the controller? The role of the controller is to display different data (Model) on different views (View), Servlet plays such a role.

![](https://github.com/California3/Web-Frameworks/blob/master/001.png)



## Development History of Web  
A JavaEE web component technology is a web component executed on the server side, used to receive and process web user requests, and finally generate a response to the user dynamically. But each request only generates one thread (and there is a thread pool), lightweight. And can use many JavaEE technologies (such as JDBC, etc.). The essence is to output html stream in java code. But the presentation logic, control logic, and business logic are mixed.(Here we simply describe the core process)

![](https://github.com/California3/Web-Frameworks/blob/master/006.png)

## SpringMVC workflow

User sends request
  
_**$**_  Requests are handled by the core controller
  
**_$_**  The core controller finds the mapper, and the mapper looks at the request path
  
_**$**_  The core controller then finds the adapter and sees which classes implement the Controller interface or the corresponding bean objectConvert, format, etc. the brought data
  
_**$**_  Find our controller Action and return a ModelAndView object after processing the business
  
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

## Spring MVC core component 
  
1.dispatcher servlet: front-end controller, core role: receive request, response results, equivalent to forwarder, central processor, reducing the coupling between components. The user sends the request to dispatcherservlet, which is the center of the whole process control. The dispatcherservlet calls other components to process the user request and distributes it to the specific corresponding controller, so as to obtain the required business data model, which is then passed to view through dispatcherservlet to complete the page presentation; the existence of dispatcherservlet reduces the coupling between components 。   

2. Handlermapping: processor mapper function: find the corresponding handler according to the request URL, help dispatcherservlet find the corresponding controllerhandlermapping, which is responsible for finding the handler or processor according to the user request. Spring MVC provides a variety of different mappers to implement different mapping methods, such as: configuration file method, implementation interface method, annotation method, etc.   

3. Handlerinterceptor: the handlerinterceptor before and after the execution of the handler handlerinterceptor is an interface, which contains three methods: prehandle, posthandle and aftercompletion, which are executed before, during and after the execution of the handler.    

4. Handlerexecutionchain: handlermapping the execution chain returned to the dispatcherservlet handlermapping is returned to the dispatcherservlet There are not only handlers, but also handlerinterceptorprehandle - > controllermethod - > posthandle - > aftercompletion. How is this chain implemented? The reflection mechanism of Java is used: reflection   
  
5. handleradapter: processor adapter function: adapts various controllers to the handler that can be used by dispatcherservlet, executes the handler through specific rules (the rules required by handleradapter), and executes the handler through handleradapter. This is the application of adapter mode, and more types can be implemented through extension adapter To execute.   

6. Handler: processor (need to be developed by engineers). Note: when writing a handler, you need to do what the handleradapter requires, so that the handleradapter can correctly execute. The handlerhandler is the background controller following the dispatcherservlet front-end controller, and processes user requests under the control of the dispatcherservlet. The handler involves business requirements, so engineers need to focus on users Requirements are developed, and finally business data is returned. 
  
7. Modelandview: a representation of model in spring MVC. There are models and maps in spring MVC, but spring MVC will convert them into modelandview. Both models and maps are the concrete representation of modelandview. 
  
8. Viewresolver: View resolver function: perform view resolution, and resolve them into real viewviewres according to the logical view name The resolver is responsible for generating view view from the processing results. The viewresolver first resolves the processing results into specific page address according to the logical view name, then renders the view, and displays the processing results to the user through the page. Spring MVC provides many types of view views, including jstlview, freemarkerview, pdfview, JSP, HTML, etc. 
  
9. View: view (requires engineers to develop JSP and HTML) view is an interface, and implementation classes support different types (JSP, HTML, FreeMarker, PDF, etc.)

![](https://github.com/California3/Web-Frameworks/blob/master/005.png)


