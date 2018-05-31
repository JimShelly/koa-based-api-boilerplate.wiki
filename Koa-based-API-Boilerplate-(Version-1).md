The purpose of this project is:
1.  To build my competence up in node.js backend development
2.  Learn best practices for node.js development 
3.  Learn Typescript
4.  Learn Koa 
5.  Learn Knex 
6.  Learn Objection
7.  Apply the MVC pattern to the backend development
8.  Learn the proper techniques of git branches and merging

A little about me.  I have been a developer for over 30 years.  I started development in qbasic on a Radio Shack Tandy TRS80.  My first application was a book database that I saved to a cassette.  In 1984, while in the 7th grade, I was a member of the first computer users group in the small town of Cushing, Ok.  We learned on an IBM PC Junior.  In my Junior and Senior years of high school I took typing courses using an IBM Selectric and then Wordstart on a computer.  I took a business machines course in 1987 at Oklahoma State University.  There I learned DOS, what ASCII was, how to format hard-drives, use the word processor (I forget what it was). In 1989 I moved to Spokane, WA and started college.  There I took some more basic computer courses.  I enrolled in the CIS (Computer Information Systems) associates program at Spokane Falls Community college where I learned PASCAL before they discontinued the program.  I then changed my major to Accounting.  While in my Accounting program I was required to take an introduction to Lotus 123 course.  The instructor talked me into taking her Business Software Applications certification.  There I learned Lotus 123 programming, DBase III+, Harvard Graphics, and Wordperfect.  I got on the work-study program for financial aid and became a tutor in the computer lab.  When I wasn't in class I was in the computer lab.  I tutored students on PC's, Apple II's, and Unix machines.  

I got a job as a computer operator for a subsidiary of Olivetti.  I learned basic COBOL, how to schedule jobs, etc.  I then started at a bank where I became a network operator.  I installed and configured OS/2 Lan Manager, configured token ring networks, did basic mainframe computing, and set up Windows 3.1 workstations and configured them for the network.  

In 1997 I moved to Boston, MA.  I got a job as a helpdesk support analyst.  I spent a year there and left and started a job as a network support specialist for a startup company.  When their web developer left I took over that role and started writing classic ASP applications.  I changed startups and became a javascript/ASP developer for another startup.  

In 2000, when Microsoft announced their .Net framework, I got a beta copy of that and began programming in .Net.  

In 2002 I left Boston and moved back to Oklahoma getting a job with the Cherokee Nation Tribal Government as a lead developer to convert their classic ASP applications to .Net, using VB.Net.  

In 2007 I left the Cherokee Nation and started working at ConocoPhillips as a .Net developer, in C#.  In 2012 when ConocoPhillips split into two companies I went to work for Phillips 66 (the new company).  

I left Phillips 66 in 2015 and started working for Verizon as a Senior Software Engineer.  Here was my opportunity to get out of the Microsoft technologies and into other platforms.  We were a new group and had no infrastructure set up.  Through online learning, company networking, and my own initiatives I learned CloudFoundry and AWS in order to give us a platform for software development.  I chose Nodejs because at the time ASPCore was not even at version 1 yet and was not supported by our CloudFoundry environment.  

And that brings us up to today on my career.  I'm enjoying getting back into javascript development.  Some may say I'm not a true javascript developer since I have opted to use TypeScript, and I'd agree with them.  Programming in C# for so long I've come to appreciate typed coding.  I've done unstructured programming with Classic ASP and javascript reminds me too much of that.  

So why did I choose Typescript?  Mainly because I "get it".  I get creating classes, interfaces, type safety.   I believe that future version of ECMAScript will support all this natively.  More importantly, that browsers will support these features natively.  And if not, I understand transpile, kind of.  If you're like me and new to Typescript I recommend reading the [documention](http://www.typescriptlang.org). 

Why did I choose Koa?  I like the fact it is written by the same team that wrote Express.  I like it's modularity.  I like the middleware feature of it.  If you're new to Koa I recommend going to their [website](https://koajs.com/).

Why did I choose Knex?  I'm a relational database person. I've played with MongoDB and other SQLLess databases, but I always revert back to relational databases.  Knex + Objection gives me the "Entity Framework" feel that I am familiar with.  I know I said I'm excited about the opportunity of getting away from Microsoft technologies, but I still believe abstracting the database calls is just best-practice.  Objection gives me relationship mapping that I like without being completely "ORM-y".  Check out [Knex's website](https://knexjs.org/) and [Objection's website](https://vincit.github.io/objection.js/) for more info.

 
Version 1
The first version of koa-based-api-boilerplate installed just enough to create a based web api.  I am doing this in steps because I get confused by all the tutorials out there that take it only so far and then stop.  I wanted a project where I could learn as I go.  Taking baby-steps into the next version so I can understand what it is I'm doing.  

In the package.json file I only included koa 2.5.1, koa-bodyparser 4.2.1, and koa-router 7.4.0.  

I didn't even need the koa-bodyparser yet, but left it in there anyway.  

In the devDependencies I added the @types for koa, koa-bodyparser, koa-router, and node.  
