# Review Topic 1: Serializable
We will show how to check serializable and conflict serializable for the examples. And we will give a not conflict serializable but serializable example.
## Example:
* T1: `R(A)` `W(A)`&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;`W(A)`
* T2: &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;`W(A)``R(A)`&emsp;


## Serializable? NO

Recall definition of **Serializable**: 

- If execute the schedule the end state of the database is equivalent as some serial schedule.

For this example the end result should be equivalent to either
 
(T1,T2) 
* T1:`R(A)``W(A)``W(A)`
* T2: &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;`W(A)``R(A)`

(T2,T1) 
* T2: `W(A)``R(A)`
* T1: &emsp;&emsp;&emsp;&emsp;&emsp;`R(A)``W(A)``W(A)`

## Check It with Numbers:

Define `T1.W(A): A+1` `T2.W(A): A=10`

### Original:

* T1: `R(A=0)``W(A=1+0)`&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;`W(A=1+0)`
* T2: &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;`W(A=10)``R(A=10)`

Outcome A=1

*Note that T2.W(A) is called blind write since it is writing without reading.

### T1,T2:
* T1:`R(A=10)``W(A=1+10)``W(A=1+10)`
* T2: &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;`W(A=10)``R(A=10)`

Outcome A=10


### T2,T1:
* T1: &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;`R(A=10)``W(A=1+10)``W(A=1+10)`
* T2: `W(A=10)``R(A=10)`

Outcome A=11

### Original is different from T1,T2 and T2,T1, therefore it is not serializable

## Conflict Serializable? NO

Since there is a dependency cycle between T1 and T2, then it is not conflict serializable.  The cycle is from operation T1.W(A)<sub>1</sub> and T2.W(A) being in conflict, and operations T2.R(A) and T2.W(A)<sub>2</sub>  being in conflict.

* T1: `R(A)``W(A)`<sub>1</sub> &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;`W(A)`<sub>2</sub>
* T2: &emsp;&emsp;&emsp;&emsp;&emsp;`⇘``W(A)``R(A)``⇗`

## A Not Conflict Serializable But Serializable Example
* T1: `W(A)`<sub>1</sub>&emsp;&emsp;&emsp;&emsp;&emsp;`W(A)`<sub>2</sub>
* T2: &emsp;&emsp;&emsp;`⇘``W(A)``⇗`

Since there is a dependency cycle between T1 and T2, then it is not conflict serializable. The cycle is from operation T1.W(A)<sub>1</sub> and T2.R(A) being in conflict, and operations T2.R(A) and T2.W(A)<sub>2</sub> being in conflict.

However it is serializable. Since it is equivalent to T2,T1.
 
## A Summary of Serial sets
* Serial ⊆ Conflict Serializable ⊆ Serializable




# Review Topic 2: Access Costs
In this example, we will cover access costs computing for a table in primary/secondary, candidate key/not candidate key, π<sub>id</sub>, and overflow page cases.
## Setting:
* Fill factor: 50%
* DE size: 10 bytes
* Tuple size: 50 bytes
* Page Size: 500 bytes
* T1: 20,000 tuples
* Primary B+ INDEX T1(id)
* 𝜎<sub>id=10</sub>(T1) id is key

## How many pages we need to store T1? 4,000
We first need to compute how many tuples one page can contain. Note that page size is 500 bytes with 50% fill factor, and tuple size is 50 bytes. Therefore the amount of tuples one page can contain is
* 500/2/50=5 tuple/page

We have 20,000 tuples in total, so we need
* 20k/5=4,000 pages

If we do not use index, then on average we need half of it which is 2,000.

We can say T1 = 20,000 tuples ≅ 4,000 pages

## Index Case: 4
We first need to find fan out to help us get the height of the tree. The size of index is DE size: 10 bytes and the page size is 500 bytes with 50% fill factor. Therefore
* Fan out: 500/2/10=25 index/page

Then we can use fan out to get the Height of tree
* Height of tree=⌈log<sub>25</sub>4,000⌉=3

The access cost will be the height plus one more leaf page:
* Cost= h+1(leaf page)=4
 
## Id Is Not Key Case: 203
We need to know selectivity, the default selectivity is 5%.

Note that the selectivity is defined as the number of output records / number of input records. The reason why we can use the selectivity also for page calculations is because the leaf pages are sorted (which is assumed by Primary B+ INDEX). If they were not, then it could be one page per tuple.

We first compute how much leaf pages we need to read, note at above we computed that we need 4,000 pages in total. Thus 5% of it is:
*  Data pages=4,000*0.05=200 pages

The access cost will be the height plus the amount of leaf pages we need to read:
* cost=h+200=203


## Secondary Index Case: 5
At above we computed fan out is 25 and we have 20,000 tuples in total.
* Leaf pages: 20,000/25=800

Therefore the new height of tree is:
* new height of tree=⌈log<sub>25</sub>800⌉=3 (this is different from the previous one even they are both 3) 

The access cost will be the height plus one more leaf page and since we are in secondary case we need one more page on disk:
* Cost = 3(new height)+1(leaf page)+1(disk)=5


## π<sub>id</sub>𝜎<sub>id=10</sub>(T1) Case: 4
The difference between this problem and the previous one is that since we are only looking for the id which is the index we do not need the information from disk. Thus
* Cost = 3(height)+1(leaf page)=4

## Secondary B+-tree 𝜎<sub>id=10</sub>(T1) and 10 matched tuple: 14
Since DE/page = 25, it's reasonable to assume that the directory of these 10 matched page are stored in a single leaf page.
* Cost = 3(height)+1(leaf page)+10(disk)=14

## Secondary B+-tree π<sub>id</sub>𝜎<sub>id=10</sub>(T1) and 10 matched tuple: 4
Since we don't need to get the real data tuple
* Cost = 3(height)+1(leaf page) = 4

## Primary Hash Index Case
𝜎<sub>id=10</sub>(T1)

1. If id is not the key and there is no overflow page
    Cost = 1

2. If id is not the key and on average there are 10 overflow pages
    Cost = 10

## Secondary Hash Index Case
𝜎<sub>id=10</sub>(T1)

1. If 5 matched tuple and there is no overflow page
    Cost = 1 + 5 = 6

2. If 5 matched tuple and on average there are 10 overflow pages
    Cost = 10 + 5 = 15

# Review Topic 3: Normalization examples

## Finding minimum cover

Consider the set of functional dependencies F={AB->C, C->A, BC->D, ACD->B, D->E, D->G, BE->C, CG->B, CG->D, CE->A, CE->G}

The first step is already done for us! All the dependencies are already in standard form. 

The minimum cover we end up getting is the following:

AB->C, C->A, BC->D, D->E, D->G, BE->C, CG->B, CE->G

How did we get this? 

Well, let's take a look at the dependencies that we either got rid of or were able to reduce further. 

Starting with ACD->B, we know that it is redundant because we have D->G, and CG->B, so we can substitute CG for B and D for G to get ACG->CG, which is useless. 

We also got rid of CG->D and CE->A. CG->D is redundant because we have CG->B, and BC->D. We can substitute CG for B to get CG->D. 

CE->A is redundant because we have C->A in the set F already, and we can get CE->A through augmentation to get CE->AE, and then we can split the dependencies to get CE->A and CE->E. These are both redundant.

## Finding closure of functional dependency

Assume the relation R(A, B, C, D) and the following functional dependencies:

A->B, B->C

Then, to get the nontrivial closure of F (we'll call it F+), we apply Armstrong's axioms.

* From A->B, B->C, we can get A->C

* Using augmentation, we can get AD->B, BD->C, AD->C. Note that augmenting C to both side of A->B leads to redundancies because we have A->C, and augmenting B to both sides of A->C leads to redundancies because of A->B. 

Thus, our final closure is A->C, AD->B, BD->C, AD->C

### Another example
* R(A,B,C,D,E)
* FDs = {A->C, B->B, C->BD, D->E}
* Using the rules, compute F+:

(1) Write all LHS:

A->

B->

C->

D->

(2) Copy FDs as is:

A->  C

B-> B

C->  CD

D->    E

(3) Use rules:

A-> AB**C**DE (by reflexive rule)

B->  **B**

C->  B**CD**E

D->    D**E**

## 3NF Decomposition

Consider the relation R(A, B, C, D, E), and the following functional dependencies:

AB->C

C->D

D->B

D->E

First, let's find a BCNF decomposition. 

We get ABC, CD, BDE

The dependencies are interestingly enough already in their minimum cover. There are no redundancies to get rid of, and if we tried to simplify any of the dependencies, we would lose some of the dependencies altogether. 

Now we can decompose into 3NF:

For every functional dependency, check to see if they exist in any of the relations in the BCNF decomposition. We have AB->C, which is in ABC, C->D, which is in CD, D->B and D->E, which are in BDE. Luckily for us, this decomposition is already in 3NF form, and we can see that there is dependency preservation. 3NF guarantees dependency preservation and lossless joins. 

Lastly, remove any redundant tables (any tables with attributes that are a subset of another table). We don't seem to have any redundant tables here, so we're good. 

If the BCNF decomposition had lost some of the functional dependencies (as can happen with BCNF), then we would have had to create a new relation XY for every functional dependency X-Y not in any of the relations yielded from the BCNF decomposition. 

Thus, we have a 3NF decomposition without redundancies!

# Examples in the Review session:
In the review session, Professor Wu answered questions from students in following topics: costs of NLJ and INL, index, multi-table join, 3NF decomposition and serializability.

## 1. Comparison between costs of Nested Loop Join and Indexed Nested Loop Join.
1) S NLJ T, cost = |S| + |S|\*|T|. 
|S|: \# of pages in S. To minimize the cost, |S| should be small.<br>
|T|: \# of pages in T. <br>
Load S1 page, then load T1 page, compare; then load T2 page, compare... <br>
Load S2 page, then load T1 page, compare; then load T2 page, compare... <br>
......

2) S INL T, cost = |S| + #tuples in S \* (lookup cost). 
Still join S and T but have index on T. Here let's assume T has primary hash index and has no overflow pages. For each tuple in S1, look up hash index of T. 
* If T is secondary hash index, the lookup cost + 1.

## 2. Index-only query
1) If we want 𝜎<sub>a</sub>(T) or π<sub>b, c</sub>(𝜎<sub>a</sub>(T)) , we need to follow the pointer to the data page to read the tuples. <br>
2) However, if we only want π<sub>a</sub>(𝜎<sub>a</sub>(T)), we don't need to read the tuples, only need the index page. Neither does "select max(a)" query.<br>
3) For π<sub>a, c</sub>(𝜎<sub>a</sub>(T)), we need to filter according to a then filtering to c, the cost remains the same.

## 3. Multi-table join
|       | Tuples | #Pages |
|-------|--------|--------|
|   T1  |   2k   |   200  |
|   T2  |   2k   |   200  |
|   T3  |   200  |   20   |

INFO: <br>
10 tuples/page <br>
50 directories/page <br>
T1: no index <br>
T2: secondary index tree <br>
T3: primary hash (no overflow) <br>
* Assume there are 100 buckets. Since there are 200 tuples, the expected number of tuples per bucket is 2. So we don't need to worry about overflow. If there is overflow in hash index, for unique lookup, expect to scan half of all overflow; for non-unique lookup, need to scan all overflows.
Try Selinger with NLJ, INL:<br>
T1 NLJ T2: 200 + 200 \* 200 
    * Same cost with T2 NLJ T1.
T1 INL T2: 200 + 2000 \* 3
    * For T2: #leaf = 2000/50 = 40, so height of tree = 1. Because one node could direct to 50 children and here we only need 40 leaves, height = 1 is enough. Then the lookup cost of T2 = 1 + 1 + 1 (secondary index).
T1 (secondary) hash join T2: 200 + 200 + 2000 \* 1 
    * The second cost of 200 is to build in memory the secondary hash.
So the cheapest cost between T1 and T2 is hash join, then INL, NLJ is the most expensive.

(T1 join T2) join T3, supposing the T1 join T2 selectivity is 1/2000, the card = 2000^2 * 1/2000.

## 4. 3NF Decomposition 

### Example 1:
For ABCDE, we have the function dependence:
(1) A -> BCDE
(2) BC -> A
(3) D -> B
(4) C -> D

#### Is AB, BCDE a 3NF decomposition? <br>
Let's look at AB first. we couldn't find any of (1), (2), (3), (4) in projection onto AB (which means none of them is part of AB), so no violates.
Then BCDE, we could find FD 3) and 4) in projection onto BCDE, violates. In conclusion, AB, BCDE is not a 3NF decomposition.

#### Then how to do 3NF decomposition? 
Step 1: Find the minimum cover:<br>
1) Convert to standard form - only one element on the right: A -> B, A -> C, A -> D, A -> E, BC -> A, D -> B, C -> D.<br>
2) Minimizer left side: C -> D and D -> B, so C -> B and then BC -> A could be C -> A.<br>
3) Delete redundant FDs: no A -> B, no A -> D.<br>
So F<sub>min</sub> = {A -> C, A -> E, C -> A, D -> B, C -> D}.

Step 2: Decompose on F<sub>min. 
* Choosing different order of FD may lead to different result.
We find that C is in fact a key. 
Let's choose D -> B, decompose into DB, ACDE. 
Although there are projections in ACDE, ACDE doesn't violate BCNF because A and C are keys.

Step 3: Check whether is lost FD or redundant tables. No.

DB, ACDE is a 3NF decomposition.

### Example 2:
Still ABCDE, we have the function dependence:
(1) A -> BC
(2) BCD -> E
(3) AC -> D

Similar way, find the minimum cover: A -> B, A -> C, A -> D, BCD -> E.
So A is a key.
Check BCD -> E, neither BCD or E is part of key.
So we could decompose ABCDE into BCDE, BCDA.