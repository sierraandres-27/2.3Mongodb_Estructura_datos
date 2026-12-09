

# MongoDB - NoSQL Database Fundamentals

## Project: Online Store Management System

### Objective

Develop a database for an online store using **MongoDB**. The system should allow the management of customers, products, orders, and product categories.

The goal is to understand how document-oriented databases work and practise the most important MongoDB operations.

### 1. Database and Collection Creation

- Create a database called `online_store`.
- Create the following collections:
  - `customers`: stores customer information.
  - `products`: stores product information.
  - `orders`: stores customer orders.
  - `categories`: stores product categories.

Understand the differences between relational databases and document-oriented databases.

### 2. Documents and Data Types

Insert documents into each collection using different BSON data types.

Practise using:

- `String`: text values.
- `Number`: numeric values.
- `Boolean`: true or false values.
- `Date`: date and time values.
- `Array`: collections of values.
- `Object`: embedded documents.
- `ObjectId`: unique document identifiers.

Understand how to structure documents using embedded documents and references.

### 3. CRUD Operations

Practise the four main database operations:

- **INSERT**: Add new customers, products, and orders using `insertOne()` and `insertMany()`.
- **FIND**: Retrieve documents using `find()` and `findOne()`.
- **UPDATE**: Modify documents using `updateOne()`, `updateMany()`, and operators such as `$set`, `$inc`, and `$push`.
- **DELETE**: Remove documents using `deleteOne()` and `deleteMany()`.

### 4. Queries and Filtering

Write queries to:

- Display all customers and products.
- Find products with a price greater than €50 using `$gt`.
- Find products with a price lower than €100 using `$lt`.
- Search for customers by name.
- Find products belonging to a specific category.
- Retrieve orders placed within a specific date range.
- Filter documents using logical operators such as `$and`, `$or`, and `$not`.
- Check whether a field exists using `$exists`.

### 5. Arrays and Embedded Documents

Practise working with nested document structures:

- Store customer addresses as embedded documents.
- Store product information inside order documents.
- Use arrays to store products included in an order.
- Search for documents containing specific array elements using `$in` and `$all`.
- Update array elements using `$push`, `$pull`, and `$addToSet`.

### 6. Aggregation Framework

Use MongoDB's **Aggregation Framework** to perform more advanced data analysis.

Practise the following stages and operators:

- `$match`: Filter documents.
- `$group`: Group documents and calculate aggregated values.
- `$project`: Select and reshape fields.
- `$sort`: Sort query results.
- `$limit`: Restrict the number of results.
- `$unwind`: Deconstruct array fields.
- `$lookup`: Combine information from different collections.

Write aggregation pipelines to:

- Calculate the total value of orders.
- Count the number of orders per customer.
- Calculate the average product price.
- Find the best-selling products.
- Identify customers with the highest spending.

### 7. Indexes and Performance

Learn how to improve query performance using indexes.

- Create indexes using `createIndex()`.
- Create unique indexes.
- Create compound indexes.
- Analyse query performance using `explain()`.
- Understand the impact of indexes on read and write operations.

### 8. Advanced MongoDB Features

Explore additional MongoDB functionality:

- **Relationships**: Work with embedded documents and references.
- **Transactions**: Use transactions to maintain data consistency across multiple operations.
- **Schema Validation**: Define document validation rules using JSON Schema.
- **Data Modeling**: Understand when to embed documents and when to use references.
- **Replica Sets**: Understand data replication and availability.
- **Sharding**: Learn the basics of horizontal database scaling.

---

## Technologies and Tools

- **MongoDB**: NoSQL document-oriented database.
- **MongoDB Compass**: Graphical interface for managing databases and collections.
- **MongoDB Shell (mongosh)**: Command-line tool for interacting with MongoDB.
- **MongoDB Query Language (MQL)**: Language used to query and manipulate documents.

