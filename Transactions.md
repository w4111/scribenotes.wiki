# Why do we want transactions? What guarantees do we want from transactions?

If there are $N$ clients, and everyone wants to write on your application. A dummy way is to have exactly one person edits at a time. In this way, there is no concurrency. However, if we allow multiple people to edit the app at the same time, then concurrency may happen. 

x += y <br />
a1 = read(x) <br />
a2 = read(x) <br />
b2 = read(Y) <br />
store(a2 - b2) <br />
b1 = ready(y) <br />
store(a1 + b1).

We call this scenario **isolation**. 

A second scenario that can usually happen is when one client has power down while runs big update query. In this case, can the database recover to something sensible? We use **atomicity** and **durability** as two properties to measure this "sensibility".

# I. Terminology
* **Transaction:** A transaction is the DBMS’s abstract view of a user program (essentially a simpler and more fundamental sequence of reads/writes)
   * **Why do we need to know about transactions?** Concurrent execution of user programs is essential for good DBMS performance because disk accesses are frequent, and relatively slow, it is important to keep the CPU cores humming by working on several user programs concurrently. Transactions provides us an abstract view managing the concurrency of DBMS.

* **An abstract view of reads and writes:**
![](https://github.com/jh3768/imgs/blob/master/imgs/reads_writes.png?raw=true)


* **Concurrency in DBMS:** Users submit transactions, and they can think of each one as executing all by itself.
   * Concurrency is achieved by the DBMS, which interleaves actions (reads/writes of DB objects) of various transactions.
   * Each transaction must leave the database in a consistent state if the DB is consistent when the transaction begins.

* **ACID:** A set {Atomicity, Consistency, Isolation, Durability} of transaction properties that ensure consistency and correctness of the database.
    * **Atomicity:** 
        * "All or nothing": All changes are applied or none are
        * Users never see in-between transaction states
    * **Consistency:**
        * Database always satisfies integrity constraints
        * Transactions move from one valid DB to another
    * **Isolation:**
        * Transaction thinks it is the only one running (ie. can't see anything else)
    * **Durability:**
        * If a transaction commits (ie. succeeds), then its effects must persist
* **Commit:** When a transaction has been fully completed
* **Schedule:** An ordering of transaction operations
    * **Serial Schedule:** Execute transactions one at a time (ie. no concurrency, no interleaving)
    * **Equivalent Schedule:** Database state is the same at the end of both schedules, both schedules yield the same value
    * **Serializable Schedule:** A schedule that is *equivalent* to a serial schedule
* **Correctness:** A schedule is correct if it is serializable
* **Conflict:** A conflict occurs when it is possible to get two different results from running two operations in a different order
    * **Write/Read Conflict (Dirty Reads):** Reading in between uncommitted data
    * **Read/Write Conflict (Unrepeatable Reads):** Reading same data gets different values
    * **Write/Write Conflict (Lost Writes):** Overwriting someone else's writes

# II. The Problem
* How do we maintain consistency/correctness when dealing with computer crashes, failing hardware, and queries running in parallel?
* Simple Example: A wants to transfer $1000 to B.  How should we do this?
    1. Check if A has at least $1000
    2. Subtract $1000 from A's account
    3. Add $1000 to B's account

    * But what if the computer crashes between states (2) and (3)?
        * A's money has disappeared!
        * Ideally A should get their money back

How can we solve these problems?
* We can use the concept of "*atomicity*" in transactions
    * A transaction is "atomic" if it is indivisible (ie. it cannot be interrupted), so if the transaction starts then we guarantee that it will complete
    * So, if we group steps (1-3) together as 1 "atomic" transaction, then this solves the crash problem because it is impossible for step (1) and (2) to run without step (3) running as well
* And also "*isolation*"
    * This provides the illusion that each transaction runs sequentially without concurrency
    * Essentially, transactions run in a vacuum: they are unaware and unaffected by other concurrently running transactions

Why do we need concurrency? Serial schedules may preserve correctness and ACID guarantees, but it's slow. We need to be able to update our database quickly as well as correctly. We thus must serve transactions concurrently.

# III. Translating Application Semantics to Transaction Semantics
* A transaction is just a sequence of actions, where an action is one of the following:
    1. READ an object
    2. WRITE an object
    3. BEGIN: begin the transaction
    4. COMMIT: successfully end the transaction
    5. ABORT: end the transaction prematurely or in error

    * These actions provide an API between the application and the DBMS

* SQL to R/W
    * SELECT: Read
    * INSERT: Write
    * UPDATE: Read then Write
    * DELETE: Write an empty value
* Example:
    * User's (Application) View:
        * Transaction 1: `A = A + 100` `B = B - 100`
        * Transaction 2: `A = A - 50` `B = B + 50`
    * DBMS's Logical View:
        * Transaction 1: `begin` `r(A) w(A)` `r(B) w(B)` `commit`
        * Transaction 2: `begin` `r(A) w(A)` `r(B) w(B)` `commit`
    * Consider the following logical exacts: 
        * `begin` `r(A) w(A) r(B) w(B)` `commit` (e.g. A = A + 100; B = B - 100)
        * `begin` `r(A) w(A) r(B) w(B)` `commit` (e.g. A = A * 1.5; B = B * 1.5)
* Example: `UPDATE accounts SET bal = bal + 1000 WHERE bal > 1M`
    * Read the balances for every tuple and update those with balances > 1M.
    * Does the access method matter? Yes!
        * If we scan, we have to read every tuple
        * If we index, we only have to read the tuples with balance > 1M

# IV. Serial Schedules
* Example 1: T1 first, T2 second, no concurrency (serial 1)
    * T1: `begin` `r(A) w(A)` `r(B) w(B)` `commit`
    * T2: &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&nbsp; `begin` `r(A) w(A)` `r(B) w(B)` `commit`
* Example 2: T2 first, T1 second, no concurrency (serial 2)
    * T1: &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&ensp; `begin` `r(A) w(A)` `r(B) w(B)` `commit`
    * T2: `begin` `r(A) w(A)` `r(B) w(B)` `commit`
* Are these two examples the same?
    * No!  Different serial schedules can have different effects! Transaction order matters!

* **NOTE:** A serial schedule does not necessarily guarantee an error free (ie. all constraints satisfied) application; it only ensures that there are no anomalies due to ACID violations
* This ties into the ideas of concurrency control (techniques to ensure correct results when running transactions concurrently) and recovery (on a crash or abort, how do we get back to the correct state?), which are intertwined.  

# V. Correctness 
* What does correctness mean?
    * What are "correct" results when running transactions concurrently?
    * On crash or abort, how do we ensure that we can recover to a "correct" state?
    * **Definition:** An interleaving is "correct" if its results are the same as a serial ordering (so basically a serializable schedule)
* Example:
    * Consider the following logical exacts (where initially A = B = 0): 
        * A = A + 1; B = A + 1
        * A = A + 10; B = B + 1
    * A corresponding serial schedule would be:
        * T1: `begin` `r(A) w(A)` `r(A) w(B)` `commit`
        * T2: &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&nbsp; `begin` `r(A) w(A)` `r(B) w(B)` `commit`
        * After this schedule: A = 11, B = 3
    * This concurrent schedule is **NOT** correct (ie. doesn't work, not equivalent to serial schedule)
        * T1: `begin` `r(A) w(A)` &emsp;&emsp;&emsp;&emsp;&emsp; `r(A) w(B)` `commit`
        * T2: `begin` &emsp;&emsp;&emsp;&emsp;&ensp; `r(A) w(A)` &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&ensp; `r(B) w(B)` `commit`
        * After this schedule: A = 11, B = 13 &emsp;**&#10007;**
    * This concurrent schedule is correct
        * T1: `begin` `r(A) w(A)` &emsp;&emsp;&ensp; `r(A) w(B)` `commit`
        * T2: `begin` &emsp;&emsp;&emsp;&emsp;&ensp; `r(A)` &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&ensp; `w(A) r(B) w(B)` `commit`
        * After this schedule: A = 11, B = 3 &emsp;**&#10003;**
        * We call this a *serializable* schedule because it is equivalent to the serial schedule of T1 & T2

# VI. Serializable Schedules: the "gold standard" for correctness
* Why?  Because they prevent concurrency anomalies from changing the database state in a way that isn't possible in a serial ordering.
    * That is, serializable schedules **CAN** have anomalies, but these anomalies do not invalidate the correctness of the schedule.
* Example anomalies:
    * **Write/Read Conflicts - reading in between uncommitted data (Dirty Reads):**
        * Consider the following schedule S:
            * T1: `begin` `r(A) w(A)` &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&ensp; `r(B) w(B) abort`
            * T2: `begin` &emsp;&emsp;&emsp;&emsp;&ensp; `r(A) w(A)` `commit`
        * In this schedule, transaction 2 reads and commits data - it's write was based on an uncommitted read, and may lead to an inconsistent database state
            * The data written by T1 should not have been read/used by T2, as it was not committed
        * Schedule S is *NOT* serializable because it is not equivalent to any serial schedule
            * Transactions in a serial schedules always have access to the most "up-to-date" data, so this situation could never happen (ie. they're atomic)

    * **Read/Write Conflicts (Unrepeatable Reads):**
        * Consider the following schedule S:
            * T1: `begin` `r(A)` &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; `r(A) w(A)` `commit` 
            * T2: `begin` &emsp;&emsp;&ensp; `r(A) w(A)` `commit`
        * Here, transaction 1 reads from A twice and gets different results from each read
        * This schedule is also *NOT* serializable because there does not exist an equivalent serial schedule
            * Similar reasoning to previous example

    * **Write/Write Conflicts (Lost Writes):**
        * Consider the following schedule S: 
            * T1: `begin` `w(A)` &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; `w(B)` `commit`
            * T2: `begin` &emsp;&emsp;&ensp; `w(A) w(B)` `commit`
        * In this case, T1's write to A is overwritten by T2
        * Again, this schedule is *NOT* serializable (ie. there is no serializable schedule that exists that would yield the same result as this)
        * NOTE: there is no W/W conflict between T2's and T1's write to B because T2 committed before T1 wrote to B

* Notice that all anomalies occur when one transaction writes and another is reading/writing
    * That is to say: if transactions are just reading, then there are no anomalies
    * This also suggests that tracking writes may help us prevent anomalies

* How to judge if a schedule is serializable?
    * By switching orders to find an equivalent serial schedule
    * For operations on different variables: can switch
    * For operations on the same variable:
        * RW, WR: cannot switch
        * RR: can switch
        * WW: tricky here! cannot switch between two transactions. But when there are three transactions all operating W(A) and W(A) happens last in T3, W(A) in T1 and T2 can be switched order. The logic here is the result of W(A) in T1 or T2 will be overwritten by W(A) in T3, thus the order of W(A) in T1 and T2 does not matter. 

# VII. Conflict Serializability
* Definition: For any conflicting operations O1 of T1, O2 of T2, O1 always before O2 in the schedule or O2 always before O1 in the schedule. For example:
    * **There are two Ts**
         * T1: `R(A)W(A)` `R(B)W(B)`
         * T2: `R(A)W(A)` `R(B)W(B)`
    * **We find the conflicts as the following:**
         * T1.R(A) with T2.W(A)
         * T1.W(A) with T2.R(A)
         * T1.W(A) with T2.W(A)
         * T1.R(B) with T2.W(B)
         * T1.W(B) with T2.R(B)
         * T1.W(B) with T2.W(B)
    * **An easy way to think about it is that you will have conflicting operations whenever one transaction has a "write" operation and the other transaction attempts to operate on the same object.**
    * **One possible serializable:**
         * T1:`R(A) W(A)`&emsp;&emsp;&emsp;&emsp;`R(B)W(B)` 
         * T2: &emsp;&emsp;&emsp;&emsp;`R(A)W(A)`&emsp;&emsp;&emsp;&emsp;`R(B)W(B)`
         * In this case, all T1's operations on a given object are before T2's operation on that same object, therefore it is conflict serializable.
         * One way we can determine serializability in general (although there are lots of nuances so we usually don't look at this case) is if we can create a serial schedule out of the given schedule by putting all of T1's or T2's operations before all of the other's. We take a look at the previous example.
         * Swapped transaction statements:
         * T1:`R(A) W(A)``R(B)W(B)`&emsp;&emsp;&emsp;&emsp; 
         * T2: &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;`R(A)W(A)``R(B)W(B)`
         * We see that T1 completely executes before T2, and T2 never performs a blind write (a write without first looking at the object) so this schedule is serializable.
    * **One Not Serializable:**
         * T1: `R(A)`&emsp;&emsp;`W(A)`&emsp;&emsp;`R(B) W(B)`
         * T2: &emsp;&emsp;`R(A)`&emsp;&emsp;`W(A)`&emsp;&emsp;&emsp;&emsp;`R(B) W(B)`
         * In this case, T1.R(A) is conflicted with T2.W(A) and T1.R(A) is executed first; however, T2.R(A) is conflicted with T1.W(A), but T2.R(A) is executed first. Therefore, it is not serializable.
   * **Let's zoom out and take a look at the big picture:**
         Imagine the set of operations is a graph. A directed edge is created between two operations when one transaction performs an operation on an object and then another transaction performs an operation on the same object. If all edges go the same direction (either all going from T1 to T2 or vice versa) then the schedule is serializable. If the graph has cycles (T1 connects to T2 and T2 connects to T1 as well) then the schedule is not serializable.
         * We see a conflict serializable schedule where all edges connect T1 to T2.
![](https://github.com/harrybari/w4111ScribeNotes/blob/master/newgraphnocycle.PNG)
         * We see a non-conflict serializable schedule where some edges connect T1 to T2 and some connect T2 to T1.
![](https://github.com/harrybari/w4111ScribeNotes/blob/master/newgraphcycle.PNG)

## VIII.  Addressing Potential Issues with Conflict Serializability

A conflict serializable issue is not perfect, and certain issues can still arise. The two that we will discuss are situations where something is “Not recoverable,” and when you encounter “Cascading Rollbacks.”

   * **Not recoverable** 

In this situation, a first transaction’s operations depend on those of a second transaction. The second transaction commits, but the first transaction later aborts, meaning that what the second transaction committed has false information. Here is an example showing this scenario:
* T1:`R(A) W(A)`&emsp;&emsp;&emsp;&emsp;`R(B)ABORT`
* T2:&emsp;&emsp;&emsp;&emsp;`R(A)COMMIT`   
We see here that T1 wrote to A, then T2 read A and committed. But then T1 aborted, meaning that what T2 read is not correct! This situation can be very dangerous in practice. Imagine that you are dealing with very sensitive information, and now your user has been given incorrect data. 

  * **Cascading Rollback**    

A cascading rollback occurs when two transactions have operations that depend on each other’s output, and one transaction aborts, causing the other transaction to have to undo its operations. An example is shown below:
* T1:`R(A) W(B) W(A)`&emsp;&emsp;&emsp;&emsp;`ABORT`
* T2:&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;`R(A)W(A)`

In this case, T2 reads the uncommitted data updated by T1, but T1 aborts right after. Although T1 only wanted to abort its own modification on A, T2's modification is aborted as well because T2 had not committed its modifications on A. 

* How can we prevent these two issues?
   * **Lock-based concurrency control**
       * Locks provide a transaction the permission to read or write certain data. There exist two types of locks: shared and exclusive. A shared (read) lock is when both transactions can perform the function and exclusive (write) locks where only one party can write on an object at a time. 
    
   * **Strict two-phase locking (Strict 2PL):**

       * In strict two-phase locking, we have the following two phases:
               
           * Growing phase: during which locks are acquired by transactions
           * Shrinking phase: during which the locks are released. The start of the shrinking phase for a transaction is marked by that transaction’s COMMIT/ABORT. Once this occurs, all locks are released by that transaction. 

![](https://github.com/AntoniaLovjer/W4111ScribeNotes/blob/master/strict2PLexample.png)
               
       * pros:

	      1. Does not incur cascading rollbacks.
	      2. Aborted txns can be undone by just restoring original values of modified tuples.
	      3. Sufficient to guarantee conflict serializability.

      * cons: May lead to deadlocks.（Solution: Detection or Prevention）   
         
      * Deadlock
         * When there is an exclusive lock on T1, T2 has to wait for T1 to commit. But if T1 also needs to wait for T2 to release the exclusive locks, then there might be a deadlock where no transaction can commit.

![](https://github.com/AntoniaLovjer/W4111ScribeNotes/blob/master/deadlockstrict2PL.png)

      * Number of locks :
           * When executing a query, the number of read locks needed should be consistent with the number of tuples/pages it actually reads. Let's take a look at an example:
               * Suppose table T contains 10 records, id is the primary key, and we want to execute the following query as a transaction: UPDATE T SET a = a + 10 WHERE id = 10. So how many tuple read locks will this transaction acquire? Because there are totally 10 records and there is no index, we have to scan through all the tuples to find the one we want. Each tuple requires a read lock, hence there should be 10 tuple read locks.
               * Now let's take a look at a tricky case: suppose we have a primary B+ tree index (works for other index types as well) on T(id). In this case, since it is an equality query, with the help of the index, we only need to read the exact record that the index leads us to. Therefore, only 1 read lock is required. How we follow the index to find the record has nothing to do with the number of read locks.

# IX.  More Notes : To get better prepared for final
* Why do we need the conflict serializability at all?
    * Serializability is more preferable, but there's no way to check/guarantee serializablity. 
    * We have simple rules/algorithm to check conflict serializability.
    * So, in combination with lock-based concurrency control, the conflict serializability gives us a systematic way of serialization, which will save computational resources.

* The image below simply explains the relationship between Serial, Serializable, and Conflict Serializable. 
![](https://github.com/Practical-Theorist/w4111proj1/blob/master/serial.png)   
    * There could be schedules that are Serializable but not Conflict Serializable. However, checking if a schedule is Serializable is very hard (NP-complete problem). Hence, sometimes checking if schedules are Conflict Serializable is usually the case as we do not have an efficient way to determine if a schedule is Serializable.


![](https://cloud.githubusercontent.com/assets/17611263/21064322/2c2c6334-be28-11e6-8c62-79006e1d8ba7.png)

* Caution! : Conflicts are *between* transactions
    * This is to keep in mind that, those 3 conflicts(RW,WR,WW) are for *between* transactions. Everyone may know that, but when in exams with complex schedules, it is easy to forget.

    * example 1) Unrepeatable Read
        * T1 tries to read A again (for whatever reason), but it was changed by T2.
            * T1: `r(A)`&emsp;&emsp; `r(A)`
            * T2: &emsp;&emsp;`w(A)`

    * example 2) *NO* Unrepeatable Read
        * There is WR in T2, but they're all in T2. No repeated reads in T1. So we're fine.
            * T1: `r(A)`&emsp;&emsp;
            * T2: &emsp;&emsp;`w(A) r(a)`

    * example 3) Lost Write
        * T2 wrote A, but soon after T1 overwrote A. So it was lost *by other transaction*.
            * T1: `r(A)`&emsp;&emsp; `w(A)`
            * T2: &emsp;&emsp;`w(A)`

    * example 4) NO Lost Write
        * T2 wrote A, and soon after T2 wrote A again. In this case, we won't say it is lost, because it was done by me.
            * T1: `r(A)`&emsp;&emsp;
            * T2: &emsp;&emsp;`w(A) w(A)`

    * example 5) Dirty Read
        * T1 wrote A, and tries to read A soon. But T2 cuts in and wrote A just before T1 read A again. So, we say A is *corrupted* by T2. Well, in T1's point of view.
            * T1: `w(A)`&emsp;&emsp; `r(A)`
            * T2: &emsp;&emsp;`w(A)`

    * example 6) NO Dirty Read
        * T2 wrote A, and T2 reads it again. No other transaction corrupted A in the meantime. So it's not dirty.
            * T1: `w(A)`&emsp;&emsp;
            * T2: &emsp;&emsp;`w(A) r(A)`

# X. Examples For Overall Re-cap
* example 1:
    * T1: `R(A)` &emsp; `W(B)` &emsp; &emsp; `R(C)`
    * T2: &emsp; `W(A)` &emsp; `R(C) W(B)` &emsp; `R(C) W(C)`

        * Statement 1: The schedule is serial. (False)
        * Why: The schedule is serial only if each transaction in the schedule is executed one by one without concurrency and interleaving. Clearly it's not the case.

        * Statement 2: The schedule is serializable. (True)
        * Why: There are no convenient methods to judge if it is serializable, just try to switch orders to see if we can get the same result as a serial schedule. First, we observe variable A. We notice that 'W(A)' in T2 is after 'R(A)' in T1, which cannot be switched order. Thus the only serial schedule chance we get that can be the same with this schedule is (T1 T2). Then we observe B. 'W(B)' in T1 could be moved left to the second place because it is originally executed before 'W(B)' in T2. For similar reasons 'R(C)' in T1 could be moved left to the third place that happens. Thus we get a serial schedule (T1 T2) which means the schedule is a serializable one.

        * Statement 3: The schedule is conflict serializable. (True)
        * Why: There is a convenient method to judge conflict serializable. We put an arrow between all the conflict operations from happening before to after. And then we treat each transaction as a unit to detect if there is a circle (if an arrow is pointed to T1 from T2 and another one from T1 to T2, then there is a circle). If  so, then the schedule is not conflict serializable. In this case, 'R(A)' in T1 points to 'W(A)' in T2, 'W(B)' in T1 points to 'W(B)' in T2, 'R(C)' in T1 points to 'W(C)' in T2. Thus all the arrows are from T1 to T2, which means it is conflict serializable.

        * Statement 4: The schedule exhibits the Dirty Read anomaly. (False)
        * Why: After 'W(A)' in T2, there is no 'R(A)' in T1 afterwards. And it is exactly the same for variable B and C. 

        * Statement 5: The schedule exhibits the Unrepeatable Read anomaly. (True)
        * Why: The 'R(A)' in T1 is unrepeatable considering the 'W(A)' in T2 afterwards. And the same for 'R(C)' in T1 and 'W(C)' in T2.

        * Statement 6: The schedule exhibits the Lost Writes anomaly. (True)
        * Why: Clearly the 'W(B)' in T2 overwrites the result of 'W(B)' in T1.

* example 2:
    * T1: &emsp; &emsp; &emsp; &emsp; `R(A)` &emsp; `W(B)`
    * T2: `R(B) W(A)` &emsp; &emsp; &emsp; &emsp; `W(B)`
    * T3: &emsp; &emsp; &emsp; &emsp; &emsp;`R(A)` &emsp; &emsp; &emsp; `W(B)`

        * Statement 1: The schedule is serial. (False)
        * Why: Clearly it's not.

        * Statement 2: The schedule is serializable. (True)
        * Why: It is quite tricky here. 'W(B)' in T3 overwrites the result of 'W(B)' in T2 thus the final result of variable B is assigned by T3.W(B) . Thus the order of 'W(B)' in T1 and T2 does not matter, we can switch the order of these two 'W(B)'s. Then 'W(B)' in T2 can be moved left to the third place. The order of 'W(B)' in T1 and 'R(A)' in T3 can be switched. Finally we get a serial schedule (T2 T1 T3).

        * Statement 3: The schedule is conflict serializable. (False)
        * Why: There is an arrow from 'W(A)' in T2 to 'R(A)' in T1 and another one from 'W(B)' in T1 to 'W(B)' in T2, which generates a circle.

* example 3:
    * T1: &emsp; `R(A)` &emsp;  &emsp; `W(B)` &emsp; &emsp; &emsp; &emsp; &emsp; &emsp; `R(C)`
    * T2: `W(A)` &emsp; `R(C)` &emsp;  &emsp; `W(B) R(C) W(C)`

        * Statement 1: The schedule exhibits the Dirty Read anomaly. (True)
        * Why: After 'W(A)' in T2, there is a 'R(A)' in T1 afterwards. And it is the same for C.

        * Statement 2: The schedule exhibits the Unrepeatable Read anomaly. (False)
        * Why: There is pitfall here. The 'R(C)'s before 'W(C)' are all in T2, and 'R(C)' in T1 is after 'W(C)'. thus there is no unrepeatable read anomaly.

        * Statement 3: The schedule exhibits the Lost Writes anomaly. (True)
        * Why: Clearly the 'W(B)' in T2 overwrites the result of 'W(B)' in T1. 