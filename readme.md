### MongoDB Commands for Aggregation and Logical Operations

This README provides a quick reference for common MongoDB commands, focusing on aggregation pipelines and logical query operators.

-----

### Aggregation Operations

The MongoDB **aggregation pipeline** is a powerful framework for processing data. It consists of a series of stages that transform documents as they pass through. The primary command is `db.collection.aggregate()`, which takes an array of stages.

#### `$match`

Filters documents to match a specified condition. This is often the first stage in a pipeline to reduce the number of documents to be processed.

**Syntax:**

```javascript
db.collection.aggregate([
  { $match: { <query> } }
])
```

**Example:** Find all sales of "electronics" with a price over 500.

```javascript
db.products.aggregate([
  { $match: { category: "electronics", price: { $gt: 500 } } }
])
```

#### `$group`

Groups documents by a specified field and performs aggregate calculations on each group.

**Syntax:**

```javascript
db.collection.aggregate([
  { $group: { _id: <expression>, <field>: { <accumulator> } } }
])
```

**Example:** Calculate the total sales for each product.

```javascript
db.orders.aggregate([
  { $group: { _id: "$product_name", total_sales: { $sum: "$quantity" } } }
])
```

#### `$project`

Reshapes documents by adding, removing, or renaming fields. You can use it to select specific fields and create new ones based on existing data.

**Syntax:**

```javascript
db.collection.aggregate([
  { $project: { <field>: <expression>, ... } }
])
```

**Example:** Display only the user's name and email, and exclude the `_id`.

```javascript
db.users.aggregate([
  { $project: { name: 1, email: 1, _id: 0 } }
])
```

#### `$sort`

Sorts documents by a specified field in ascending (`1`) or descending (`-1`) order.

**Syntax:**

```javascript
db.collection.aggregate([
  { $sort: { <field>: 1 | -1 } }
])
```

**Example:** Sort students by their average grade in descending order.

```javascript
db.students.aggregate([
  { $sort: { average_grade: -1 } }
])
```

#### `$limit` and `$unwind`

  * `$limit`: Restricts the number of documents passed to the next stage.
  * `$unwind`: Deconstructs an array field from the input documents, outputting one document for each element.

**Example:** Get the top 5 most popular tags.

```javascript
db.posts.aggregate([
  { $unwind: "$tags" },
  { $group: { _id: "$tags", count: { $sum: 1 } } },
  { $sort: { count: -1 } },
  { $limit: 5 }
])
```

-----

### Logical Operations

Logical operators are used to combine or modify query conditions. They are most commonly used in the `find()` method or within the `$match` aggregation stage.

#### `$and`

Joins query clauses with a logical AND. Documents must satisfy all conditions.

**Example:** Find employees who are in the "Sales" department and have a salary greater than 60000.

```javascript
db.employees.find({
  $and: [
    { department: "Sales" },
    { salary: { $gt: 60000 } }
  ]
})
```

*Note: For multiple conditions on different fields, `$and` is implicit and often not needed.*

#### `$or`

Joins query clauses with a logical OR. Documents must satisfy at least one of the conditions.

**Example:** Find users who are "active" or were last logged in before January 1, 2024.

```javascript
db.users.find({
  $or: [
    { status: "active" },
    { last_login: { $lt: new Date("2024-01-01T00:00:00Z") } }
  ]
})
```

#### `$not`

Inverts the effect of a query expression.

**Example:** Find products that do not have a price greater than 100.

```javascript
db.inventory.find({
  price: { $not: { $gt: 100 } }
})
```

#### `$nor`

Joins query clauses with a logical NOR. Documents must fail to match all the conditions. It's the opposite of `$or`.

**Example:** Find employees who are neither "Managers" nor in the "HR" department.

```javascript
db.employees.find({
  $nor: [
    { role: "Manager" },
    { department: "HR" }
  ]
})
```