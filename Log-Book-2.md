# ASP.Net Web Applications

## Task 1 Razor Pages Movies (8 Marks)

Complete Step 1-3 of the ASP.NET Core Razor Pages Movies tutorial here:

[ASP.NET Core 5.0 Razor Pages Movies Tutorial](https://docs.microsoft.com/en-gb/aspnet/core/tutorials/razor-pages/?view=aspnetcore-5.0)     
[GitHub Classroom Repository Link](https://classroom.github.com/a/Q4VLQ4bn)

Provide suitable evidence in the form of screenshots that you have:

1. Successfully created a Razor Pages App
2. Added a model
3. Scaffolded the model 
4. Added your 3 favourite movies

Screenshot your code and working UI where appropriate

[https://github.com/KateTurton/RazorPagesMovies.git]
![](https://github.com/KateTurton/RazorPagesMovies/blob/master/Images/MoviesRazor1.png)

![](https://github.com/KateTurton/RazorPagesMovies/blob/master/Images/MoviesRazor2.png)

![](https://github.com/KateTurton/RazorPagesMovies/blob/master/Images/MoviesRazormodelandScafolding.png)
 
## Task 2 MVC Movies (8 Marks)

Complete Step 1-2 of the ASP.NET Core MVC Movies tutorial here:

[ASP.NET Core 5.0 MVC Movies Tutorial](https://docs.microsoft.com/en-gb/aspnet/core/tutorials/first-mvc-app/start-mvc?view=aspnetcore-5.0&tabs=visual-studio)     


Provide suitable evidence in the form of screenshots that you have:
1. Created an MVC App
2. Added and model
3. Scaffolded a model
4. Added your three favourite movies

Screenshot your code and working UI where appropriate

[https://github.com/BNU-550/asp-mvc-movies-KateTurton.git]
[MVC Movies repository](https://github.com/BNU-550/asp-mvc-movies-KateTurton)

![](https://github.com/BNU-550/asp-mvc-movies-KateTurton/blob/master/Images/MvcMovies1.png)

![](https://github.com/BNU-550/asp-mvc-movies-KateTurton/blob/master/Images/MvcMoviesModels.png)

![](https://github.com/BNU-550/asp-mvc-movies-KateTurton/blob/master/Images/MvcMoviesScaffolding.png)
[INSERT SCREENSHOTS HERE WHICH INCLUDE YOUR NAME]

## Task 3 Razor Pages Contoso (10 marks)

Complete Step 1 of the ASP.NET Core Razor Pages tutorial here:

ASP.NET Core 5.0 Razor Pages Contoso Tutorial 

Provide suitable evidence in the form of screenshots that you have:
5. Successfully setup the ASP.NET core web app
6. Configured a model
7. Scaffolded the model 
8. Initialised a database and seeded the database

Use test data where the first five student names are people you know.

Screenshot your code and working UI where appropriate

[https://github.com/BNU-550/asp-razor-contoso-KateTurton.git]
![](https://github.com/KateTurton/ContosoUniversity/blob/master/Images/ContosoModels%20-%20Copy.png)
![](https://github.com/KateTurton/ContosoUniversity/blob/master/Images/ContosoScaffolding%20-%20Copy.png)

## Task 4 MVC Contoso (10 marks)

Complete Step 1 of the ASP.NET Core MVC Contoso tutorial here:

ASP.NET Core 5.0 MVC Contoso Tutorial 

Provide suitable evidence in the form of screenshots that you have:
5. Successfully setup the ASP.NET core web app
6. Configured a model
7. Scaffolded the model 
8. Initialised a database and seeded the database 

Use test data where the first five student names are people you know.

Screenshot your code and working UI where appropriate

[INSERT A LINK TO YOUR GITHUB CODE HERE]
[INSERT SCREENSHOTS HERE WHICH INCLUDE YOUR NAME]

## Question 5 (1 mark)

Explain one benefit of using the Entity Framework (EF) approach instead of direct database querying?

**One benefit of using the EF approach compared to direct database querying is saving time and increasing a developer’s productivity. Instead of making direct queries to the database, the EF approach saves a lot of time by avoiding trivial and repetitive code. **

## Question 6 (6 marks)

Research the following concepts and explain in your own words what they are and how they differ from each other 
- Database First
- Model First
- Code First

(Reference: https://msdn.microsoft.com/en-us/library/ms178359.aspx#dbfmfcf)

**In Database First approach, the Database and the tables are created first. This is followed by creating an entity data Model using the database which was initially created. The benefits of this approach is that there is a graphical user interface, and it also provides a simpler approach to create the data model. **

**The Model First approach, enables a developers to first create relationships, entities and inheritance hierarchies using the Visual Designer in Visual Studio. The completion of this model can be used to generate entities, the context class and the database script from the initial model. **

**In the Code First approach, we are required to create entity classes with the properties defined within them. Once these classes are created, the Entity Framework will create the database and tables based on the classes. Ultimately the database is created from the code. If you wish to change anything in the database tables afterwards, you will need to make changes in the entity classes in the code file and run database again via the Package Manager Console.  (www.entityframeworktutorial.net n.d.)**

**Each approach begins from a different part of the same cycle. The Database First approach might be more appropriate for bigger projects, where as the Code First Approach might be more appropriate for smaller applications. If you are starting from the beginning and have no domain classes or an existing database, the Model First Approach would be a better option. (www.c-sharpcorner.com, n.d.)**


## Question 7 (2 mark): 

Which of the approaches in question 3 are we using in the ASP.NET Razor Pages tutorial (from Task 1)?

**ASP.NET Razor Pages tutorial is using the Code-First Approach, as we establish our entity classes, then the code is added into each class, (student, Enrolment and Course) once this was complete the database was generated. **