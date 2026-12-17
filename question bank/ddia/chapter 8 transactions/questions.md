# DDIA chapter 8: Transactions—questions

Questions on the Transactions chapter of *Designing Data-Intensive Applications*. Answers are in [answers.md](answers.md).

### 1. ACID and the odd one out
What does each letter in ACID stand for, and why is the "C" (consistency) better seen as a property of the application than of the database?

### 2. Two meanings of atomicity
How does atomicity in ACID differ from atomicity in multi-threaded programming?

### 3. Dirty reads and dirty writes
What are a dirty read and a dirty write? How does read committed isolation prevent each?

### 4. The missing $100
During a transfer between two accounts, a user sees a combined balance $100 lower than expected, although no money was lost. What is this anomaly called, and which isolation level prevents it?

### 5. MVCC visibility
How does multi-version concurrency control implement snapshot isolation, and how does the database decide which row versions a transaction can see?

### 6. Lost update
Two users both read a counter of 42, increment it and write 43. What is this problem called, and what are ways to prevent it?

### 7. Write skew
Explain write skew with the doctors-on-call example. Why doesn't snapshot isolation prevent it, and why is it harder to fix than a lost update?

### 8. Phantoms
What is a phantom, how does materializing conflicts address it, and why is that a last resort?

### 9. Three roads to serializability
Compare actual serial execution, two-phase locking and serializable snapshot isolation. Give each one's main advantage and limitation.

### 10. Lock types in 2PL
In two-phase locking, what are shared and exclusive locks? What are predicate locks and index-range locks, and why do index-range locks exist?
