# Online Shopping Application (Java)

A console shopping app in Java, about 2,900 lines, built to practise object-oriented design.

## What it does

**Customers** can:
- sign up and log in
- browse products
- add to and remove from a cart and a wishlist
- place orders and pay by credit card or in-app payment
- edit their profile

**Admins** (user, product, category and order managers) can create, read, update and delete users, products and categories.

## How it's built

| Concept | Where |
|---|---|
| Abstract class and inheritance | `User` → `Customer`, `Admin` |
| Interfaces | `CRUDOperations`, `PaymentMethod` |
| Polymorphism | `CreditCardPayment`, `ApplicationPayment` |
| Enums | `Gender`, `OrderStatus` |
| Encapsulation | `Product`, `Category`, `Cart`, `Order` |

All data lives in memory in a `Database` class while the program runs. Nothing is saved to disk. Demo admin accounts are created in code at startup.

## Run it

```bash
javac Main.java
java Main
```

## Built with

Java (standard library only)
