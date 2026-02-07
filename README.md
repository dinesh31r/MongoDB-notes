# MongoDB-notes
Great 👍 I will generate **ALL Unit–III answers** in:

✅ Exam-oriented format
✅ According to marks
✅ With headings & subheadings
✅ With definitions
✅ With Queries / Code
✅ With Mermaid diagrams
✅ **No shrinking at the end**

As per your uploaded question bank for **Unit–III (MongoDB & Mongoose)** , I will present the answers **in parts** to maintain clarity and quality.

---

# 📘 UNIT–III (Part–1)

## MongoDB Fundamentals (Q1 to Q5)

---

# ✅ Question 2 (4 Marks)

## Define a MongoDB Document and Explain the Purpose of `_id` Field

---

## 🔹 Definition of MongoDB Document

A **MongoDB document** is a single data record stored inside a collection in **JSON-like (BSON) format**.

It consists of:

* Field names
* Field values
* Key-value pairs

Each document represents one complete object.

---

## 🔹 Structure of a Document

Example:

```js
{
   _id: ObjectId("65ab21c45f23"),
   name: "Rahul",
   age: 21,
   course: "MCA"
}
```

---

## 🔹 Purpose of `_id` Field

The `_id` field is a **unique identifier** automatically created by MongoDB for every document.

### Functions of `_id`:

1. Acts as Primary Key
2. Ensures uniqueness
3. Helps in fast searching
4. Prevents duplicate records
5. Used for indexing

---

## 🔹 Characteristics of `_id`

| Property  | Description                          |
| --------- | ------------------------------------ |
| Unique    | No two documents can have same `_id` |
| Mandatory | Every document must have `_id`       |
| Indexed   | Indexed by default                   |
| Immutable | Cannot be changed                    |

---

## 🔹 Example

Manual `_id`:

```js
db.students.insertOne({
   _id: 101,
   name: "Amit",
   marks: 80
});
```

Automatic `_id`:

```js
db.students.insertOne({
   name: "Suresh",
   marks: 75
});
```

---

## 🔹 Applications

* Record Identification
* Data Retrieval
* Linking Documents
* Performance Optimization

---

# ✅ Question 3 (4 Marks)

## Write MongoDB Queries Where invoiceNumber > 1000 (4 Queries)

---

Assume Collection: `posts`

---

## 🔹 Query 1: Find Records

```js
db.posts.find({ invoiceNumber: { $gt: 1000 } });
```

---

## 🔹 Query 2: Count Records

```js
db.posts.countDocuments({ invoiceNumber: { $gt: 1000 } });
```

---

## 🔹 Query 3: Projection (Selected Fields)

```js
db.posts.find(
   { invoiceNumber: { $gt: 1000 } },
   { invoiceNumber: 1, amount: 1 }
);
```

---

## 🔹 Query 4: Sorting

```js
db.posts.find({ invoiceNumber: { $gt: 1000 } })
.sort({ invoiceNumber: -1 });
```

---

## 🔹 Explanation

| Operator           | Purpose          |
| ------------------ | ---------------- |
| `$gt`              | Greater than     |
| `find()`           | Retrieve records |
| `sort()`           | Arrange order    |
| `countDocuments()` | Count results    |

---

# ✅ Question 4 (5 Marks)

## Explain the Concept of Collections in MongoDB

---

## 🔹 Definition of Collection

A **collection** is a group of MongoDB documents stored inside a database.

It is similar to a **table in RDBMS**, but without fixed structure.

---

## 🔹 Characteristics

1. Schema-less
2. Stores documents
3. Supports indexing
4. Dynamic structure
5. High scalability

---

## 🔹 Structure Diagram

```mermaid
flowchart TD
    A[Database] --> B[Collection: students]
    B --> C[Document 1]
    B --> D[Document 2]
    B --> E[Document 3]
```

---

## 🔹 Example

Create Collection:

```js
db.createCollection("students");
```

Insert Document:

```js
db.students.insertOne({
   name: "Ravi",
   course: "MCA",
   marks: 85
});
```

---

## 🔹 Types of Collections

1. Regular Collection
2. Capped Collection
3. System Collection

---

## 🔹 Applications

* Store user data
* Manage transactions
* Maintain logs
* Store analytics data

---

# ✅ Question 5 (5 Marks)

## List and Explain Any Five Key Features of MongoDB

---

## 🔹 Feature 1: Document-Oriented Storage

Stores data in BSON documents.

Example:

```js
{ name:"Ramesh", age:22 }
```

---

## 🔹 Feature 2: Schema Flexibility

No fixed structure.

```js
{ name:"Anil" }
{ name:"Anil", age:22, city:"Delhi" }
```

---

## 🔹 Feature 3: High Scalability

Supports horizontal scaling using sharding.

---

## 🔹 Feature 4: Indexing

Improves query performance.

```js
db.students.createIndex({ name:1 });
```

---

## 🔹 Feature 5: Replication

Provides data redundancy and backup.

---

## 🔹 Summary Table

| Feature          | Benefit            |
| ---------------- | ------------------ |
| Document Storage | Easy data handling |
| Flexible Schema  | Easy modification  |
| Scalability      | Handles big data   |
| Indexing         | Fast queries       |
| Replication      | High availability  |

---

## ✅ Conclusion

MongoDB provides flexible, scalable, and high-performance data storage suitable for modern applications.

---
Great 👍 I will continue.

All answers below are based on **Unit–III question bank**  and written in **exam-oriented format** without shrinking.

---

# 📘 UNIT–III (Part–2)

## MongoDB Fundamentals (Q6 to Q11)

---

# ✅ Question 6 (5 Marks)

## Discuss Differences Between NoSQL and Relational Databases and Suitability for Modern Web Applications

---

## 🔹 Definition

**NoSQL Databases** store data in flexible formats such as documents, key-value pairs, or graphs.

**Relational Databases (RDBMS)** store data in tables with fixed rows and columns.

---

## 🔹 Comparison Table

| Feature     | NoSQL          | RDBMS       |
| ----------- | -------------- | ----------- |
| Data Model  | Document-based | Table-based |
| Schema      | Flexible       | Fixed       |
| Scalability | Horizontal     | Vertical    |
| Performance | High           | Moderate    |
| Joins       | Not Supported  | Supported   |
| Big Data    | Supported      | Limited     |

---

## 🔹 Suitability for Modern Web Applications

Modern web applications require:

1. High scalability
2. Fast response time
3. Cloud compatibility
4. Big data handling
5. Real-time processing

NoSQL supports all these requirements.

---

## 🔹 Example

### SQL

```sql
SELECT * FROM users WHERE age > 20;
```

### MongoDB

```js
db.users.find({ age: { $gt: 20 } });
```

---

## 🔹 Applications

* Social Media
* E-commerce
* Analytics
* IoT Systems

---

## ✅ Conclusion

NoSQL databases are more suitable for modern web applications due to flexibility, scalability, and high performance.

---

# ✅ Question 7 (5 Marks)

## State the Main Features of MongoDB

---

## 🔹 Feature 1: Document-Oriented

Stores data as BSON documents.

```js
{ name: "Kiran", age: 21 }
```

---

## 🔹 Feature 2: Schema-less

Structure can change anytime.

---

## 🔹 Feature 3: High Availability

Uses replica sets.

---

## 🔹 Feature 4: Indexing Support

Improves search speed.

```js
db.users.createIndex({ name: 1 });
```

---

## 🔹 Feature 5: Aggregation Framework

Supports data analysis.

```js
db.sales.aggregate([{ $group: {_id:"$region", total:{$sum:"$amount"}}}]);
```

---

## 🔹 Summary

| Feature         | Benefit       |
| --------------- | ------------- |
| Documents       | Easy storage  |
| Flexible Schema | Easy update   |
| Replication     | Backup        |
| Indexing        | Fast queries  |
| Aggregation     | Data analysis |

---

## ✅ Conclusion

MongoDB is popular due to flexibility, speed, and scalability.

---

# ✅ Question 8 (5 Marks)

## Differentiate Between Vertical and Horizontal Scaling

---

## 🔹 Definition

### Vertical Scaling

Increasing hardware power of a single server.

### Horizontal Scaling

Adding multiple servers.

---

## 🔹 Diagram

### Vertical Scaling

```mermaid
flowchart TD
    A[Server] --> B[More RAM]
    A --> C[More CPU]
```

### Horizontal Scaling

```mermaid
flowchart TD
    A[Server 1] --> D[Load Balancer]
    B[Server 2] --> D
    C[Server 3] --> D
```

---

## 🔹 Comparison Table

| Feature      | Vertical       | Horizontal  |
| ------------ | -------------- | ----------- |
| Method       | Upgrade system | Add systems |
| Cost         | High           | Moderate    |
| Limit        | Limited        | Unlimited   |
| Failure Risk | High           | Low         |

---

## 🔹 Example

Vertical: Increase RAM from 8GB → 32GB
Horizontal: Add more database servers

---

## ✅ Conclusion

Horizontal scaling is preferred for large distributed systems.

---

# ✅ Question 9 (4 Marks)

## Explain How MongoDB Sharding Supports Horizontal Scaling

---

## 🔹 Definition of Sharding

Sharding is the process of dividing large data into smaller parts and storing them across multiple servers.

Each part is called a **shard**.

---

## 🔹 Sharding Architecture

```mermaid
flowchart TD
    A[Client] --> B[Query Router]
    B --> C[Shard 1]
    B --> D[Shard 2]
    B --> E[Shard 3]
```

---

## 🔹 Components

1. Shard – Stores data
2. Config Server – Stores metadata
3. Mongos – Query router

---

## 🔹 Working

1. Data is divided using shard key
2. Stored in multiple servers
3. Requests routed automatically

---

## 🔹 Advantages

* High scalability
* Load balancing
* Better performance

---

## ✅ Conclusion

Sharding enables MongoDB to handle large-scale distributed data.

---

# ✅ Question 10 (5 Marks)

## Describe BSON Format and Its Advantages Over JSON

---

## 🔹 Definition of BSON

**BSON (Binary JSON)** is a binary-encoded format used by MongoDB to store documents.

---

## 🔹 Example

### JSON

```json
{ "name": "Amit", "age": 20 }
```

### BSON (Binary Form)

```js
{ name: "Amit", age: 20 }
```

(Stored in binary internally)

---

## 🔹 Advantages of BSON

1. Faster processing
2. Supports more data types
3. Compact storage
4. Efficient indexing
5. Supports embedded documents

---

## 🔹 Supported Data Types

| Type     | Example    |
| -------- | ---------- |
| Date     | ISODate()  |
| ObjectId | ObjectId() |
| Binary   | BinData()  |
| Boolean  | true/false |

---

## ✅ Conclusion

BSON improves performance and storage efficiency over JSON.

---

# ✅ Question 11 (5 Marks)

## Explain CRUD Operations in MongoDB (Posts Collection)

---

Assume collection: `posts`

Fields: title, user, content

---

## 🔹 C – Create (Insert)

```js
db.posts.insertOne({
   title: "MongoDB",
   user: "alice",
   content: "Database Tutorial"
});
```

---

## 🔹 R – Read (Find)

```js
db.posts.find({ user: "alice" });
```

---

## 🔹 U – Update

```js
db.posts.updateOne(
   { user: "alice" },
   { $set: { title: "Updated MongoDB" } }
);
```

---

## 🔹 D – Delete

```js
db.posts.deleteOne({ user: "bob" });
```

---

## 🔹 Save with _id

```js
db.posts.save({
   _id: 1,
   title: "New Post",
   user: "john"
});
```

---

## 🔹 CRUD Flow Diagram

```mermaid
flowchart LR
    A[Create] --> B[Read]
    B --> C[Update]
    C --> D[Delete]
```

---

## ✅ Conclusion

CRUD operations allow complete management of MongoDB data.

---
Great 👍 I will continue.

All answers below are prepared from **Unit–III question bank**  in **exam-oriented format**, with full explanations and **no shrinking at the end**.

---

# 📘 UNIT–III (Part–3)

## Advanced MongoDB (Q12 to Q17)

---

# ✅ Question 12 (5 Marks)

## Describe the BSON Format in MongoDB and Explain Its Advantages Over JSON

---

## 🔹 Definition of BSON

**BSON (Binary JSON)** is a binary-encoded data format used by MongoDB to store and represent documents internally.

It extends JSON by adding more data types and improving performance.

---

## 🔹 Structure of BSON

BSON stores data in **binary format**, which is machine-readable.

Example:

```js
{
   name: "Ravi",
   age: 22,
   joined: ISODate("2025-01-01")
}
```

(Internally stored in binary form)

---

## 🔹 BSON vs JSON

| Feature    | JSON    | BSON      |
| ---------- | ------- | --------- |
| Format     | Text    | Binary    |
| Speed      | Slow    | Fast      |
| Data Types | Limited | More      |
| Storage    | Larger  | Compact   |
| Indexing   | Limited | Efficient |

---

## 🔹 Advantages of BSON

1. Faster data processing
2. Supports Date, ObjectId, Binary
3. Compact storage
4. Better indexing support
5. Efficient querying

---

## 🔹 Supported BSON Types

| Type     | Example    |
| -------- | ---------- |
| ObjectId | ObjectId() |
| Date     | ISODate()  |
| Boolean  | true       |
| Binary   | BinData()  |

---

## ✅ Conclusion

BSON improves MongoDB performance and flexibility compared to JSON.

---

# ✅ Question 13 (5 Marks)

## CRUD Operations on Posts Collection

---

Assume collection: `posts`
Fields: title, user

---

## 🔹 a) Insert New Post

```js
db.posts.insertOne({
   title: "Web Technology",
   user: "alice"
});
```

---

## 🔹 b) Update Title of Posts by "alice"

```js
db.posts.updateMany(
   { user: "alice" },
   { $set: { title: "Updated Title" } }
);
```

---

## 🔹 c) Save Post with _id

```js
db.posts.save({
   _id: 101,
   title: "MongoDB Guide",
   user: "john"
});
```

---

## 🔹 d) Delete Posts by "bob"

```js
db.posts.deleteMany({ user: "bob" });
```

---

## 🔹 CRUD Diagram

```mermaid
flowchart LR
    A[Insert] --> B[Read]
    B --> C[Update]
    C --> D[Delete]
```

---

## ✅ Conclusion

CRUD operations enable complete management of post data.

---

# ✅ Question 14 (5 Marks)

## Queries on Courses Collection

---

Collection: `courses`
Fields: duration, instructor

---

## 🔹 Query 1: duration ≥ 6 and instructor = "Dr. Kumar"

```js
db.courses.find({
   duration: { $gte: 6 },
   instructor: "Dr. Kumar"
});
```

---

## 🔹 Query 2: duration > 8 AND instructor = "Dr. Meera"

```js
db.courses.find({
   duration: { $gt: 8 },
   instructor: "Dr. Meera"
});
```

---

## 🔹 Operators Used

| Operator | Meaning               |
| -------- | --------------------- |
| $gte     | Greater than or equal |
| $gt      | Greater than          |
| AND      | Implicit              |

---

## ✅ Conclusion

Conditional queries help in filtering specific data.

---

# ✅ Question 15 (5 Marks)

## Replica Sets and High Availability in MongoDB

---

## 🔹 Definition of Replica Set

A **replica set** is a group of MongoDB servers that maintain identical copies of data.

It ensures **high availability and fault tolerance**.

---

## 🔹 Components

1. Primary – Handles write operations
2. Secondary – Replicates data
3. Arbiter – Election controller

---

## 🔹 Architecture Diagram

```mermaid
flowchart TD
    A[Client] --> B[Primary]
    B --> C[Secondary 1]
    B --> D[Secondary 2]
    C --> E[Arbiter]
    D --> E
```

---

## 🔹 Working

1. Primary receives writes
2. Secondaries replicate
3. Automatic election on failure

---

## 🔹 Advantages

* Data redundancy
* Automatic failover
* High reliability
* Backup support

---

## ✅ Conclusion

Replica sets ensure continuous database availability.

---

# ✅ Question 16 (5 Marks)

## Explain Ad Hoc Queries in MongoDB and Compare with SQL

---

## 🔹 Definition of Ad Hoc Query

An **ad hoc query** is a dynamic query created at runtime without predefined structure.

---

## 🔹 Example in MongoDB

```js
db.students.find({ marks: { $gt: 70 } });
```

---

## 🔹 Example in SQL

```sql
SELECT * FROM students WHERE marks > 70;
```

---

## 🔹 Comparison

| Feature     | MongoDB   | SQL      |
| ----------- | --------- | -------- |
| Syntax      | JSON-like | SQL      |
| Flexibility | High      | Moderate |
| Schema      | Dynamic   | Fixed    |
| Speed       | Fast      | Moderate |

---

## 🔹 Benefits

1. Flexible querying
2. No schema restriction
3. Easy data filtering

---

## ✅ Conclusion

Ad hoc queries allow real-time data retrieval.

---

# ✅ Question 17 (5 Marks)

## Explain How MongoDB Replica Sets Ensure Redundancy and Failover

---

## 🔹 Definition

Redundancy means multiple copies of data.
Failover means automatic switching on failure.

---

## 🔹 Replica Set Structure

```mermaid
flowchart TD
    A[Primary] --> B[Secondary 1]
    A --> C[Secondary 2]
    B --> D[Arbiter]
    C --> D
```

---

## 🔹 Redundancy Process

1. Primary stores data
2. Copies sent to secondaries
3. Multiple backups exist

---

## 🔹 Failover Process

1. Primary fails
2. Election starts
3. New primary selected
4. Service continues

---

## 🔹 Advantages

* No data loss
* Automatic recovery
* High uptime
* Disaster protection

---
Excellent 👍 I will continue.

All answers below are prepared from **Unit–III question bank**  in **exam-oriented format**, with full explanations, proper structure, Mermaid diagrams, and **no shrinking at the end**.

---

# 📘 UNIT–III (Part–4)

## Aggregation Framework & Advanced Queries (Q18 to Q23)

---

# ✅ Question 18 (5 Marks)

## CRUD Operations on Student Collection with Aggregation

---

Collection: `students`
Fields: name, rollNo, course, marks

---

## 🔹 a) Insert New Student

```js
db.students.insertOne({
   name: "Ravi",
   rollNo: 101,
   course: "MCA",
   marks: 85
});
```

---

## 🔹 b) Find Average Marks per Course

```js
db.students.aggregate([
   {
     $group: {
       _id: "$course",
       avgMarks: { $avg: "$marks" }
     }
   }
]);
```

---

## 🔹 c) List Top 2 Students per Course

```js
db.students.aggregate([
   { $sort: { marks: -1 } },
   {
     $group: {
       _id: "$course",
       students: { $push: "$$ROOT" }
     }
   },
   {
     $project: {
       top2: { $slice: ["$students", 2] }
     }
   }
]);
```

---

## 🔹 d) Count Students per Course with Marks > 70

```js
db.students.aggregate([
   { $match: { marks: { $gt: 70 } } },
   {
     $group: {
       _id: "$course",
       count: { $sum: 1 }
     }
   }
]);
```

---

## 🔹 Aggregation Flow

```mermaid
flowchart LR
    A[Collection] --> B[Match]
    B --> C[Group]
    C --> D[Project]
    D --> E[Result]
```

---

## ✅ Conclusion

Aggregation allows advanced data analysis in MongoDB.

---

# ✅ Question 19 (5 Marks)

## CRUD Operations on Event Collection

---

Collection: `events`
Fields: title, date, venue

---

## 🔹 a) Insert Event

```js
db.events.insertOne({
   title: "Tech Fest",
   date: new Date("2026-03-10"),
   venue: "Bangalore"
});
```

---

## 🔹 b) Count Events per Venue per Month

```js
db.events.aggregate([
 {
   $group: {
     _id: {
       venue: "$venue",
       month: { $month: "$date" }
     },
     count: { $sum: 1 }
   }
 }
]);
```

---

## 🔹 c) Find Earliest and Latest Dates

```js
db.events.aggregate([
 {
   $group: {
     _id: "$venue",
     earliest: { $min: "$date" },
     latest: { $max: "$date" }
   }
 }
]);
```

---

## 🔹 d) Average Events per Month

```js
db.events.aggregate([
 {
   $group: {
     _id: {
       venue: "$venue",
       month: { $month: "$date" }
     },
     avg: { $avg: 1 }
   }
 }
]);
```

---

## ✅ Conclusion

Event data can be analyzed using grouping functions.

---

# ✅ Question 20 (5 Marks)

## CRUD Operations on Post Collection (Blog)

---

Collection: `posts`
Fields: title, author, commentsCount

---

## 🔹 a) Insert Post

```js
db.posts.insertOne({
   title: "AI Trends",
   author: "Ramesh",
   commentsCount: 15
});
```

---

## 🔹 b) Average Comments per Author

```js
db.posts.aggregate([
 {
   $group: {
     _id: "$author",
     avgComments: { $avg: "$commentsCount" }
   }
 }
]);
```

---

## 🔹 c) Top 3 Posts by Comments

```js
db.posts.find()
.sort({ commentsCount: -1 })
.limit(3);
```

---

## 🔹 d) Count Posts per Author (>5 Comments)

```js
db.posts.aggregate([
 { $match: { commentsCount: { $gt: 5 } } },
 {
   $group: {
     _id: "$author",
     count: { $sum: 1 }
   }
 }
]);
```

---

## ✅ Conclusion

MongoDB supports blog analytics.

---

# ✅ Question 21 (5 Marks)

## CRUD Operations on Patient Collection

---

Collection: `patients`
Fields: name, patientId, disease, doctor

---

## 🔹 a) Insert Patient

```js
db.patients.insertOne({
   name: "Suresh",
   patientId: "P101",
   disease: "Flu",
   doctor: "Dr. Mehta"
});
```

---

## 🔹 b) Count per Doctor

```js
db.patients.aggregate([
 {
   $group: {
     _id: "$doctor",
     count: { $sum: 1 }
   }
 }
]);
```

---

## 🔹 c) Count per Disease

```js
db.patients.aggregate([
 {
   $group: {
     _id: "$disease",
     count: { $sum: 1 }
   }
 }
]);
```

---

## 🔹 d) Group by Doctor & Disease

```js
db.patients.aggregate([
 {
   $group: {
     _id: {
       doctor: "$doctor",
       disease: "$disease"
     },
     count: { $sum: 1 }
   }
 }
]);
```

---

## ✅ Conclusion

Healthcare data can be analyzed effectively.

---

# ✅ Question 22 (5 Marks)

## CRUD Operations on Cart Collection

---

Collection: `carts`
Fields: userId, items, totalAmount

---

## 🔹 a) Insert Cart

```js
db.carts.insertOne({
   userId: "U101",
   items: ["Laptop", "Mouse"],
   totalAmount: 55000
});
```

---

## 🔹 b) Total Sales per User

```js
db.carts.aggregate([
 {
   $group: {
     _id: "$userId",
     total: { $sum: "$totalAmount" }
   }
 }
]);
```

---

## 🔹 c) Average Cart Value

```js
db.carts.aggregate([
 {
   $group: {
     _id: null,
     avgValue: { $avg: "$totalAmount" }
   }
 }
]);
```

---

## 🔹 d) Top 3 Users by Spending

```js
db.carts.aggregate([
 { $sort: { totalAmount: -1 } },
 { $limit: 3 }
]);
```

---

## ✅ Conclusion

Cart analysis improves business decisions.

---

# ✅ Question 23 (5 Marks)

## CRUD Operations on Ticket Collection

---

Collection: `tickets`
Fields: movieName, showTime, seatNo, price

---

## 🔹 a) Insert Ticket

```js
db.tickets.insertOne({
   movieName: "Avatar",
   showTime: "6PM",
   seatNo: "A10",
   price: 250
});
```

---

## 🔹 b) Total Revenue per Movie

```js
db.tickets.aggregate([
 {
   $group: {
     _id: "$movieName",
     revenue: { $sum: "$price" }
   }
 }
]);
```

---

## 🔹 c) Average Price per Movie

```js
db.tickets.aggregate([
 {
   $group: {
     _id: "$movieName",
     avgPrice: { $avg: "$price" }
   }
 }
]);
```

---

## 🔹 d) Count Tickets per ShowTime

```js
db.tickets.aggregate([
 {
   $group: {
     _id: "$showTime",
     count: { $sum: 1 }
   }
 }
]);
```

---

## ✅ Conclusion

Ticket analytics helps revenue management.

---

Great 👍 I will continue.

All answers below are written strictly according to **Unit–III question bank**  in **exam-oriented format**, with full explanations, headings, code, Mermaid diagrams, and **no shrinking at the end**.

---

# 📘 UNIT–III (Part–5)

## Complex Queries, Indexing & Introduction to Mongoose (Q24 to Q30)

---

# ✅ Question 24 (6 Marks)

## Products Collection Query (Multiple Conditions)

---

### Question:

Retrieve products where:

* Price ≥ 20 and < 50
* Category = Electronics OR Home Goods
* Field `on-sale` exists and is true

---

## 🔹 Query

```js
db.products.find({
   price: { $gte: 20, $lt: 50 },
   category: { $in: ["Electronics", "Home Goods"] },
   "on-sale": { $exists: true, $eq: true }
});
```

---

## 🔹 Operators Used

| Operator | Meaning               |
| -------- | --------------------- |
| $gte     | Greater than or equal |
| $lt      | Less than             |
| $in      | Match any value       |
| $exists  | Field exists          |
| $eq      | Equal                 |

---

## 🔹 Execution Flow

```mermaid
flowchart LR
    A[Collection] --> B[Filter Price]
    B --> C[Filter Category]
    C --> D[Check on-sale]
    D --> E[Result]
```

---

## ✅ Conclusion

This query filters documents using multiple conditions.

---

# ✅ Question 25 (6 Marks)

## Sales Collection Aggregation Query

---

### Conditions:

* Region = North OR South
* Amount > 5000
* Status ≠ cancelled
* Group by region
* Calculate totalSales and averageSales
* Sort by totalSales

---

## 🔹 Query

```js
db.sales.aggregate([
 {
   $match: {
     region: { $in: ["North", "South"] },
     amount: { $gt: 5000 },
     status: { $ne: "cancelled" }
   }
 },
 {
   $group: {
     _id: "$region",
     totalSales: { $sum: "$amount" },
     averageSales: { $avg: "$amount" }
   }
 },
 {
   $project: {
     region: "$_id",
     totalSales: 1,
     averageSales: 1,
     _id: 0
   }
 },
 { $sort: { totalSales: -1 } }
]);
```

---

## 🔹 Stage Explanation

| Stage    | Purpose        |
| -------- | -------------- |
| $match   | Filter records |
| $group   | Aggregate data |
| $project | Format output  |
| $sort    | Order result   |

---

## 🔹 Pipeline Flow

```mermaid
flowchart LR
    A[Match] --> B[Group]
    B --> C[Project]
    C --> D[Sort]
```

---

## ✅ Conclusion

Aggregation pipeline performs complex analytics.

---

# ✅ Question 26 (6 Marks)

## Movies Collection Aggregation (Unwind & Group)

---

### Conditions:

* releasedYear > 2010
* genre = Drama OR Thriller
* Unwind actors
* Count movies per actor

---

## 🔹 Query

```js
db.movies.aggregate([
 {
   $match: {
     releasedYear: { $gt: 2010 },
     genre: { $in: ["Drama", "Thriller"] }
   }
 },
 { $unwind: "$actors" },
 {
   $group: {
     _id: "$actors",
     movieCount: { $sum: 1 }
   }
 },
 { $sort: { movieCount: -1 } }
]);
```

---

## 🔹 Operators

| Operator | Function    |
| -------- | ----------- |
| $unwind  | Break array |
| $group   | Aggregate   |
| $sort    | Order       |

---

## 🔹 Flow Diagram

```mermaid
flowchart LR
    A[Match] --> B[Unwind]
    B --> C[Group]
    C --> D[Sort]
```

---

## ✅ Conclusion

Unwind enables array-based analysis.

---

# ✅ Question 27 (6 Marks)

## Employees Collection Aggregation (Computed Field)

---

### Conditions:

* Department = IT OR Finance
* Salary > 40000
* Bonus Calculation

---

## 🔹 Query

```js
db.employees.aggregate([
 {
   $match: {
     department: { $in: ["IT", "Finance"] },
     salary: { $gt: 40000 }
   }
 },
 {
   $project: {
     employeeName: 1,
     department: 1,
     salary: 1,
     performanceBonus: {
       $cond: {
         if: { $gte: ["$rating", 4] },
         then: { $multiply: ["$salary", 0.2] },
         else: { $multiply: ["$salary", 0.1] }
       }
     }
   }
 },
 { $sort: { performanceBonus: -1 } }
]);
```

---

## 🔹 Conditional Logic

Uses `$cond` operator.

---

## 🔹 Diagram

```mermaid
flowchart LR
    A[Match] --> B[Project + Compute]
    B --> C[Sort]
```

---

## ✅ Conclusion

Computed fields help in business analysis.

---

# ✅ Question 28 (6 Marks)

## Importance of Indexing in MongoDB

---

## 🔹 Definition

An **index** is a special data structure that improves query speed.

---

## 🔹 Create Index

```js
db.posts.createIndex({ commentsCount: 1 });
```

---

## 🔹 Retrieve Posts (>10 Comments)

```js
db.posts.find({ commentsCount: { $gt: 10 } });
```

---

## 🔹 Benefits

1. Faster search
2. Reduced CPU usage
3. Efficient sorting
4. Improves performance
5. Optimizes queries

---

## 🔹 Index Structure

```mermaid
flowchart TD
    A[Collection] --> B[Index]
    B --> C[Fast Search]
```

---

## 🔹 Disadvantages

* Extra storage
* Slower inserts

---

## ✅ Conclusion

Indexing is essential for performance optimization.

---

# ✅ Question 29 (4 Marks)

## Connect Mongoose to MongoDB Database

---

## 🔹 Syntax

```js
const mongoose = require("mongoose");

mongoose.connect("mongodb://localhost:27017/studentDB", {
   useNewUrlParser: true,
   useUnifiedTopology: true
});
```

---

## 🔹 Steps

1. Import mongoose
2. Provide connection URL
3. Establish connection
4. Handle errors

---

## 🔹 Connection Flow

```mermaid
flowchart LR
    A[Node App] --> B[Mongoose]
    B --> C[MongoDB]
```

---

## ✅ Conclusion

Mongoose simplifies database connectivity.

---

# ✅ Question 30 (5 Marks)

## Create User Schema and Model in Mongoose

---

Fields: firstName, lastName, email, username, password

---

## 🔹 Schema Definition

```js
const mongoose = require("mongoose");

const userSchema = new mongoose.Schema({
   firstName: String,
   lastName: String,
   email: String,
   username: String,
   password: String
});
```

---

## 🔹 Model Creation

```js
const User = mongoose.model("User", userSchema);

module.exports = User;
```

---

## 🔹 Working

1. Schema defines structure
2. Model represents collection
3. Used for CRUD

---

## 🔹 Diagram

```mermaid
flowchart LR
    A[Schema] --> B[Model]
    B --> C[Collection]
```

---

## ✅ Conclusion

Schema and Model are core components in Mongoose.

---
Excellent 👍 I will continue.

All answers below are written strictly as per **Unit–III question bank**  in **exam-oriented format**, with proper headings, full explanations, code, Mermaid diagrams, and **no shrinking at the end**.

---

# 📘 UNIT–III (Part–6)

## Mongoose CRUD, Modifiers, Getters & Setters (Q31 to Q38)

---

# ✅ Question 31 (5 Marks)

## Registering User Model in Mongoose and Its Importance

---

## 🔹 Definition

Registering a model means linking a schema with a collection in MongoDB.

---

## 🔹 Syntax

```js
const mongoose = require("mongoose");

const userSchema = new mongoose.Schema({
   firstName: String,
   lastName: String,
   email: String,
   username: String,
   password: String
});

const User = mongoose.model("User", userSchema);

module.exports = User;
```

---

## 🔹 Importance

1. Enables CRUD operations
2. Connects schema to database
3. Validates data
4. Provides abstraction
5. Improves maintainability

---

## 🔹 Flow

```mermaid
flowchart LR
    A[Schema] --> B[Model Registration]
    B --> C[MongoDB Collection]
```

---

## ✅ Conclusion

Model registration is essential for database interaction.

---

# ✅ Question 32 (10 Marks)

## CRUD Operations on User Collection Using Mongoose

---

Collection: `users`

---

## 🔹 a) Insert Using save()

```js
const user = new User({
   firstName: "Amit",
   lastName: "Kumar",
   email: "amit@gmail.com",
   username: "johndoe",
   password: "12345"
});

user.save();
```

---

## 🔹 b) Find Users with username = "johndoe"

```js
User.find({ username: "johndoe" });
```

---

## 🔹 c) Update User Email

```js
User.updateOne(
   { username: "johndoe" },
   { email: "newmail@gmail.com" }
);
```

---

## 🔹 d) Delete User by _id

```js
User.deleteOne({ _id: "65ab2134f" });
```

---

## 🔹 CRUD Diagram

```mermaid
flowchart LR
    A[Create] --> B[Read]
    B --> C[Update]
    C --> D[Delete]
```

---

## 🔹 Explanation

Mongoose methods simplify database operations.

---

## ✅ Conclusion

CRUD operations help manage user records.

---

# ✅ Question 33 (4 Marks)

## Default Values and Schema Modifiers in Mongoose

---

## 🔹 Definition

Default values automatically assign values.
Modifiers change data format.

---

## 🔹 Example

```js
const schema = new mongoose.Schema({
   name: String,
   created: {
     type: Date,
     default: Date.now
   },
   username: {
     type: String,
     trim: true,
     uppercase: true
   }
});
```

---

## 🔹 Types of Modifiers

| Modifier  | Function          |
| --------- | ----------------- |
| trim      | Remove spaces     |
| lowercase | Convert lowercase |
| uppercase | Convert uppercase |

---

## 🔹 Benefits

* Data consistency
* Automatic formatting
* Reduced errors

---

## ✅ Conclusion

Defaults and modifiers improve data quality.

---

# ✅ Question 34 (4 Marks)

## Predefined Modifiers (trim, uppercase)

---

## 🔹 Definition

Modifiers automatically format data before saving.

---

## 🔹 Example

```js
const schema = new mongoose.Schema({
   username: {
     type: String,
     trim: true,
     uppercase: true
   }
});
```

---

## 🔹 Working

Input: `"  john "`
Stored: `"JOHN"`

---

## 🔹 Advantages

1. Removes spaces
2. Standardizes format
3. Improves validation

---

## ✅ Conclusion

Modifiers maintain uniform data.

---

# ✅ Question 35 (5 Marks)

## Advantages of Mongoose Schemas over Schemaless MongoDB

---

## 🔹 Comparison

| Feature    | MongoDB | Mongoose |
| ---------- | ------- | -------- |
| Schema     | No      | Yes      |
| Validation | No      | Yes      |
| Defaults   | No      | Yes      |
| Modifiers  | No      | Yes      |

---

## 🔹 Advantages

1. Data validation
2. Better structure
3. Reduced errors
4. Reusable models
5. Cleaner code

---

## 🔹 Diagram

```mermaid
flowchart LR
    A[MongoDB] --> B[Flexible]
    A --> C[No Validation]
    D[Mongoose] --> E[Structured]
    D --> F[Validated]
```

---

## ✅ Conclusion

Schemas improve reliability.

---

# ✅ Question 36 (4 Marks)

## Custom Getter Modifier (prepend http://)

---

## 🔹 Definition

Getter modifies data when retrieved.

---

## 🔹 Example

```js
const schema = new mongoose.Schema({
   website: {
     type: String,
     get: function(url) {
       return "http://" + url;
     }
   }
});
```

---

## 🔹 Output

Stored: `google.com`
Displayed: `http://google.com`

---

## 🔹 Benefits

* Consistent output
* Better formatting

---

## ✅ Conclusion

Getters format output data.

---

# ✅ Question 37 (4 Marks)

## Advanced Querying Using find() with Projection

---

## 🔹 Query

```js
User.find({}, "firstName lastName")
    .limit(10)
    .skip(0)
    .sort({ firstName: 1 });
```

---

## 🔹 Explanation

| Method  | Purpose    |
| ------- | ---------- |
| find()  | Fetch data |
| limit() | Restrict   |
| skip()  | Ignore     |
| sort()  | Order      |

---

## 🔹 Flow

```mermaid
flowchart LR
    A[Find] --> B[Project]
    B --> C[Limit]
    C --> D[Sort]
```

---

## ✅ Conclusion

Advanced queries improve data retrieval.

---

# ✅ Question 38 (5 Marks)

## Student Schema with Default, Getter & Setter

---

Fields: name, rollNo, course, marks

---

## 🔹 Schema

```js
const studentSchema = new mongoose.Schema({
   name: String,

   rollNo: {
     type: String,
     set: v => "Roll-" + v
   },

   course: String,

   marks: {
     type: Number,
     get: v => v + " marks"
   },

   created: {
     type: Date,
     default: Date.now
   }
});
```

---

## 🔹 Working

| Input | Stored   | Displayed |
| ----- | -------- | --------- |
| 101   | Roll-101 | -         |
| 85    | 85       | 85 marks  |

---

## 🔹 Diagram

```mermaid
flowchart LR
    A[Input] --> B[Setter]
    B --> C[Database]
    C --> D[Getter]
    D --> E[Output]
```

---

## ✅ Conclusion

Custom getters and setters enhance data control.

---

Excellent 👍 I will now complete the **remaining Unit–III long-answer Mongoose design questions (10 Marks)** in full **exam-oriented format**, with headings, code, Mermaid diagrams, and **no shrinking**.

All content is based on **Unit–III question bank** .

---

# 📘 UNIT–III (Part–7)

## Advanced Mongoose Design Questions (10 Marks)

---

# ✅ Question 39 (10 Marks)

## Student Schema with Queries (Marks Update & Projection)

---

### Fields:

name, rollNo, course, marks

---

## 🔹 a) Schema Design

```js
const mongoose = require("mongoose");

const studentSchema = new mongoose.Schema({

   name: String,

   rollNo: {
     type: String,
     set: v => "Roll-" + v
   },

   course: String,

   marks: {
     type: Number,
     get: v => v + " marks"
   },

   created: {
     type: Date,
     default: Date.now
   }

});

const Student = mongoose.model("Student", studentSchema);
```

---

## 🔹 b) Increase Marks by 5 (MCA Students)

```js
Student.updateMany(
   { course: "MCA" },
   { $inc: { marks: 5 } }
);
```

---

## 🔹 c) Find Students with Marks > 80 (Projection)

```js
Student.find(
   { marks: { $gt: 80 } },
   { name: 1, marks: 1, _id: 0 }
);
```

---

## 🔹 Flow Diagram

```mermaid
flowchart LR
    A[Input] --> B[Schema]
    B --> C[Database]
    C --> D[Query]
    D --> E[Result]
```

---

## 🔹 Explanation

* `$inc` increases value
* `find()` projects fields
* Getters format output

---

## ✅ Conclusion

Schema with queries enables academic data management.

---

# ✅ Question 40 (10 Marks)

## Employee Schema with Salary Operations

---

### Fields:

empName, empId, department, salary

---

## 🔹 Schema Design

```js
const employeeSchema = new mongoose.Schema({

   empName: String,

   empId: {
     type: String,
     set: v => "EMP-" + v
   },

   department: {
     type: String,
     default: "General"
   },

   salary: {
     type: Number,
     get: v => v + " INR"
   }

});

const Employee = mongoose.model("Employee", employeeSchema);
```

---

## 🔹 Increase Salary by 10% (IT Dept)

```js
Employee.updateMany(
   { department: "IT" },
   { $mul: { salary: 1.1 } }
);
```

---

## 🔹 Find Salary > 60000

```js
Employee.find(
   { salary: { $gt: 60000 } },
   { empName: 1, salary: 1, _id: 0 }
);
```

---

## 🔹 Diagram

```mermaid
flowchart LR
    A[Employee Input] --> B[Setter]
    B --> C[DB]
    C --> D[Getter]
```

---

## ✅ Conclusion

Employee schema supports payroll systems.

---

# ✅ Question 41 (10 Marks)

## Course Schema with Duration Queries

---

### Fields:

title, duration, instructor

---

## 🔹 Schema

```js
const courseSchema = new mongoose.Schema({

   title: {
     type: String,
     set: v => "CRS-" + v
   },

   duration: {
     type: Number,
     default: 4,
     get: v => v + " weeks"
   },

   instructor: String
});

const Course = mongoose.model("Course", courseSchema);
```

---

## 🔹 Increase Duration (Dr. Kumar)

```js
Course.updateMany(
   { instructor: "Dr. Kumar" },
   { $inc: { duration: 2 } }
);
```

---

## 🔹 Find Duration ≥ 6

```js
Course.find(
   { duration: { $gte: 6 } },
   { title: 1, duration: 1, _id: 0 }
);
```

---

## 🔹 Flow

```mermaid
flowchart LR
    A[Course] --> B[Setter]
    B --> C[DB]
    C --> D[Getter]
```

---

## ✅ Conclusion

Course schema manages academic schedules.

---

# ✅ Question 42 (10 Marks)

## Patient Schema with Update & Projection

---

### Fields:

name, patientId, disease, doctor

---

## 🔹 Schema

```js
const patientSchema = new mongoose.Schema({

   name: String,

   patientId: {
     type: String,
     set: v => "PT-" + v
   },

   disease: {
     type: String,
     get: v => v + " treated"
   },

   doctor: {
     type: String,
     default: "Not Assigned"
   }

});

const Patient = mongoose.model("Patient", patientSchema);
```

---

## 🔹 Update Doctor (Flu Patients)

```js
Patient.updateMany(
   { disease: "Flu" },
   { doctor: "Dr. Mehta" }
);
```

---

## 🔹 Find Covid Patients

```js
Patient.find(
   { disease: "Covid" },
   { name: 1, doctor: 1, _id: 0 }
);
```

---

## 🔹 Diagram

```mermaid
flowchart LR
    A[Patient Input] --> B[Setter]
    B --> C[DB]
    C --> D[Getter]
```

---

## ✅ Conclusion

Patient schema supports hospital systems.

---

# ✅ Question 43 (10 Marks)

## Cart Schema with Update Queries

---

### Fields:

userId, items, totalAmount

---

## 🔹 Schema

```js
const cartSchema = new mongoose.Schema({

   userId: {
     type: String,
     set: v => "CART-" + v
   },

   items: [String],

   totalAmount: {
     type: Number,
     default: 0,
     get: v => v + " INR"
   }

});

const Cart = mongoose.model("Cart", cartSchema);
```

---

## 🔹 Increase Amount (+500 for Laptop)

```js
Cart.updateMany(
   { items: "Laptop" },
   { $inc: { totalAmount: 500 } }
);
```

---

## 🔹 Find Carts > 50000

```js
Cart.find(
   { totalAmount: { $gt: 50000 } },
   { userId: 1, totalAmount: 1, _id: 0 }
);
```

---

## 🔹 Working Flow

```mermaid
flowchart LR
    A[Cart Input] --> B[Setter]
    B --> C[DB]
    C --> D[Getter]
```

---

## ✅ Conclusion

Cart schema manages online transactions.

---

# 🎉 UNIT–III COMPLETE

You now have:

✅ MongoDB Basics
✅ Aggregation
✅ Indexing
✅ Mongoose CRUD
✅ Getters/Setters
✅ Long Design Questions

All in **exam format**.

---

Would you like me to now prepare **Unit–IV** in the same format?

