# ASP.Net Software Tools

## Question 1 (12 marks) – Explain Git
1. What is it?

**Git is software which allows a user to perform version control and enables the developer greater control to keep track of the changes that has occur to the code base. This control is useful to avoid accidental deletion of codes using git to retrieve any deleted code. Another usefulness of the Git software is that it supports and encourages collaborative coordination of working among programmers developing source codes during software development. (Elder, 2016)**

2. What is commit, push and pull

**Git Commit records all the changes in the repository and will be used to make a connection with the local repository. Whilst Git Push updates all the committed changes and makes sure that the programmer can transfer files to the remote depository where it can be accessed by the other developers. Ultimately the difference is, Git Commit records all changes but only store this meta data in the local repository rather than the remote repository.  (experience et al., n.d.)**


3. What is clone

**The term clone means to replicate the exact copy from an ancestor in order to create an identical copy. A repository can be cloned from Github to a local computer making it easier to fix and merge conflicts, add and remove files, and push larger commits. Cloning a repository pulls down a full copy of all the repository data that was stored in Github at that point and time, including all versions of every file and folder for the project. This provides the ability to work with the whole repository more freely without the limitations of which files can be worked on. Developers can work on feature files and make changes safely without affecting the original files, then they can later use git push to share their branch with the remote repository, open a pull request to compare the changes with collaborators, test and deploy as required from the branch and merge into the master branch.**

4. What is branching

**Branch in Git is likened to the branch of a tree which provides the developer a way to keep developing and coding a new feature or modification to the software without affecting the main part of the project. Branches can also be described as creating another line of development in a project. The primary or default branch in Git is known as the master branch, similar to the trunk of a tree this is created once the repository is created. Branch in Git is lightweight in terms of the data they carry. In some version control control like the SVN, Once a branch is created, the whole main code from the branch is copied to the newly created branch, however in Git, the code is separated only from the point of creation of the branch which can then be used to start development. Branches provides the freedom to independently work on different modules and merge them once finished.**

5. What is a pull request

**Pull requests is a information sent by the developer to the remote server, including others working to maintain it that there are some updated commits that needs to be looked over and integrated with the remote repository. Once accepted, the remote repo will run git pull against the developers local repository supporting integration. Pull request is considered as the backbone of an open source collaborative service because it allows developers to contribute useful codes to a project. This feature is usually found on on the menu bar of repository, which shows a list of open and closed requests that can be filtered through, allowing developers top view comments made by the requester as well as the associated commits.** 

6. What is an Issue

**Issues allows a developer to track their work on GitHub. When an issue is mentioned in another issue or pull request, the timeline reflects the cross-reference so that work can be tracked of related work. Issues can also be used as a way to indicate that work is in progress as the developer is able to issue a pull request, once the the pull request merges, the linked issue automatically closes**

## Question 2 (2 marks) – Explain what code “minification” is and why it is useful. 

**Code minification is the process of removing all unnecessary and redundant characters from the source code and making the code as concise as possible without compromising functionality. This is an efficient tool because if the programmer reduces the amount of code, this will result in reduced load times, bandwidth usage on websites and an overall improvement with site speed and accessibility. (Learning Center, 2019) **


## Question 3 (4 marks) – Explain what Bootstrap is 
Why it is useful for building web interface layouts. How many columns is the bootstrap grid system based on?

**Bootstrap is a popular front-end framework which is essentially used for faster and easier web development. This is a  twelve column based grid systems of giant collection of reusable code which is written in HTML, CSS and JavaScript it saves the user a lot of time from writing certain code. The templates supports the user to add a variety of features such as buttons, tables, forms and navigation. This allows the user to easily create and design web projects. (Careerfoundry.com, 2016)**



## Question 4 (2 mark) – User Sign Up and Login
Explain why it would not be advantageous to build your own user registration and login system from scratch within ASP.net. What system already exists for this type of functionality?

**It would not be advantageous as it would first consume time and energy. It would also be prone to errors and issues. It is time-consuming as you will be setting up persistent storage for user information and keeping an eye out for potential security flaws. The system that already exists for this type of functionality is ASP.Net Core Identity which allow you to add a login and register razor page. You have to enable authentication to have this functionality included in your database.(www.c-sharpcorner.com, n.d.)**

## Question 5 (2 marks) – What does the question mark (?) in the following method declaration mean?

```java
{
    public ActionResult Details(int? id)
}
```

**The question mark in this method declaration means that the result will be called as an integer but also can be given a value of null(nothing). **

## Question 6 (8 marks) – demonstrate your understanding of MVC

a) Explain the different roles of Models, Views, and Controllers in the MVC paradigm. 

**Models- this component deals with all of the data-related logic of the application. This can be to represent data being transferred between View and Controller components. **

**Views- This component deals with the UI logic of the application. The UI is normally created from the Model data. **

**Controllers- this component behaves as an interface between the Model and View components. It handles query string values and passes these to the Model component. E.g. a customer controller would handle all interactions and inputs from the Customer View and update the database using the Customer Model.**


b) Where should your business logic predominantly reside (Models, Views, or Controllers)?

**The business logic predominantly resides in the Models component. **

c) Can you use C# code in your Views? (yes/no – and then explain)

**Yes, you can use C# code in your Views, as the view component handles the app’s data presentation and user interaction. A View is essentially an HTML template with embedded Razor Mark-up. Razor-based view templates have a “.cshtml” file extension which allows for HTML output using C#. (Rick-Anderson, n.d.)**

d) Explain the MVVM design pattern used by Razor Pages

**Model,View ViewModel (MVVM) is applied to applications where the presentation and model share the same layer. A main feature is that the view is updated automatically to reflect changes to the underlying model. This process is usually controlled by two way binding and implementation of the Observer pattern. In a server-side web application, the model resides on the server and the view is on the client. Additional layer needs to be implemented to achieve the observer pattern such as the distributed architecture.**

