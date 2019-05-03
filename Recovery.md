### In this section, we want to learn the challenge about recover database from crash. By building a proper log system, the difficulties we are facing should be solved.

# Purpose
A crash could happen at any point in time, we can’t control it.

## Transaction failures:

### Logical Errors:
Transaction cannot complete due to some internal error condition (e.g., integrity constraint violation).

### Internal State Errors:
DBMS must terminate an active transaction due to an error condition (e.g., deadlock).

### Software Failure:
Problem with the DBMS implementation (e.g., uncaught divide-by-zero exception).

### Hardware Failure:
1.The computer hosting the DBMS crashes (e.g., power plug gets pulled).
2.Fail-stop Assumption: Non-volatile storage contents are assumed to not be corrupted by system crash.

### STORAGE MEDIA FAILURE
Non-Repairable Hardware Failure:
1.A head crash or similar disk failure destroys all or part of non-volatile storage.

2.Destruction is assumed to be detectable (e.g., disk controller use checksums to detect 
failures).(No DBMS can recover from this! Database must be restored from archived version!!!)

Reminder: This is the architecture of a DBMS
![image](https://github.com/Practical-Theorist/w4111proj1/blob/master/DBMS.png)

The picture above gives you an idea of how the DBMS work and where is the lock manager, log manager, and transaction manager.

## Motivation

Given the unpredictable nature of crashes, it is important that there exists a standard way of deciding
what information to retain and/or discard in order to remain _correct_. To this extent, a recovery agent needs to carry out the following:

1. Identify which transactions were committed before the crash 

2. Undo all the changes that have not been committed

3. Redo anything that has committed 

P.S. : It sometimes helps to think of 'committed' as 'promised to the user'. In other words, when a transaction commits, the database promises the user that their results will be returned/changes will persist **even in the event of a crash**.

These three points form the very basis of ARIES Recovery Algorithm which is discussed in more detail further down.

## Recovery and ACID Properties

As we saw [here](https://github.com/w4111/scribenotes/wiki/Transactions#i-terminology), ACID properties form a checklist for concurrency control in DBMS. However, it should be realized that just like [Concurrency Control](https://github.com/w4111/scribenotes/wiki/Transactions) defines correctness during regular and stable operation of a database, Recovery determines correctness in case of a crash or abort. And its the following two properties which Recovery algorithms take of:

**Atomicity**:  
* Either all of a transaction's actions are carried out or none are
* No 'in-flight' transactions persist / reach the user

**Durability**: 
* If a transaction commits, ensure it persists / reaches the user

That is to say, we want to remove the effects of partial transactions from the database. The database may ensure transaction Atomicity by undoing the actions of incomplete transactions. And if the system crashes before the changes made by a completed transaction are written to disk, the system should be Durable and thus be able to restore these changes when it restarts.

## Assumptions

Intuitively, we can ask the database to be able to recover the failure from OS, but it can do nothing about disk failure. Thus, we need to make some assumptions about our system - 
 
* Disk is safe.
* Memory is not.
* Running strict-2PL schedules

## Basic cases

By looking at two basic crash cases, we may find a solution for recovery:

**First case: 'no steal'**
How to prevent uncommitted writes appear after a crash?

Naive solution: Don’t flush modified pages before commit

**Second case: 'force'**
If a crash happens after a commit, how to make the transaction durable?

Naive solution: flush all modified pages

**Problems**: 
- What if a transaction writes 10 pages but crashes after flushing page 1?
  - The second case fails. The disk contains partial results. __Think Atomicity__

- What if a transaction writes 10 pages then aborts?
  - We have no idea how to re-load all modified pages from disk unless we store the data before modification.

- What if a transaction writes 10 pages and crashes right after commit?
  - If no pages were flushed, impossible to restore the written pages. __Think Durability__

- What if a transaction updates all tuples and crashes?
  - We can't re-load all modified pages from disk. That's too big for memory

Can we maintain a record of each change performed by every transaction to ensure we have all the information we need in case of a failure? Enter **Logs**

# Logs

Logs are the _ground truth_. They keep track of actions performed by a transaction, for every transaction. In addition to their actions, Logs also take note of whether a transaction Commits, Aborts or is a victim of a Crash (in which case it is equivalent to an Abort)

Log records are typically much smaller than a data page and contains just enough information so that you can Undo/Redo operations.

From this consideration, Logs should at least contain:

* old & new value
* commit/abort actions
* transaction id & transaction's previous log record

The order of flushing log to disk and flushing data page to disk matters. (More on this in the next section)

## Logging Protocol:

Till this point, you should understand what Logs should contain and their importance during recovery. The following sections aims to explain the protocol for building Logs.

The protocol attempts to do the following:

* Flush log records to disk before data pages persist
* Undo uncommitted records

<img src="https://github.com/cp2923/W4111_sribenote/blob/master/OK.jpg" width="400">

The protocol is OK under this scenario. 

If the crash is after we wrote A to disk, then we have the log record to undo it.

If the crash happened before flushing A to disk, then we don’t need to undo it.

<img src="https://github.com/cp2923/W4111_sribenote/blob/master/Bad.jpg" width="450">

If the crash is after we wrote A to disk, this is alright since we have enough information to re-run T1 to reproduce the correct state at the point of the crash.

If the crash happens right when T1 commits, no log records have been written and thus no recovery possible.

Thus, the protocol is **bad** under this scenario. The next section defines the protocol which overcomes the shortcomings faced while logging till now.

## Write-ahead logging (WAL)

This is a set of rules to ensure robust logging and thus enable Undo and Redo operations while running Recovery:

* Persist log records before data pages persisted - **guarantees UNDO info**
* Persist all log records before commit - **guarantees REDO info**
* Log is ordered, if a record is flushed, all previous records must be flushed before it

(where Persist ~ Write to Disk)

Also works in other systems. This is a way to recover from failure.

Now that we have covered how to store Logs, we can define the algorithm which makes use of this logging protocol.

## Aries Recovery Algorithm

_Use WAL during normal database operation_

This algorithm approaches to recover the database using the following 3 phases:

1. **Analysis:** 
* Analyzes the log to find status of all transactions
* In more detail, scan the log forward (from most recent checkpoint) to identify all transactions that were active, and also all dirty pages in the buffer pool, as of the time of the crash
* Identifies whether a transaction has committed or its in-flight / Aborted

2. **Redo:** 
* Redo transactions that were committed but not in the database
* In more detail, redo all updates to dirty pages in the buffer pool, as needed, to ensure that all logged updates are in fact carried out and written to disk (establishes state to recover from)
* This ensures **Atomicity** and **Durability**
* At this point, at same state as the moment of crash

3. **Undo:** 
* Undo partial (in flight) transactions that not been committed
* Undo writes of all transactions that were active at the crash (by restoring the value before a update, which is found in the log record for the update) by working backward in the log. (A bit of care must be taken to accommodate the case of a crash occurring during the recovery process!) 
* This ensures **Atomicity**.

## Examples
<img src="https://github.com/cp2923/W4111_sribenote/blob/master/crash1.jpg" width="450">

First phase: If crash at this time, T1 is committed but not flushed while T2 is not committed but flushed. 

The second phase: redo op5 

The third phase: undo op6.

What If crash happens while recovering like shown in the picture?

<img src="https://github.com/cp2923/W4111_sribenote/blob/master/crash2.jpg" width="450">

We need to redo undo op6. But T1 already commits, we need to save what has been finished by T1, and also undo op6. So we need to follow the order of log, first redo op5, when it arrives op6, undo it.
**So we also need to record redo and undo**

## Summary

1. WAL protocol: flush log to disk before commit 

2. ARIES Algorithm:
*	Redo for durability and atomicity
*	Undo for atomicity
*	Redo all committed writes,  Undo actions of uncommitted transactions
*	Enables transactions bigger than memory!

3. Buffer pool (database) can write RAM pages to disk any time

4. Tables are just views of log.

5. Recover to the moment of the crash, then undo all non-committed operations

## Four kinds of Durability
We need to know the kind of guarantees we need to make things work. 
* Transaction:  All or nothing, write randomly
* Log:  Always have a complete prefix
* Disk: After flush, written pages will survive
* Physics: No idea how this works

## Takeaways

* What is correctness in the event of a crash

* Importance of Logs

* Understand Write Ahead Logging, what it provides and how

* ARIES Recovery Algorithm and its steps

* How REDO ensures Durability and Atomicity and Undo ensures Atomicity

* Given an executed schedule and a log file, run the proper sequence of Redo/Undo

* Given a recovery plan, say whether it will result in a correct state if a crash happens at ANY point

* Given a recovery plan, identify the point at which a crash will result in an incorrect recovery

## More Examples

1. Example 1:

**Given the Redo log and current disk state. Reconstruct the state of database after recovery:**

Redo Log:
```
transaction          operation
          A          w=50
          B          y=60
          C          x=70
          D          z=80
          B          COMMIT
          C          y=90
          A          w=100
          C          COMMIT
```
On disk state:
```
item_id        value
      w        1
      x        2
      y        3
      z        4
```
In the log file, we can see that only transaction B and C committed, therefore, we need to redo operations did by transaction B and C. Therefore, y firstly was assigned a value 60 and then modified by C to 90. So y should have value 90. Transaction C also assign x a value 70. Therefore, the disk state after reconstruction should be:

```
item_id        value
      w        1
      x        70
      y        90
      z        4
```

2. Example 2:

**Given the following log writes, decide whether those writes guarantee correct recovery after a crash at any time:**

1). 

```
1. BEGIN;
2. Write(A)
3. Write(B)
4. flush log record for "Write(A)" to disk
5. flush A to disk
6. flush log record for "Write(B)" to disk
7. flush B to disk
9. flush log record for COMMIT to disk
10 COMMIT;
```

This sequence of operations guarantees correct recovery after a crash at any time. Every time it writes data to disk, the log record for that record is already in the disk. eg. Before flushing A to disk, we already have flushed a log for write(A) into disk, which makes sure that it can be recovered. This sequence of operations actually strictly follows the write-ahead protocol mentioned during the lecture, which ensures the recovery of data after a crash at any time.

2). 

```
1. write A
2. flush A
3. flush log record for "Write A"
4. flush log record for "COMMIT"
5. COMMIT
```

This sequence of operations cannot guarantee correct recovery after a crash at any time. Since if we have a crash after step 2, the transaction does not actually commit and any operations should be redone, however, we cannot find the log of Write A, since we have not flushed the log into the disk yet. So if there is a crush after 2, the system could go wrong.