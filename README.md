# Online Store Database Management System

## Project Overview

This project is a **MySQL-based Online Store Database Management System** designed to demonstrate relational database design, data integrity, transactions, foreign keys, constraints, and table partitioning.

The database manages customers, products, orders, and order details. It also includes a transaction-based purchasing process that checks product stock before completing an order.

## Objectives

The main objectives of this project are to:

* Design a relational database for an online store.
* Store and manage customer information.
* Manage products, prices, and available stock.
* Record customer orders and order details.
* Establish relationships between related tables.
* Apply data validation using SQL constraints.
* Demonstrate range partitioning.
* Use SQL transactions to maintain data consistency.
* Automatically reduce product stock after a successful purchase.
* Roll back a transaction when sufficient stock is unavailable.

## Database Structure

The project contains four main tables:

### 1. Customers

Stores information about customers.

| Column     | Description                     |
| ---------- | ------------------------------- |
| CustomerID | Unique customer identifier      |
| FirstName  | Customer's first name           |
| LastName   | Customer's last name            |
| Email      | Customer's unique email address |
| Phone      | Customer's phone number         |

The `CustomerID` column is the primary key.

### 2. Products

Stores information about products available in the store.

| Column        | Description                            |
| ------------- | -------------------------------------- |
| ProductID     | Unique product identifier              |
| ProductName   | Name of the product                    |
| Price         | Product price                          |
| StockQuantity | Number of products currently available |

The database ensures that product prices are greater than zero and stock quantities cannot be negative.

### 3. Orders

Stores information about customer purchases.

| Column      | Description                   |
| ----------- | ----------------------------- |
| OrderID     | Unique order identifier       |
| CustomerID  | Customer who placed the order |
| OrderDate   | Date the order was created    |
| TotalAmount | Total value of the order      |

`CustomerID` is a foreign key referencing the `Customers` table.

The `Orders` table also uses **range partitioning based on the year of `OrderDate`**.

### 4. OrderDetails

Stores the individual products included in each order.

| Column        | Description                         |
| ------------- | ----------------------------------- |
| OrderDetailID | Unique order-detail identifier      |
| OrderID       | Related order                       |
| ProductID     | Purchased product                   |
| Quantity      | Number of units purchased           |
| Subtotal      | Total cost for the product quantity |

The table contains foreign keys connecting it to both `Orders` and `Products`.

## Database Relationships

The database follows a relational structure:

```text
Customers
    |
    | 1
    |
    | N
  Orders
    |
    | 1
    |
    | N
OrderDetails
    |
    | N
    |
    | 1
 Products
```

### Relationships

* One customer can have many orders.
* One order can contain many order details.
* One product can appear in many order details.
* `OrderDetails` connects products with orders.

## Data Integrity and Constraints

Several SQL constraints are implemented to maintain data quality.

### Primary Keys

Each table has a unique identifier:

* `CustomerID`
* `ProductID`
* `OrderID`
* `OrderDetailID`

### Foreign Keys

Foreign keys maintain relationships between tables:

* `Orders.CustomerID` → `Customers.CustomerID`
* `OrderDetails.OrderID` → `Orders.OrderID`
* `OrderDetails.ProductID` → `Products.ProductID`

### CHECK Constraints

The database validates important values.

Examples include:

* Phone numbers must contain between 10 and 15 digits.
* Product prices must be greater than zero.
* Stock quantities cannot be negative.
* Order totals must be greater than zero.
* Order quantities must be greater than zero.
* Subtotals must be greater than zero.

### UNIQUE Constraint

Customer email addresses must be unique to prevent duplicate customer accounts.

## Table Partitioning

The `Orders` table uses **RANGE partitioning** based on the year of the order date.

```sql
PARTITION BY RANGE (YEAR(OrderDate))
```

Two partitions are created:

* `p_before_2023` — orders before 2023.
* `p_2023_and_after` — orders from 2023 onward.

Partitioning can help organize large amounts of order data and improve query management.

## Transaction Processing

The project demonstrates a complete purchasing transaction.

The process follows these steps:

1. Start a transaction.
2. Specify the product, customer, and quantity.
3. Check the available product stock.
4. Retrieve the product price.
5. Calculate the subtotal.
6. Check whether sufficient stock is available.
7. Create a new order.
8. Retrieve the generated `OrderID`.
9. Add the purchased product to `OrderDetails`.
10. Reduce the product stock.
11. Commit the transaction if everything succeeds.
12. Roll back the transaction if there is insufficient stock.

### Transaction Logic

```text
START TRANSACTION
       |
       v
Check Product Stock
       |
       v
Is Stock Sufficient?
     /       \
   YES        NO
    |          |
    v          v
Create Order  ROLLBACK
    |
    v
Create Order Details
    |
    v
Reduce Product Stock
    |
    v
  COMMIT
```

## Sample Data

### Customers

Two sample customers are added:

* John Doe
* Mary Smith

### Products

Three products are added:

| Product |    Price | Initial Stock |
| ------- | -------: | ------------: |
| Laptop  | ₦250,000 |            10 |
| Phone   | ₦120,000 |             5 |
| Headset |  ₦15,000 |            20 |

The transaction purchases **2 Phones** for John Doe.

The calculation is:

```text
Phone Price = ₦120,000
Quantity = 2

Subtotal = ₦120,000 × 2
         = ₦240,000
```

After a successful transaction, the phone stock changes from:

```text
5 → 3
```



## Expected Outcome

After successfully executing the transaction:

* A new order is created for John Doe.
* The order total is ₦240,000.
* An order-detail record is created for two Phones.
* Phone stock is reduced from 5 to 3.
* The transaction is committed.

If the requested quantity is greater than the available stock, the transaction is rolled back and no order or stock modification is permanently recorded.

## Conclusion

This project demonstrates how SQL can be used to build and manage an online store database while maintaining **data integrity and consistency**.

The combination of relational tables, constraints, foreign keys, partitioning, and transaction management provides a practical example of how database systems can support real-world e-commerce operations.
