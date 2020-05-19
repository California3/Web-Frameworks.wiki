## Say Hi
This page is about SpringMVC.

## What is SpringMVC
SpringMVC is a member of the Spring family. And Spring is a framework that combines the components that are popular in development now! It is used in the development layer based on MVC, similar to struts2 framework.

![](001.jpg)

## A question is about Why use SpringMVC?
I think this is a good question, every coin has two sides. So SpringMVC must have something which is very useful.
Below we make a comparison.
For these reasons, and now SpringMVC in the industry has gradually replaced Struts2 ... so we learn SpringMVC on the one hand can let us keep up with the industry's trend framework, on the one hand SpringMVC is really very easy to use!It can be said that what Struts2 can do, SpringMVC can also do ...


## SpringMVC workflow

User sends request
Requests are handled by the core controller
The core controller finds the mapper, and the mapper looks at the request path
The core controller then finds the adapter and sees which classes implement the Controller interface or the corresponding bean objectConvert, format, etc. the brought data
Find our controller Action and return a ModelAndView object after processing the business
Finally, use the view resolver to parse the ModelAndViewJump to the corresponding JSP / html page


