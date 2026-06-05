# 📚 Database Module 11 — বিস্তারিত Concepts গাইড

> **লক্ষ্য:** একবার পড়লেই সব মনে পড়ে যাবে।
> প্রতিটি concept → বাংলা ব্যাখ্যা → real-life analogy → উদাহরণ।

---

## 11-1: Database And Data Vs Information

### 🔵 বাংলা ব্যাখ্যা

**Data** = Raw, unprocessed facts। একা কোনো মানে নেই।
**Information** = Data process করার পর যা অর্থবহ হয়।
**Database** = Organized ভাবে data store করার system।
**DBMS** = Database Manage করার Software (MySQL, PostgreSQL, MongoDB)।

**Real-life analogy:**
```
Data        = একটা খাতায় এলোমেলো সংখ্যা: 01712345678, 500, রাহেলা
Information = রাহেলা ৳500 টাকার order দিয়েছে, ফোন: 01712345678

Data        = চাল, ডাল, মরিচ (কাঁচামাল)
Information = রান্না করা খাবার (অর্থবহ ফলাফল)
```

### 📊 Real Project Example

```
E-Commerce-এ Data vs Information:

Raw Data (আলাদা আলাদা কোনো মানে নেই):
  01712345678
  120000
  2024-01-15
  রাহেলা আক্তার

Information (একসাথে অর্থবহ):
  "রাহেলা আক্তার (01712345678) ২০২৪ সালের ১৫ জানুয়ারি
   ১,২০,০০০ টাকার একটি product কিনেছেন।"
```

**Database কেন দরকার:**
```
❌ Without Database:
  - Data এলোমেলো থাকে
  - খুঁজে পাওয়া কঠিন
  - একই data বারবার লেখা হয়
  - Update করলে সব জায়গায় করতে হয়

✅ With Database:
  - Data organized ও structured
  - SQL দিয়ে সহজে খোঁজা যায়
  - একজায়গায় থাকে, সব জায়গায় update হয়
  - Multiple users একসাথে access করতে পারে
```

**DBMS-এর কাজ:**
```
User/Application
      │
      ▼
   DBMS (MySQL / PostgreSQL)
   ├── Query Processing    → SQL বোঝে ও চালায়
   ├── Storage Management → Disk-এ data রাখে
   ├── Security           → কে কী দেখতে পাবে
   ├── Concurrency        → একসাথে অনেকে access
   └── Recovery           → Crash হলেও data safe
      │
      ▼
  Physical Storage (Hard Disk)
```

---

## 11-2: Why File Systems Fail

### 🔵 বাংলা ব্যাখ্যা

Database আসার আগে সব data `.txt` বা `.csv` file-এ রাখা হতো। এই approach-এ অনেক সমস্যা ছিল।

**Real-life analogy:**
```
File System = হাতে লেখা খাতা
Database    = Computer-এ spreadsheet

দোকানের হিসাব:
  খাতায় রাখলে → বারবার লিখতে হয়, ভুল হয়, হারিয়ে যায়
  Database-এ   → একবার লেখো, সব জায়গায় update হয়
```

### 📊 Real Project Example — File System-এর সমস্যাগুলো

**সমস্যা ১: Data Redundancy (একই data বারবার)**
```
orders.txt:
  OrderID, CustomerName, CustomerPhone, CustomerCity, ProductName, Price
  1001, রাহেলা আক্তার, 01712345678, ঢাকা, iPhone 15, 120000
  1002, রাহেলা আক্তার, 01712345678, ঢাকা, Case, 500      ← রাহেলার info আবার!
  1003, রাহেলা আক্তার, 01712345678, ঢাকা, Charger, 1200  ← আবারও!

সমস্যা:
  - Storage নষ্ট হচ্ছে
  - রাহেলার phone বদলালে সব line update করতে হবে
```

**সমস্যা ২: Data Inconsistency (ভুল/আলাদা data)**
```
customers.txt:   রাহেলা আক্তার, 01712345678
orders.txt:      রাহেলা আক্তার, 01799999999  ← phone আলাদা! কোনটা সঠিক?

→ কেউ এক জায়গায় update করেছে, আরেক জায়গায় করেনি
```

**সমস্যা ৩: Data Isolation (data ছড়িয়ে ছিটিয়ে)**
```
customers.txt   → customer info
orders.txt      → order info
products.txt    → product info

"রাহেলার সব orders-এর total কত?"
→ তিনটা file একসাথে পড়তে হবে, নিজে code লিখতে হবে
→ Database হলে একটা SQL query-ই যথেষ্ট!
```

**সমস্যা ৪: Concurrency Problem (একসাথে দুজন লিখলে)**
```
দুজন cashier একসাথে stock update করছে:
  Cashier A পড়লো: iPhone stock = 10
  Cashier B পড়লো: iPhone stock = 10
  Cashier A লিখলো: stock = 9  (একটা বিক্রি)
  Cashier B লিখলো: stock = 9  (আরেকটা বিক্রি)

  আসল stock হওয়া উচিত ছিল: 8
  File system দিলো: 9  ← ভুল!
```

**সমস্যা ৫: Security (সবাই সব দেখতে পায়)**
```
File System: যে file পড়তে পারে, সে সব data দেখতে পায়
Database:    Employee শুধু তার department-এর data দেখতে পারবে
             Salary শুধু HR দেখতে পারবে
             → Role-based access control সম্ভব
```

**Database কীভাবে এই সমস্যা সমাধান করে:**
```
Redundancy   → Normalization (এক জায়গায় একবার রাখো)
Inconsistency → Foreign Key Constraint (reference সবসময় valid)
Isolation    → SQL JOIN (সব table একসাথে query)
Concurrency  → Transaction & Locking (একসাথে নিরাপদ write)
Security     → User Roles & Privileges
```

---

## 11-3: Types Of Database Models

### 🔵 বাংলা ব্যাখ্যা

Database-এ data কীভাবে সাজানো হবে তার উপর ভিত্তি করে বিভিন্ন model আছে।

**Real-life analogy:**
```
Hierarchical = পারিবারিক গাছ (বাবা → সন্তান → নাতি)
Network      = রাস্তার মানচিত্র (যেকোনো জায়গা থেকে যেকোনো জায়গায়)
Relational   = Excel spreadsheet (table-এ row ও column)
NoSQL        = WhatsApp message (যেকোনো format)
```

### 📊 চারটি মূল Database Model

**১. Hierarchical Model (১৯৬০s)**
```
         Company
            │
     ┌──────┴──────┐
  Department A   Department B
     │                │
  ┌──┴──┐          ┌──┴──┐
 Emp1  Emp2       Emp3  Emp4

সুবিধা:  দ্রুত read (parent→child জানা থাকলে)
অসুবিধা: Child-এর দুটো Parent থাকতে পারে না
উদাহরণ: IBM IMS, Windows Registry
```

**২. Network Model (১৯৬০-৭০s)**
```
  Product ──── Order ──── Customer
     │            │
  Category     Payment

সুবিধা:  Many-to-many relationship সম্ভব
অসুবিধা: জটিল, navigate করা কঠিন
উদাহরণ: IDS, IDMS
```

**৩. Relational Model (১৯৭০s — আজও সবচেয়ে popular) ✅**
```
customers table:          orders table:
┌─────┬────────┬───────┐  ┌─────┬─────────┬────────┐
│ id  │ name   │ phone │  │ id  │ cust_id │ total  │
├─────┼────────┼───────┤  ├─────┼─────────┼────────┤
│ 1   │ রাহেলা │ 0171..│  │ 101 │ 1       │ 120000 │
│ 2   │ তানভীর │ 0181..│  │ 102 │ 2       │ 5000   │
└─────┴────────┴───────┘  └─────┴─────────┴────────┘

সুবিধা:  Simple, SQL দিয়ে query, ACID guarantee
উদাহরণ: MySQL, PostgreSQL, Oracle, SQL Server
```

**৪. NoSQL Model (২০০০s)**
```
Document (MongoDB):
{
  "_id": "1",
  "name": "রাহেলা",
  "orders": [
    { "id": 101, "total": 120000 },
    { "id": 102, "total": 5000 }
  ]
}

Key-Value (Redis):      "user:1" → { name: "রাহেলা" }
Column (Cassandra):     Sensor data, time-series
Graph (Neo4j):          Social networks, recommendations

সুবিধা:  Flexible schema, Horizontal scaling
উদাহরণ: MongoDB, Redis, Cassandra, Neo4j
```

**কখন কোনটা ব্যবহার করবে:**
```
Relational (SQL) → Banking, E-commerce, ERP (structured, consistent data)
Document (NoSQL) → CMS, Catalogs (flexible schema)
Key-Value        → Cache, Session (দ্রুত read/write)
Graph            → Social network, Fraud detection
```

---

## 11-4: The Anatomy Of A Table Or Relation

### 🔵 বাংলা ব্যাখ্যা

Relational Database-এ data **Table** (বা Relation) আকারে থাকে। Table-এর প্রতিটি অংশের নির্দিষ্ট নাম আছে।

**Real-life analogy:**
```
Table = Excel spreadsheet
  Row    = একটি ছাত্রের পুরো তথ্য
  Column = একটি নির্দিষ্ট তথ্য (নাম/বয়স/রোল)
  Cell   = একটি নির্দিষ্ট ছাত্রের নির্দিষ্ট তথ্য
```

### 📊 Real Project Example

**customers table-এর Anatomy:**

```
        ← Relation/Table Name → "customers"

        Attributes (Columns)
        ↓        ↓       ↓        ↓
┌─────────────┬──────────────┬──────────────┬──────────┐
│ customer_id │     name     │    email     │  phone   │  ← Header Row (Schema)
├─────────────┼──────────────┼──────────────┼──────────┤
│      1      │ রাহেলা আক্তার│ r@email.com  │ 0171...  │  ← Tuple (Row/Record)
│      2      │ তানভীর হোসেন │ t@email.com  │ 0181...  │  ← Tuple (Row/Record)
│      3      │ সুমাইয়া বেগম │ s@email.com  │ 0191...  │  ← Tuple (Row/Record)
└─────────────┴──────────────┴──────────────┴──────────┘
       ↑              ↑
  Domain: Integer   Domain: String (VARCHAR)
```

**গুরুত্বপূর্ণ শব্দগুলো:**
```
Formal Name      │ Common Name  │ উদাহরণ
─────────────────┼──────────────┼──────────────────────────
Relation         │ Table        │ customers, orders, products
Tuple            │ Row / Record │ একজন customer-এর সব তথ্য
Attribute        │ Column       │ name, email, phone
Domain           │ Data Type    │ INTEGER, VARCHAR(100), DATE
Degree           │ Column Count │ customers-এ 4টি column → Degree 4
Cardinality      │ Row Count    │ 1000 জন customer → Cardinality 1000
```

**Table-এর নিয়মগুলো (Relational Rules):**
```
✅ প্রতিটি cell-এ একটিমাত্র value (Atomic)
✅ প্রতিটি column-এর একটি unique নাম
✅ একই table-এ duplicate row থাকবে না
✅ Row-এর order matter করে না
✅ Column-এর order matter করে না

❌ একটি cell-এ একাধিক phone: "0171..., 0181..." → Wrong!
❌ দুটো একই row → Wrong!
```

**E-Commerce-এর সব Tables:**
```sql
-- customers: কারা কিনছে
CREATE TABLE customers (
    customer_id INT,
    name        VARCHAR(100),
    email       VARCHAR(100),
    phone       VARCHAR(15),
    address     TEXT
);

-- products: কী বিক্রি হচ্ছে
CREATE TABLE products (
    product_id  INT,
    name        VARCHAR(200),
    price       DECIMAL(10,2),
    stock       INT,
    category_id INT
);

-- orders: কে কী কিনলো
CREATE TABLE orders (
    order_id    INT,
    customer_id INT,
    order_date  DATE,
    status      VARCHAR(20)
);
```

---

## 11-5: Keys In Databases: Super Key

### 🔵 বাংলা ব্যাখ্যা

**Key** = Table-এ একটি row কে uniquely identify করার উপায়।

**Super Key** = এক বা একাধিক column-এর যেকোনো combination যেটা দিয়ে প্রতিটি row uniquely identify করা যায়।

**Real-life analogy:**
```
Table = দেশের সব মানুষ
Super Key = যেকোনো combination যেটা দিয়ে একজন মানুষকে চেনা যায়:

  { NID }                          → Unique ✅ (Super Key)
  { NID, নাম }                     → Unique ✅ (Super Key)
  { NID, নাম, ঠিকানা }             → Unique ✅ (Super Key)
  { NID, নাম, ঠিকানা, ফোন }        → Unique ✅ (Super Key)
  { ফোন }                          → Unique ✅ (Super Key, যদি সবার আলাদা)
  { নাম }                          → ❌ Not Unique (একই নামের দুজন থাকতে পারে)
```

### 📊 Real Project Example

**customers table:**
```
┌─────────────┬──────────────────┬───────────────────┬─────────────┐
│ customer_id │       name       │       email       │    phone    │
├─────────────┼──────────────────┼───────────────────┼─────────────┤
│      1      │ রাহেলা আক্তার    │ rahela@email.com  │ 01712345678 │
│      2      │ তানভীর হোসেন    │ tanvir@email.com  │ 01812345678 │
│      3      │ রাহেলা আক্তার    │ rahela2@email.com │ 01912345678 │
└─────────────┴──────────────────┴───────────────────┴─────────────┘
```

**এই table-এর সব Super Key খোঁজা:**
```
Single Column:
  { customer_id }  → 1, 2, 3 — সব আলাদা ✅ Super Key
  { email }        → সব আলাদা ✅ Super Key
  { phone }        → সব আলাদা ✅ Super Key
  { name }         → "রাহেলা আক্তার" দুইবার ❌ NOT a Key

Two Columns:
  { customer_id, name }   → ✅ Super Key (customer_id already unique)
  { customer_id, email }  → ✅ Super Key
  { customer_id, phone }  → ✅ Super Key
  { email, phone }        → ✅ Super Key
  { name, email }         → ✅ Super Key (email makes it unique)
  { name, phone }         → ✅ Super Key (phone makes it unique)

Three Columns:
  { customer_id, name, email } → ✅ Super Key
  { customer_id, name, phone } → ✅ Super Key
  ... (সব combination যেখানে অন্তত একটি unique column আছে)

মোট Super Key: অনেক! (সব valid combination)
```

**Super Key-এর মূল কথা:**
```
যেকোনো Super Key দিয়ে যেকোনো row খুঁজে পাওয়া যাবে।
কিন্তু অনেক Super Key redundant — extra column আছে যেগুলো ছাড়াও হতো।

{ customer_id, name, email, phone } → Super Key ✅
কিন্তু name ও phone না থাকলেও customer_id দিয়ে চেনা যেত।
→ এই Super Key-টা "minimal" না।

Minimal Super Key = Candidate Key (পরের section-এ)
```

---

## 11-6: Candidate Keys, Subsets & Proper Subsets Explained

### 🔵 বাংলা ব্যাখ্যা

**Candidate Key** = Minimal Super Key।
অর্থাৎ এমন Super Key যেখান থেকে কোনো column বাদ দিলে আর Unique থাকবে না।

**Subset ও Proper Subset:**
```
Set A = {1, 2, 3}

Subset:
  {1, 2, 3} → A-এর subset (নিজেও নিজের subset)
  {1, 2}    → A-এর subset
  {3}        → A-এর subset
  {}         → A-এর subset (empty set)

Proper Subset (নিজে বাদে):
  {1, 2}    → A-এর proper subset ✅
  {3}        → A-এর proper subset ✅
  {1, 2, 3} → A-এর proper subset ❌ (নিজেই নিজের proper subset না)
```

**Real-life analogy:**
```
Super Key   = সব চাবির bunch (সব দিয়েই দরজা খোলে, কিন্তু অনেক চাবি অদরকারী)
Candidate Key = শুধু দরকারী চাবিগুলো (minimum চাবি যেটা দিয়ে দরজা খোলে)
```

### 📊 Real Project Example

**customers table থেকে Candidate Key বের করা:**
```
customers:
  customer_id, name, email, phone

Super Key থেকে Candidate Key:

{ customer_id } → Super Key।
  Proper subset: {} → Empty set, uniqueness নেই।
  তাই { customer_id } থেকে কিছু বাদ দেওয়া যাচ্ছে না।
  → CANDIDATE KEY ✅

{ email } → Super Key।
  Proper subset: {} → Empty set, uniqueness নেই।
  → CANDIDATE KEY ✅

{ phone } → Super Key।
  Proper subset: {} → Empty set, uniqueness নেই।
  → CANDIDATE KEY ✅

{ customer_id, email } → Super Key।
  Proper subset: { customer_id } → এটাও Super Key!
  মানে email বাদ দিলেও হয়।
  → NOT a Candidate Key ❌ (minimal না)

{ name } → NOT a Super Key (duplicate নাম থাকতে পারে)
  → NOT a Candidate Key ❌

Candidate Keys: { customer_id }, { email }, { phone }
```

**orders table থেকে Candidate Key:**
```
orders:
  order_id, customer_id, order_date, status

{ order_id } → প্রতিটি order unique → CANDIDATE KEY ✅

{ customer_id } → একজন customer অনেক order দিতে পারে → NOT unique ❌
{ order_date }  → একই দিনে অনেক order → NOT unique ❌
{ customer_id, order_date } → একজন একদিনে একটাই order?
                               না, একাধিক হতে পারে → NOT unique ❌

Candidate Key: { order_id }
```

**Minimality Test (Candidate Key যাচাই করার নিয়ম):**
```
Step 1: Super Key কিনা যাচাই করো (কোনো duplicate নেই?)
Step 2: প্রতিটি proper subset-ও কি Super Key?
          → হ্যাঁ হলে: Candidate Key না (আরও ছোট করা যায়)
          → না হলে: Candidate Key ✅
```

---

## 11-7: Primary, Alternate, Simple And Composite Keys

### 🔵 বাংলা ব্যাখ্যা

Candidate Key-গুলো থেকে একটা বেছে নেওয়া হয় **Primary Key** হিসেবে। বাকিগুলো হয় **Alternate Key**।

**Real-life analogy:**
```
তোমার কাছে দুটো পরিচয়পত্র:
  NID Card    → Candidate Key
  Passport    → Candidate Key

Government সিদ্ধান্ত নিলো NID দিয়েই সব কাজ হবে:
  NID      → Primary Key (chosen)
  Passport → Alternate Key (valid কিন্তু primary হিসেবে use হচ্ছে না)
```

### 📊 Real Project Example

**Primary Key:**
```
customers table:
  Candidate Keys: { customer_id }, { email }, { phone }

  Primary Key হিসেবে { customer_id } বেছে নিলাম।
  কারণ:
    ✅ সংখ্যা, তাই fast index
    ✅ কখনো বদলায় না (email বা phone বদলাতে পারে)
    ✅ ছোট size → JOIN দ্রুত হয়

  → customer_id = PRIMARY KEY
  → email, phone = ALTERNATE KEY (Unique, কিন্তু PK না)

SQL:
  CREATE TABLE customers (
      customer_id INT          PRIMARY KEY,  -- Primary Key
      name        VARCHAR(100) NOT NULL,
      email       VARCHAR(100) UNIQUE,       -- Alternate Key
      phone       VARCHAR(15)  UNIQUE        -- Alternate Key
  );
```

**Simple Key vs Composite Key:**
```
Simple Key = একটিমাত্র column দিয়ে গঠিত Key
  customers.customer_id → Simple Primary Key ✅
  products.product_id   → Simple Primary Key ✅

Composite Key = একাধিক column মিলে গঠিত Key
  → কোনো single column unique নয়, কিন্তু মিলে unique হয়

উদাহরণ — order_items table:
  একটি order-এ একই product একবারের বেশি থাকতে পারে না।
  order_id একা unique না (একটি order-এ অনেক item)
  product_id একা unique না (অনেক order-এ একই product)
  কিন্তু (order_id + product_id) মিলে unique ✅

  CREATE TABLE order_items (
      order_id   INT,
      product_id INT,
      quantity   INT,
      unit_price DECIMAL(10,2),
      PRIMARY KEY (order_id, product_id)  -- Composite Primary Key
  );

order_items data:
  order_id │ product_id │ quantity
  ─────────┼────────────┼─────────
  101      │ P01        │ 2         ← (101, P01) unique ✅
  101      │ P02        │ 1         ← (101, P02) unique ✅
  102      │ P01        │ 3         ← (102, P01) unique ✅
  101      │ P01        │ 5         ← ❌ DUPLICATE! reject হবে
```

**সব Keys একসাথে:**
```
customers table-এ:
  customer_id  → Primary Key (Simple)
  email        → Alternate Key
  phone        → Alternate Key

order_items table-এ:
  (order_id, product_id) → Primary Key (Composite)

Key Summary:
  Super Key      → সব valid unique combination
  Candidate Key  → Minimal Super Keys
  Primary Key    → Chosen Candidate Key (একটিমাত্র)
  Alternate Key  → বাকি Candidate Keys
  Simple Key     → Single column Key
  Composite Key  → Multi column Key
```

---

## 11-8: Foreign Keys Explained

### 🔵 বাংলা ব্যাখ্যা

**Foreign Key (FK)** = অন্য table-এর Primary Key-এর reference।
দুটো table-এর মধ্যে **সম্পর্ক** তৈরি করে।

**Real-life analogy:**
```
customers table = ভোটার তালিকা (প্রতিটি মানুষের NID)
orders table    = ব্যাংক transaction (প্রতিটি লেনদেনে NID উল্লেখ)

orders-এর "customer_id" হলো customers-এর "customer_id"-এর reference।
→ Foreign Key নিশ্চিত করে: যে customer-এর নামে order, সে customer সত্যিই exists করে।
```

### 📊 Real Project Example

**Foreign Key ছাড়া সমস্যা:**
```
orders table-এ:
  order_id │ customer_id │ total
  ─────────┼─────────────┼───────
  101      │ 999         │ 5000   ← customer_id 999 কি আছে? জানার উপায় নেই!

→ "Orphan record" — যার parent নেই এমন data
→ Referential Integrity নষ্ট হয়
```

**Foreign Key দিয়ে সমাধান:**
```sql
-- Parent Table
CREATE TABLE customers (
    customer_id INT PRIMARY KEY,
    name        VARCHAR(100),
    email       VARCHAR(100) UNIQUE
);

-- Child Table (Foreign Key আছে)
CREATE TABLE orders (
    order_id    INT PRIMARY KEY,
    customer_id INT NOT NULL,
    order_date  DATE,
    total       DECIMAL(10,2),

    -- Foreign Key Constraint
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
);
```

**Foreign Key কী কী নিশ্চিত করে:**
```
১. Insert Restriction:
   INSERT INTO orders (order_id, customer_id) VALUES (101, 999);
   → ❌ Error! customer_id 999 customers table-এ নেই!

২. Delete Restriction:
   DELETE FROM customers WHERE customer_id = 1;
   → ❌ Error! orders table-এ customer_id=1 reference আছে!

৩. Update Restriction:
   UPDATE customers SET customer_id = 99 WHERE customer_id = 1;
   → ❌ Error! orders table affected হবে!
```

**ON DELETE / ON UPDATE Options:**
```sql
FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
    ON DELETE CASCADE    -- customer মুছলে তার সব orders-ও মুছবে
    ON DELETE SET NULL   -- customer মুছলে order-এর customer_id NULL হবে
    ON DELETE RESTRICT   -- customer মুছতে দেবে না (default)
    ON UPDATE CASCADE    -- customer_id বদলালে orders-এও বদলাবে
```

**E-Commerce-এর সব Foreign Key:**
```
orders.customer_id     → customers.customer_id
order_items.order_id   → orders.order_id
order_items.product_id → products.product_id
products.category_id   → categories.category_id
payments.order_id      → orders.order_id

সম্পর্কের diagram:
  categories ←── products ←── order_items ──→ orders ──→ customers
                                                  │
                                               payments
```

---

## 11-9: Database Design Process: Step-By-Step

### 🔵 বাংলা ব্যাখ্যা

একটি ভালো database design করা একটি step-by-step process। ভুল design করলে পরে সব কিছু ঠিক করা অনেক কঠিন।

**Real-life analogy:**
```
Database Design = বাড়ির নকশা করা

বাড়ি বানানোর আগে:
  Step 1: চাহিদা বোঝো (কতজন থাকবে, কী দরকার)
  Step 2: মোটামুটি নকশা (কটা ঘর, কোথায় কী)
  Step 3: বিস্তারিত নকশা (মাপ, উপকরণ)
  Step 4: নকশা দেখো, ভুল ঠিক করো
  Step 5: বাড়ি বানাও

Database-ও একইভাবে ধাপে ধাপে design করতে হয়।
```

### 📊 Real Project — E-Commerce Database Design

**Step 1: Requirements Analysis (চাহিদা বোঝো)**
```
প্রশ্ন করো:
  → কী কী entity আছে? (Customer, Product, Order...)
  → কে কার সাথে সম্পর্কিত?
  → কী কী তথ্য রাখতে হবে?
  → কী কী operation হবে? (search, buy, track)

E-Commerce Requirements:
  ✅ Customer register করতে পারবে
  ✅ Product browse ও search করতে পারবে
  ✅ Cart-এ add করে order দিতে পারবে
  ✅ Payment করতে পারবে
  ✅ Order track করতে পারবে
  ✅ Admin product add/edit করতে পারবে
```

**Step 2: Conceptual Design — ER Diagram**
```
Entities (জিনিসগুলো) চিহ্নিত করো:
  CUSTOMER, PRODUCT, ORDER, CATEGORY, PAYMENT

Relationships (সম্পর্কগুলো):
  CUSTOMER ─── places ──→ ORDER       (One-to-Many)
  ORDER    ─── contains → PRODUCT     (Many-to-Many)
  PRODUCT  ─── belongs  → CATEGORY    (Many-to-One)
  ORDER    ─── has      → PAYMENT     (One-to-One)

Attributes (তথ্যগুলো):
  CUSTOMER: id, name, email, phone, address
  PRODUCT:  id, name, price, stock, description
  ORDER:    id, date, status, total
  CATEGORY: id, name
  PAYMENT:  id, method, amount, status, date
```

**Step 3: Logical Design — Tables ও Keys নির্ধারণ**
```
Many-to-Many সম্পর্ক ভাঙো:
  ORDER ←→ PRODUCT (একটি order-এ অনেক product, একটি product অনেক order-এ)
  → Junction Table: ORDER_ITEMS (order_id, product_id, quantity, unit_price)

Primary Keys:
  customers:   customer_id (INT, AUTO_INCREMENT)
  products:    product_id  (INT, AUTO_INCREMENT)
  orders:      order_id    (INT, AUTO_INCREMENT)
  categories:  category_id (INT, AUTO_INCREMENT)
  order_items: (order_id, product_id) — Composite PK
  payments:    payment_id  (INT, AUTO_INCREMENT)

Foreign Keys:
  orders.customer_id     → customers.customer_id
  products.category_id   → categories.category_id
  order_items.order_id   → orders.order_id
  order_items.product_id → products.product_id
  payments.order_id      → orders.order_id
```

**Step 4: Physical Design — SQL লেখো**
```sql
-- ১. Parent tables আগে (যাদের FK নেই বা কম)
CREATE TABLE categories (
    category_id   INT          AUTO_INCREMENT PRIMARY KEY,
    name          VARCHAR(100) NOT NULL UNIQUE,
    description   TEXT
);

CREATE TABLE customers (
    customer_id   INT          AUTO_INCREMENT PRIMARY KEY,
    name          VARCHAR(100) NOT NULL,
    email         VARCHAR(100) NOT NULL UNIQUE,
    phone         VARCHAR(15)  UNIQUE,
    address       TEXT,
    created_at    TIMESTAMP    DEFAULT CURRENT_TIMESTAMP
);

-- ২. Child tables (FK আছে)
CREATE TABLE products (
    product_id    INT            AUTO_INCREMENT PRIMARY KEY,
    name          VARCHAR(200)   NOT NULL,
    price         DECIMAL(10,2)  NOT NULL CHECK (price > 0),
    stock         INT            NOT NULL DEFAULT 0 CHECK (stock >= 0),
    category_id   INT,
    FOREIGN KEY (category_id) REFERENCES categories(category_id)
);

CREATE TABLE orders (
    order_id      INT           AUTO_INCREMENT PRIMARY KEY,
    customer_id   INT           NOT NULL,
    order_date    TIMESTAMP     DEFAULT CURRENT_TIMESTAMP,
    status        VARCHAR(20)   DEFAULT 'pending',
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
);

-- ৩. Junction table (সবার পরে)
CREATE TABLE order_items (
    order_id      INT           NOT NULL,
    product_id    INT           NOT NULL,
    quantity      INT           NOT NULL CHECK (quantity > 0),
    unit_price    DECIMAL(10,2) NOT NULL,
    PRIMARY KEY (order_id, product_id),    -- Composite PK
    FOREIGN KEY (order_id)   REFERENCES orders(order_id),
    FOREIGN KEY (product_id) REFERENCES products(product_id)
);

CREATE TABLE payments (
    payment_id    INT           AUTO_INCREMENT PRIMARY KEY,
    order_id      INT           NOT NULL UNIQUE,
    method        VARCHAR(20)   NOT NULL,
    amount        DECIMAL(10,2) NOT NULL,
    status        VARCHAR(20)   DEFAULT 'pending',
    paid_at       TIMESTAMP,
    FOREIGN KEY (order_id) REFERENCES orders(order_id)
);
```

**Step 5: Sample Queries দিয়ে Test করো**
```sql
-- রাহেলার সব orders:
SELECT o.order_id, o.order_date, o.status
FROM orders o
JOIN customers c ON o.customer_id = c.customer_id
WHERE c.email = 'rahela@email.com';

-- একটি order-এর সব items:
SELECT p.name, oi.quantity, oi.unit_price,
       (oi.quantity * oi.unit_price) AS subtotal
FROM order_items oi
JOIN products p ON oi.product_id = p.product_id
WHERE oi.order_id = 101;

-- সবচেয়ে বেশি বিক্রি হওয়া product:
SELECT p.name, SUM(oi.quantity) AS total_sold
FROM order_items oi
JOIN products p ON oi.product_id = p.product_id
GROUP BY p.product_id, p.name
ORDER BY total_sold DESC
LIMIT 5;
```

---

## 🗂️ Module Summary — সব একসাথে

```
Data vs Information (11-1)?
  Data = Raw facts, Information = Processed & meaningful
  DBMS = Database manage করার software

File System Problem (11-2)?
  Redundancy, Inconsistency, Isolation, Concurrency, Security
  → Database এই সব সমাধান করে

Database Models (11-3)?
  Hierarchical → Tree, Network → Graph
  Relational   → Table (✅ সবচেয়ে popular)
  NoSQL        → Flexible (Document, Key-Value, Graph)

Table Anatomy (11-4)?
  Relation=Table, Tuple=Row, Attribute=Column
  Domain=DataType, Degree=ColumnCount, Cardinality=RowCount

Super Key (11-5)?
  যেকোনো column combination যেটা দিয়ে row uniquely identify হয়
  অনেক redundant column থাকতে পারে

Candidate Key (11-6)?
  Minimal Super Key — কোনো column বাদ দিলে আর unique থাকে না
  একটি table-এ একাধিক Candidate Key থাকতে পারে

Primary & Other Keys (11-7)?
  Primary Key   = Chosen Candidate Key (একটাই)
  Alternate Key = বাকি Candidate Keys
  Simple Key    = Single column
  Composite Key = Multiple columns

Foreign Key (11-8)?
  অন্য table-এর PK reference করে
  Referential Integrity নিশ্চিত করে
  Parent table-এ না থাকলে Child-এ insert হবে না

Design Process (11-9)?
  Step 1: Requirements → কী দরকার?
  Step 2: ER Diagram  → Entities & Relationships
  Step 3: Logical     → Tables, PKs, FKs
  Step 4: Physical    → SQL লেখো
  Step 5: Test        → Query করে যাচাই করো
```

### 🗺️ Complete Key Hierarchy

```
সব possible unique combinations
            │
            ▼
        SUPER KEY
  (যেকোনো unique combination)
            │
     Minimal করলে
            ▼
     CANDIDATE KEY
  (Minimal Super Keys)
       │         │
  একটি বেছে   বাকিগুলো
  নাও           │
   │             ▼
   ▼        ALTERNATE KEY
PRIMARY KEY
   │
   └── অন্য table reference করলে → FOREIGN KEY
```

---

> 💡 **পরবর্তী কদম:** এই foundation শক্ত থাকলে এরপর SQL শেখা (SELECT, JOIN, GROUP BY), Normalization (1NF, 2NF, 3NF), এবং Index Optimization অনেক সহজ হবে!
