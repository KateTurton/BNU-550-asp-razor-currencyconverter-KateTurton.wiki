# ASP.NET Web Applications
Logbook 1 (Unit 2)


## Task 1 (4 marks)

Create a simple Razor Pages script which lets a user enter their name and email address into input fields, press a button, and then a message which displays their name should appear. See Unit 2 slides for the relevant walkthrough. 

Make sure that your form can only accept a valid email address, and displays a suitable error message if no name
is entered. 
     

![Email 1]![](https://github.com/KateTurton/BNU-550-asp-razor-currencyconverter-KateTurton/blob/master/Images/converter1.png)


## Task 2 (4 marks)

Implement a simple currency convertor script using Razor Pages.  You may hard-code the exchange rate into the script. 

*https://github.com/KateTurton/BNU-550-asp-razor-currencyconverter-KateTurton/tree/master/RazorcurrenceyConvertor*

Kate Turton

## Question 3 (2 markS)

Explain the difference between client-side code and server-side code.

**Client-side code and server-side is also known as front-end and back-end. The client-side of a website relates to the web browser, whilst the server-side stores the source code. In web application, the client is a web browser such as the internet explorer, google chrome and firefox. The server is a web application at a remote location that processes the web request and send pages to the client. Although web applications contain code which is processed on the client's browser or the web server, web applications**
**The client-side code refers to the web browser, and the server-side refers to where the data and source code is located. This is also known as front-end(client-side) and back-end(server-side).  **
**The client-side code is executed on the browser which involves languages such as JavaScript and HTML. The client-side script itself can be viewed by a user if they choose to view the source code of the page. **
**The server-side code is executed on the web server, where data storage occurs. The common server-side languages used are Python, Ruby, PHP and Java. **


## Question 4 (2 marks)
What is the purpose of a database in a web application?

**In a web application, the sole purpose of a database is to store information and display updated information. This updated information can be feedback or feedforward (from the client submitting information, or when the host updates information). **


## Question 5 (4 marks)
Discuss the differences and similarities between ASP.NET Web Forms and ASP.NET Core Razor pages and explain why Razor Pages is more appropriate for modern web application development compared to Web Forms (Include at least 2 references and write at least 200 words)

**The key difference between Razor Pages and Web Forms is that the model and controller code is included within the Razor Page itself. With Razor Page you will see that the view and the code in general is organised and nested. Each page is also self-contained, so in essence Razor Page has a better sense of simplicity. This quality adheres to the Single-Responsibility Principle, which states any class/function/module should have responsibility over one part of the programs functionality.  In today’s modern web application development, how technology is growing, demands from businesses are becoming more complex in terms of what they want in an application, it makes it easier to use Razor Page due to its ability to scale easily.**

**Another difference between Web Forms and Razor Page is that on every Razor Page there is a controller (code-behind), and you are routing requests directly to the Pages instead of to a set of decoupled controllers. (reddit, n.d.)**

**Furthermore, Razor Page has more simplicity as the Page Model serves as your controller, actions, and ViewModel. This makes things less complicated and increases efficiency. In general, Razor Pages has a better folder structure which makes it easier to scale.**

**Razor Pages supports TDD( Test Driven Development) whereas Web Forms do not . This is another reason why Razor Pages are more appropriate for modern web app development. Testing is a key part of any application life cycle, and having it already there within Razor Pages makes it a lot more simpler and efficient. **

**Another huge issue for modern web application development is security. Many big companies such as Google and Facebook have become victim to cross-site scripting attacks. In today’s society, the increasing number of data centres and data storage in general, has created a need for greater security. Razor Pages prevents cross-site scripting attacks by encoding any user-supplied data before they are displayed. **

**Another difference is the use of different syntax. In ASP.NET Web Forms you are required to start writing code with “<%” and finish your code with “%>” compared to Razor Pages, you begin to write code with “@” and the next time when you are writing  a server tag (beginning with “<”) the system figures out that you are finished with server code. (Stackify,2017)**


[INSERT ANSWER HERE]

