#NOTES FROM THE COURSE

#Week 1: Introduction and Overview

## What are we going to do?

### Abstract

We are going to build a blog engine, written in Java, which is conntected to a MongoDB database.
Since this course is a MongoDB cousre, most of the Java code is written for us, so we can concentrate on the database.

### Application architecture - Components
* Database: MongoDB
* Application:
  * Spark framework: URL mapping
  * Freemarker framework: HTML templates with placeholders 
  * MongoDB Java driver
    * Communicates with the database via TCP

## Introduction to MongoDB

### What is MongoDB?
* Non-rational database
* Stores JSON-s
* Documents can have hierarchy: nested lists and dictionaries
* Schemaless
* Lightweight

### Relative to relational DBMS-es
MongoDB was designed to find a good compromise between functionality and scalability.
Result: MongoDB scales better, than relational DBMS-es, but has less functionality (eg.: no joins, no transactions, BUT document modification is atomic)

## Mongo program

We can access the DBMS directly (without drivers) via the mongo shell program, which is a JavaScript interface.
Information about it's methods: http://docs.mongodb.org/manual/reference/method/

## Playing with MongoDB

1. Start MongoDB: `mongod --dbpath <path to directory>`
(Changed the default data directory)
2. Start mongo: `mongo` (Connects to the default database, test)
```
Note to self:
  echo $PATH   
  PATH=$PATH:<path to directory>
```
2. List avaiable databases: `show dbs`
3. Change to database: `use <database name>` (Creates if not exsists)
4. Save new item: `db.Collections.save(<JSON>)`
```
Use TAB for autocompletion
```
5. List items in a collection: `db.Collections.find()`
```
We can see, that every item has an attribute called _id, it is a unique identifier, generated if not given, an index is built on it.
```

 



