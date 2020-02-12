[Home](https://github.com/petercole-401-advanced-javascript/seattle-javascript-401d34/wiki)

# 03 Reading: Data Modeling & NoSQL Databases
([source](https://codefellows.github.io/code-401-javascript-guide/curriculum/class-03/DISCUSSION.html))

## JS Data Modeling

- objects: when multiple pieces of different data needs to be bundled
- arrays: when multiple pieces of like data needs to be bundled
- strings: when the data is representing a natural language
- numbers: when the data could support arithmetic operations
- booleans: when the data can have only two states

## Modeling behaviors

CRUD allows for interaction with the API that follow along with the style and needs of storage techniques

- CREATE: Add a record to a data store
- READ: Retrieve a record from a data store
- UPDATE: Update a record within a data store
- DELETE: Remove a record from a data store

- __Implementation__ is how the data interacts with the persistence layer like MongoDB
- __Normalization and Validation__ is how we keep the data uniform and consistent, and most db systems have libraries that help keep that case true with integrity and efficiency

## NoSQL v SQL

- SQL
  - Tradition relational databases with SQL, like MySQL
  - Uses Databases, collections, tables, stores as rows and columns connected with keys and foreign keys (pointers)
  - Need to Join tables to access sets of information

- NoSQL
  - Newer setup using document style storage with JSON, like MongoDB
  - Uses JSON objects, IDs and key value pairs to organize and connect data
  - They are flexible because it's all on one record, but it's unstructured

- ORM: Object Relation Mapping
  - Schema: the rules to structure your data
  - CRUD methods (on steroids) to work easier with the data

- Most of this for us will be done via the command line with `mongo`
