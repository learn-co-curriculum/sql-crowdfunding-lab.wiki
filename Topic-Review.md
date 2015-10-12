# Topic Review - Joins

## Objectives

+ Use joins to get custom select queries. 

## Setup

+ Start with the `create` and `insert` statements already done.

```sql
/* create.sql */

CREATE TABLE projects(
id INTEGER PRIMARY KEY AUTOINCREMENT,
title TEXT,
category TEXT,
funding_goal INTEGER,
start_date TEXT,
end_date TEXT
);

create table users(
id INTEGER PRIMARY KEY AUTOINCREMENT,
name TEXT,
age INTEGER
);

create table pledges(
id INTEGER PRIMARY KEY AUTOINCREMENT,
amount INTEGER,
user_id INTEGER REFERENCES user,
project_id INTEGER REFERENCES project
);
```

```sql
/* insert.sql */
insert into users(name, age) VALUES
('frank', 12),
('jim', 24),
('mike', 23),
('shelley', 12),
('bob', 43),
('rob', 13),
('tim', 43),
('vinny', 27),
('nancy', 20),
('north', 28),
('par', 22),
('kim', 30),
('trina', 39),
('mc hammer', 54),
('shia', 45),
('mark', 44),
('mark', 23),
('jim', 11),
('kim', 23),
('jess', 24);


insert into projects(title, category, funding_goal, start_date, end_date)
 VALUES
 ('Solve the meaning of life', 'logic', 450000, 01/31/2015, 05/25/2016),
 ('cure stupidity', 'logic', 2400, 04/12/2012, 04/20/2015),
 ('dance party', 'physical', 100, 11/12/2011, 12/1/2012),
 ('stop world hunger', 'life', 55545000, 01/31/2015, 12/31/2016),
 ('win lottery', 'life', 5, 01/31/2015, 02/02/2015),
 ('anoter project name', 'impossible', 4545000, 04/02/2022, 06/20/2026),
 ('fly to mars', 'space', 111039, 01/31/2010, 09/20/2019),
 ('eat all the skittles', 'food', 50, 01/31/2015, 01/25/2016),
 ('burn this mother down', 'destructive', 2, 05/19/2014, 08/2/2019),
 ('world destruction', 'destructive', 45000, 01/1/2111, 01/1/2112);


INSERT INTO pledges(amount, user_id, project_id) VALUES
   (1000, 1, 4),
   (12, 2, 1),
   (130, 3, 10),
   (100, 4, 6),
   (100, 5, 7),
   (100, 9, 9),
   (100, 11, 2),
   (100, 12, 4),
   (100, 17, 1),
   (100, 19, 6),
   (100, 1, 2),
   (100, 12, 9),
   (100, 18, 9),
   (100, 19, 8),
   (100, 12, 8),
   (100, 4, 4),
   (100, 5, 10),
   (100, 8, 2),
   (100, 9, 7),
   (100, 2, 9),
   (100, 7, 6),
   (100, 9, 2),
   (100, 10, 8),
   (100, 4, 4),
   (100, 10, 10),
   (100, 11, 8),
   (100, 14, 5),
   (100, 3, 9),
   (100, 13, 9),
   (100, 12, 1);
```


