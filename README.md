# MySQL Chapter 10 & 11: Sales Database (`sales_db`)

## Summary
This project defines and creates the `sales_db` relational database schema for a retail sales receipt workflow using MySQL Workbench and SQL DDL. It organizes lookup tables, core business entities, and line-item transaction records into 11 normalized tables (`country`, `category`, `gender`, `color`, `size`, `store`, `employee`, `item`, `customer`, `transaction`, and `transaction_item`) with primary keys, foreign key constraints, unique indexes, filtering indexes, and audit fields (`update_userid` and `update_timestamp`)[cite: 4, 8, 12].

## Authors
* **Muhammad Bilal** — [GitHub Profile](https://github.com/mbilalcyber)

## New Concepts Used
* Designing a multi table EER diagram in MySQL Workbench with Crow's Foot relationship notation
* Enforcing referential integrity using `ON UPDATE CASCADE` and `ON DELETE RESTRICT` foreign key rules
* Adding `UNIQUE` constraints and secondary indexes on frequently filtered columns (such as dates, names, locations, and codes)
* Applying unsigned integer types, default values (`CURRENT_DATE`, `CURRENT_TIMESTAMP`, `0.00`), and nullable vs. non-null column constraints
* Reverse engineering and forward engineering between `.mwb` models and `.sql` scripts

## EER Diagram 
![Sales Database EER Diagram](assets/EERDiagram1.png)
