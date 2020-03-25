# Table of Contents

- [SWApp Design](#swapp-design)
  - [Example Schema](#example-schema)
- [General DB Designing](#general-db-designing)
  - [Links and guides](#links-and-guides)
- [SQLite](#sqlite)
- [SQLAlchemy](#sqlalchemy)
  - [Main pages](#main-pages)
  - [Lesson from Mega Tutorial by Miguel Grinberg](#lesson-from-mega-tutorial-by-miguel-grinberg)
  - [Lessons from Flask tutorial on OverIQ](#lessons-from-flask-tutorial-on-overiq)
  - [SQLAlchemy Dialect for Google Sheets](#sqlalchemy-dialect-for-google-sheets)
- [Google Sheets API](#google-sheets-api)
- [Laser Penguins](#fin)

# SWApp Design

## Example Schema
- https://app.dbdesigner.net/designer/schema/0-swa-8b0db85a-b0b4-4bed-b016-01e3b643fc1b
  - Diagram shows how tables cross reference each other.
  - For each table, the list describes the columns of it.
- Multiple tables are needed because of the many-to-one relationships involved.
  - Each student is making progress on multiple projects. Each project belongs to one student.
  - Each teacher can be involved in multiple projects.
  - A project will be fulfilling only one requirement (I think). There are multiple projects for each requirement.
  - Progress is tracked using multiple timestamps. For example: started, in progress, finished. 
- asd

# General DB Designing

## Links and guides

- https://wsvincent.com/database-design-tutorial-for-beginners/
  - Short but nice.
- https://www.lucidchart.com/pages/database-diagram/database-design
  - More detailed.
- https://digitalfellows.commons.gc.cuny.edu/2015/03/11/databases-for-smart-people-who-are-scared-of-databases/
  - See: "Overview of Relational Databases". Note the final "joined" table that's generated on demand from the three real tables.
  - See: "Example SQL Database Used in this Post". These are examples of the SQL commands we're saved from learning. :D
- https://support.office.com/en-us/article/Database-design-basics-EB2159CF-1E30-401A-8084-BD4F9C9CA1F5
- https://www.ntu.edu.sg/home/ehchua/programming/sql/Relational_Database_Design.html
- https://www.relationaldbdesign.com/relational-database-design/module1/intro-relational-database-design.php
  - Long series of slides, tedious to navigate. But covers some nice details.

# SQLite

- https://sqlite.org/about.html
  - A lot of good features.

> SQLite is an in-process library that implements a self-contained, serverless, zero-configuration, transactional SQL database engine. The code for SQLite is in the public domain and is thus free for use for any purpose, commercial or private. SQLite is the most widely deployed database in the world with more applications than we can count, including several high-profile projects.

- https://sqlite.org/whentouse.html
 
> SQLite works great as the database engine for most low to medium traffic websites (which is to say, most websites). The amount of web traffic that SQLite can handle depends on how heavily the website uses its database. Generally speaking, any site that gets fewer than 100K hits/day should work fine with SQLite. The 100K hits/day figure is a conservative estimate, not a hard upper bound. SQLite has been demonstrated to work with 10 times that amount of traffic.
> 
> The SQLite website (https://www.sqlite.org/) uses SQLite itself, of course, and as of this writing (2015) it handles about 400K to 500K HTTP requests per day, about 15-20% of which are dynamic pages touching the database. Dynamic content uses about 200 SQL statements per webpage. This setup runs on a single VM that shares a physical server with 23 others and yet still keeps the load average below 0.1 most of the time.

- http://inloop.github.io/sqlite-viewer/
  - Pure in-browser viewer, no uploading.

# SQLAlchemy

## Main pages

- https://docs.sqlalchemy.org/en/13/intro.html
  - The SQLAlchemy SQL Toolkit and Object Relational Mapper is a comprehensive set of tools for working with databases and Python.
- https://docs.sqlalchemy.org/en/13/dialects/
  - E.g. MySQL, SQLite, and unofficially Google Sheets

## Lesson from Mega Tutorial by Miguel Grinberg

- https://blog.miguelgrinberg.com/post/the-flask-mega-tutorial-part-iv-database

> [...] Flask-SQLAlchemy, an extension that provides a Flask-friendly wrapper to the popular SQLAlchemy package, which is an Object Relational Mapper or ORM. ORMs allow applications to manage a database using high-level entities such as classes, objects and methods instead of tables and SQL. The job of the ORM is to translate the high-level operations into database commands.
> 
> The nice thing about SQLAlchemy is that it is an ORM not for one, but for many relational databases. SQLAlchemy supports a long list of database engines, including the popular MySQL, PostgreSQL and SQLite. This is extremely powerful, because you can do your development using a simple SQLite database that does not require a server, and then when the time comes to deploy the application on a production server you can choose a more robust MySQL or PostgreSQL server, without having to change your application.

## Lessons from Flask tutorial on OverIQ

- https://overiq.com/flask-101/database-modelling-in-flask/
- https://overiq.com/flask-101/sqlalchemy-orm-basics/

## SQLAlchemy Dialect for Google Sheets

- https://github.com/betodealmeida/gsheets-db-api

# Google Sheets API

- https://developers.google.com/sheets/api/
  - https://developers.google.com/sheets/api/quickstart/python
  - https://developers.google.com/sheets/api/quickstart/apps-script
  - Also web app, Go, Java, .net, Node, PHP, and Ruby.
- https://codelabs.developers.google.com/codelabs/apps-script-fundamentals-1/index.html?index=..%2F..index

# FIN