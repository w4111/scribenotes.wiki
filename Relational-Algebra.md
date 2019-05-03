# Table of Contents
* [Overview](#overview)
* [Core Operations](#5-core-operations)
     * [PROJECT](#project)
     * [SELECT](#select)
     * [UNION](#union)
     * [SET DIFFERENCE](#set-difference)
     * [CROSS PRODUCT](#crossproduct)
* [Additional Operations](#additional-operations)
    * [INSERSECT](#intersect)
    * [JOIN](#join)
    * [DIVISION](#division)
* [Why learn Relational Algebra?](#why-learn-relational-algebra)

See Relational Algebra Page on [Wikipedia](https://en.wikipedia.org/wiki/Relational_algebra)!

## Overview

- relational algebra: operational 
  - clean query semantics: core fundamental operation 
- relational calculus: logical
  - grounded in mathematical notations, borrow from math analysis. 

## What's a query language?
- It allows us to manipulate and retrieve data from database. 
- It is a domain specific language. 

## What does relational algebra do?
- It specifies the order of relational operations to perform. It is NOT a declarative language. 

## Relational Algebra vs. Relational calculus 
Q: How many ways you can add two numbers to 3 ?  
- Answer in Relational Algebra: 
  - Enumerate 1+2, 3+0, ...
- Answer in Relational Calculus: 
  - {(a,b) | a,b are integers and a+b = 3}


## Prelims
- Query is a function over _relation instances_

- Relation
  - Instance is a set of tuples
  - Schema defines field names and types 

- how are relations different from generic sets?
  - One can assume item structure due to schema
  - Some set operations need to be modified so that they can work with relations


## 5 Core operations
- [PROJECT](#project)
- [SELECT](#select)
- [UNION](#union)
- [SET DIFFERENCE](#set-difference)
- [CROSSPRODUCT](#crossproduct)


![](https://github.com/WillCGitHub/scribenotes/blob/master/GraphForOperations.JPG)

## <a id="project">PROJECT</a>
- Given attributes to reflect results
- No duplicate results because PROJECT returns a set 
- Real systems typically don't remove duplicates because you want to know the distribution 
and deleting duplicates is expensive.


![](https://github.com/WillCGitHub/scribenotes/blob/master/PROJECT.JPG)
![](https://github.com/WillCGitHub/scribenotes/blob/master/ProjectExp.JPG)


## <a id="select">SELECT</a>

![](https://github.com/WillCGitHub/scribenotes/blob/master/SELECT.JPG)
- select subset of rows that satisfy condition 
- For example, select age under 30 SELECT(age < 30)


![](https://github.com/WillCGitHub/scribenotes/blob/master/SelectExp.JPG)



![](https://github.com/WillCGitHub/scribenotes/blob/master/Commutatively1.JPG)
![](https://github.com/WillCGitHub/scribenotes/blob/master/Commutatively2.JPG)
![](https://github.com/WillCGitHub/scribenotes/blob/master/Commutatively3.JPG)
![](https://github.com/WillCGitHub/scribenotes/blob/master/Commutatively4.JPG)
![](https://github.com/WillCGitHub/scribenotes/blob/master/Commutatively5.JPG)


### Comments on PROJECT and SELECT 

##### Commutatively is allowed between PROJECT and SELECT. 
##### Commutatively is not allowed if project different attributes.  

If one table is very wide, use PROJECT to narrow down the columns first (think about efficiency).

## <a id="union">UNION</a>
- A op B = Result 
- A and B must be union-compatible (each relation should have the same number of fields, and each corresponding field should be of the same type)
- union will remove duplicate values, because we are operating on relations, which are sets

![](https://github.com/WillCGitHub/scribenotes/blob/master/Union2.JPG)

## <a id="set-difference">SET DIFFERENCE</a>
- A and B must be union-compatible

![](https://github.com/WillCGitHub/scribenotes/blob/master/Union.JPG)

### Set Difference and Performance

Most operations are **monotonic**: 
* The more input => the more output grows. 
* If A ⊇ B => Q(A,T) ⊇ Q(B,T). 
* Can **compute incrementally**. 
* This is a desirable property.

However **set difference** is **not monotonic**: 
* If A ⊇ B => T-A ⊆ T-B  
* Cannot compute incrementally. 
* Computers with **blocking**. 
* This is undesirable.

The difference between **incremental** and **blocking**: 

Given Op1(Op2(table)), where Op1 takes 10 seconds, and Op2 takes 10 seconds: 
* **Incremental**: overlap execution of Op1 + Op2 (10-11 seconds total) 
* **Blocking**: Op1 finishes, then Op2 can start (20 seconds total) 

Note: when aggregating data, there is usually an elegant incremental solution. 

![](https://github.com/WillCGitHub/scribenotes/blob/master/SETDIFFERENCE.JPG)


## <a id="crossproduct">CROSSPRODUCT</a>
- Vertically concatenate tables 
- Rename duplicate names 
- All pairwise combination 
- Loose foreign key references 

![](https://github.com/WillCGitHub/scribenotes/blob/master/Crossproduct.JPG)

![](https://github.com/WillCGitHub/scribenotes/blob/master/Crossproduct2.JPG)


## Additional Operations
- [INSERSECT](#intersect)
- [JOIN](#join)
- [DIVISION](#division)

## <a id="intersect">INSERSECT</a>
- A and B must be union compatible 

![](https://github.com/WillCGitHub/scribenotes/blob/master/IntersectExp.JPG)

## <a id="join">JOIN (3 types)</a>
General definition: cross-product followed by selections and projections (Ramakrishnan '07)

### Condition Join (Theta Join)
- Most general form of join
- All fields of cross product retained
- select(<sub>c</sub>)(A X B)

### Equi-join
- A special case of condition join where the join condition consists solely of equalities.
- To avoid redundancy, left side of the equality is retained, right side dropped.

### Natural join
- Further special case of equi-join in which equalities are specified on all fields having the same name.

![](https://github.com/WillCGitHub/scribenotes/blob/master/EquiJoin.JPG)

#### Example: join where one of the conditions is an equality, the other not
Consider the following join: T1⋈<sub>((T1.A>T2.C)∧(T1.B=T2.D))</sub>T2.

Will the output contain fields (T1.A, T1.B, T2.C) or (T1.A, T1.B, T2.C, T2.D)?

Answer: The join condition does NOT consist solely of equalities, so it is considered a theta join, not an equi join. Therefore, all fields of the cross product are retained. Output relation contains fields (T1.A, T1.B, T2.C, T2.D). (Table 1's fields come first)

## Example of Thetajoin, natural join, and equi-join
### Theta Join 
![](https://github.com/arjunsrivatsa/scribenotes/blob/master/theta.PNG)
First the cross product is computed between each pair of tuples in tables S1 and R1. Then for each tuple, we check if the theta condition holds. In this case we check whether S1.sid is less than R1.sid and select those tuples for which it is true
### Equi-join
![](https://github.com/arjunsrivatsa/scribenotes/blob/master/equijoin.PNG)

The equi-join is just a special case of theta join with the selection criterion being an equality between attributes of the same name. 
We apply the same thought process as before, first taking the cross product, then filtering via pairs where S1.sid = R1.sid The crucial difference between this and theta join is only one copy of the attribute field is kept in the final results. For example, we can see only one copy of the sid attribute in the final table.

An important thing to highlight is that for the join to be an equi-join, the equality needs to be on attributes of the same name. For example, if you wanted to join two tables S and T on the equality S.a=T.b, then this would be a theta-join, and both S.a and T.b would be retained as fields in the resulting table. 

### Natural join
![](https://github.com/arjunsrivatsa/scribenotes/blob/master/natural%20join.jpg)
The main difference between this and equijoin is that is checks ALL fields which share common attributes between the two tables. The algorithm for finding the natural join is as follows. First compute the cross product(like always), then discard the tuples for which attribute(table 1) != attribute(table2) for all attributes in common between tables. At the end, discard one column of each similar attribute. The final example within the image illustrates the case with more than one similar attribute. 
### Recap
* The definition of joins is you do the cross-product, and then filter.
* Join only takes two tables as input. Need to decide which two tables join first.
* Joins are very popular and are natively supported.

Note: We can’t express left outer join and right outer join in relational algebra. The reason is we haven’t introduced NULL in this model.

## <a id="division">DIVISION</a>
**General Form:**
* Relations: A(x,y) and B(y). 
* Division: A/B = { <x> | ∀y ∈ B<x,y> ∈ A }
* Note that here x and y can represent a set of fields. The result of A/B will have the same schema as the set of fields specified by x. For example, for A(f1, f2, f3, f4) and B(f1, f3), A/B has schema (f2, f4). 

**Example:** 
* Relations: A(name,bid) and B(bid), where name is a student’s name and bid is a book ID. 
* Division: A/B = { <name> | ∀bid ∈ B<name,bid> ∈ A }
* Meaning: Find ALL students that have reserved all books. 

**Meaning:** 
* Used to express “ALL.”
* Example: Which students are registered in ALL courses given by Prof. Wu? 
Such that if Prof. Wu gives a course, then the student is registered in it. 

**Note:**
Division is not supported in most systems: 
* Huge run-time. 
* Very expensive. 
* Not used often. 
* Blocking operation. Not monotonic.
* There are alternative methods to accomplish “ALL” statements. 

### How to Express Set Division?
* Find all x's not “disqualified” by some y in B.

![](https://github.com/sacrespo/ScribeNotes/blob/master/4.png)

**Meaning:** 
* Disqualified: Students that do not reserve the particular books.
* Final answer: All students minus disqualified students.

### Additional Notes on Set Division
### 1. Division can be thought of in relation to the Cross Product
If A / B = C, B X C is a subset of A 
#### Explanation and Example
From the above example, 
* C(sid), or A/B can be thought of as "all students who have reserved all books"
* B(bid) is the set of all books 
* A(sid, bid) is the set of all reservations

Thus, 
* B X C yields the set of reservations that have been made by "all students who have reserved all books", a subset of A
Following, if every student in A had reserved all books in B, then A / B = C and B x C = A. 

### 2. Division as an SQL Query follows the principle of double negation 
In SQL queries, division A (sid, bid) / B(bid) is implemented using double negation. 

#### SQL Query for above division example
Division is usually implemented as a nested query using **NOT IN** and **NOT EXISTS** operators. 

#### Example of Division in SQL
Given A(sid) is a table of students. 
Given B(bid) is a table of books.
Given C(sid,bid) is a table of student reservations of books. 

Find C/B, or all students that have reserved all books. 
```
SELECT A.sid
FROM A 
WHERE NOT EXISTS(
     SELECT B.bid 
     FROM B
     WHERE b.bid NOT IN (
          SELECT C.bid
          FROM C
          WHERE C.sid = A.sid
     )
)
```

This query can be explained from the *innermost* loop to the *outermost* loop - 
* 3 = Select all the books that the student has reserved
* 2 = Selected all the books that the student has not reserved
* 1 = Select students where (query 2) returns empty, or where there are  no books that the student hasn't reserved

### Aside: Another way of express division in SQL (using COUNT)
First look at an example:
(B=Boats table; S=Sailors table; R=Reserves table)

```
SELECT sname FROM S -- 1
 WHERE NOT EXISTS (SELECT bid from B -- 2
  WHERE NOT EXISTS (SELECT R.bid FROM R -- 3
   WHERE R.bid = B.bid AND R.sid = S.sid))
```

* -- 1: Want the names of all the Sailors…
* -- 2: For which there is NOT a boat…
* -- 3: That they DO NOT have a reservation with.

Here we use Double Negation method:
 Pick a Sailor
 Then, pick a boat
 See if there is NOT a reservation for that sailor for that boat
 If there is a reservation for that boat (NOT EXISTS does not trip) it comes back out and finds the next boat
 It tries to find an example where there isn’t a reservation
 As soon as it gets all the way through, if that sname has not tripped anything (in other words, it has found that there DOES exist a reservation with that Sailor for EVERY boat), then that sname is added to the result set.

Alternatively, we can use “count” – kind of “cheating” but doesn’t always work. It works most times, but there are 
instances where it won’t work
 Use “count” on the number of boats – how many unique? 5
 S X R and group by Sailor
 Use “distinct count” – if they have also uniquely reserved 5 boats then if the # boats and unique reservations are equal
then they must have reserved all boats.
![](https://github.com/ff-uva/homework-1/blob/master/3.jpg)
![](https://github.com/ff-uva/homework-1/blob/master/4.jpg)
![](https://github.com/ff-uva/homework-1/blob/master/5.jpg)

### 3. Division is affected by the number of attributes used in both the divisor and dividend
The number of attributes in the tables used by division matter in obtaining the correct result of division. 
For example, 
+ Let there be tables A(x, a1, a2) and B(x). 
+ Let A1 = π <sub>x,a1</sub>(A) 
+ π <sub>a1</sub>(A / B) will not yield the same results as A1 / B. 

#### Explanation
**Given tables A(x, a1, a2, ..., an) and B(x), then A / B finds all instances of (a1, a2, ..., an) that contain every x in B.**

* For table A1, this means A1(x,a1)/B(x) will yield a table C(a1) with every value a1 that has every x in B. 

* However, for table A, this means π<sub>a1</sub>( A/B ) will yield a table C(a1) with the a1 value from every pair (a1,a2) that has every x in B. 

*Following, even though a value of a1 may contain every x in B and be in A1/B, a pair of (a1,a2) may not contain every x in B, and may result in that a1 value being in A1/B but excluded from the result of π <sub>a1</sub>(  A / B ).*

**So to obtain the correct value for division, perform necessary projections on the divisor and dividend tables before executing the division.**

### Examples of Set Division 

A/R1

![](https://github.com/sacrespo/ScribeNotes/blob/master/1.png)

A/R2

![](https://github.com/sacrespo/ScribeNotes/blob/master/2.png)

A/R3

![](https://github.com/sacrespo/ScribeNotes/blob/master/3.png)

An example with multiple fields in common: 

![](https://github.com/arjunsrivatsa/scribenotes/blob/master/division.jpg)
#### More Examples

Tables: Book(rid, type) Reserve(sid,rid) Students(sid)
* Name of students that reserved DB books

![](https://github.com/sacrespo/ScribeNotes/blob/master/5.png)

Note: If there are many attributes and records, the cardinality is high. The latter one is a more efficient query.
Note: Query optimizer can find the more efficient query!

* Students that reserved DB or HCI book (Hint: or operation)

![](https://github.com/sacrespo/ScribeNotes/blob/master/6.png)

* Students that reserved DB and HCI book (Hint: find two sets, and perform intersection)

![](https://github.com/sacrespo/ScribeNotes/blob/master/7.png)

* Students that reserved all books

![](https://github.com/sacrespo/ScribeNotes/blob/master/8.png)

If primary key of Reserve is (sid, rid) and we forget to use sid, rid, we will still end up with the same result.

* Students that reserved all horror books

![](https://github.com/sacrespo/ScribeNotes/blob/master/9-1.png)
![](https://github.com/sacrespo/ScribeNotes/blob/master/9-2.png)


## Why learn relational algebra? 

Relational algebra is a language benchmark: if a language can express something as well as relational algebra, it is considered good. 

**Other pros:** 
* Query by example. 
* Novel relationship interfaces. 
* Equi-Joins are a lifestyle.  

**Cons:**
* Limits on nulls, aggregation, recursion, and duplicates, which cannot be expressed. 
* All of the above can be carried out in other ways. 