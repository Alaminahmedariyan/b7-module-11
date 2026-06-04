# 🚀 Module 11: Database Fundamentals & Relational Data Modeling

> Database-এর মূল ধারণা থেকে শুরু করে Relational Data Modeling, Keys, এবং Database Design Process পর্যন্ত সম্পূর্ণ গাইড।

---

## 📋 টপিক তালিকা

| # | টপিক | সময় |
|---|------|------|
| 11-1 | [Database And Data Vs Information](#11-1-database-and-data-vs-information) | 6 min |
| 11-2 | [Why File Systems Fail](#11-2-why-file-systems-fail) | 10 min |
| 11-3 | [Types Of Database Models](#11-3-types-of-database-models) | 6 min |
| 11-4 | [The Anatomy Of A Table Or Relation](#11-4-the-anatomy-of-a-table-or-relation) | 6 min |
| 11-5 | [Keys In Databases: Super Key](#11-5-keys-in-databases-super-key) | 12 min |
| 11-6 | [Candidate Keys, Subsets & Proper Subsets Explained](#11-6-candidate-keys-subsets--proper-subsets-explained) | 10 min |
| 11-7 | [Primary, Alternate, Simple And Composite Keys](#11-7-primary-alternate-simple-and-composite-keys) | 10 min |
| 11-8 | [Foreign Keys Explained](#11-8-foreign-keys-explained) | 5 min |
| 11-9 | [Database Design Process: Step-By-Step](#11-9-database-design-process-step-by-step) | 16 min |

---

## 🏗️ এই Module-এ যা তৈরি হবে

একটি সম্পূর্ণ **E-Commerce Database Schema** — সব concept ব্যবহার করে:

```
┌──────────────────────────────────────────────────────────┐
│                  E-Commerce Database                     │
│                                                          │
│  customers          orders            products           │
│  ──────────         ──────────        ──────────         │
│  customer_id (PK)   order_id (PK)     product_id (PK)   │
│  email (UQ)         customer_id (FK)  name              │
│  phone (UQ)         order_date        price             │
│  name               status            stock             │
│  address                              category_id (FK)  │
│                     order_items                         │
│  categories         ──────────────    payments          │
│  ──────────         order_id (PK,FK)  ──────────        │
│  category_id (PK)   product_id(PK,FK) payment_id (PK)  │
│  name               quantity          order_id (FK)     │
│  description        unit_price        method            │
└──────────────────────────────────────────────────────────┘
```

---

## 🗂️ Key Concepts একনজরে

```
Data vs Information
  Data        = Raw facts (01712345678)
  Information = Meaningful (রাহেলার ফোন নম্বর)

File System vs Database
  File System → Redundancy, Inconsistency, No Concurrency ❌
  Database    → Structured, Consistent, Concurrent ✅

Database Models
  Hierarchical → Tree structure
  Network      → Graph structure
  Relational   → Table structure ✅ (সবচেয়ে popular)
  NoSQL        → Document/Key-Value

Keys
  Super Key      → যেকোনো uniquely identify করে
  Candidate Key  → Minimal Super Key
  Primary Key    → Chosen Candidate Key
  Alternate Key  → বাকি Candidate Keys
  Composite Key  → একাধিক column মিলিয়ে Key
  Foreign Key    → অন্য table-এর PK রেফারেন্স
```

---

## 💡 মূল ধারণাগুলো এক নজরে

| Concept | এক লাইনে |
|---------|----------|
| **Database** | Organized ডেটা সংগ্রহ যা সহজে access ও manage করা যায় |
| **Data** | Raw, unprocessed facts |
| **Information** | Processed, meaningful data |
| **DBMS** | Database manage করার software (MySQL, PostgreSQL) |
| **Relation/Table** | Row ও Column-এর structured সংগ্রহ |
| **Tuple/Row** | Table-এর একটি record |
| **Attribute/Column** | Table-এর একটি field |
| **Super Key** | Row uniquely identify করে (যেকোনো combination) |
| **Candidate Key** | Minimal Super Key |
| **Primary Key** | Table-এর main identifier |
| **Foreign Key** | অন্য table-এর সাথে সংযোগ |

---

## 🔗 দ্রুত রিভিশনের জন্য

→ বিস্তারিত ব্যাখ্যা + উদাহরণের জন্য দেখুন **[concepts.md](./concepts.md)**

---

> 📁 **ফাইল স্ট্রাকচার:**
> ```
> database-module11/
> ├── README.md      ← এই ফাইল (overview)
> └── concepts.md    ← বিস্তারিত ব্যাখ্যা + উদাহরণ
> ```