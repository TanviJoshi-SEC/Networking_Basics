# DSA & Algorithms Basics (Notes for Security Context)

## Core Data Structures
* **Stack:** LIFO (Last In, First Out). Operations: push, pop.
* **Linear Queue:** FIFO (First In, First Out). Operations: enqueue, dequeue.
* **Singly Linked List:** Nodes connected via pointers; dynamic size.

## Searching & Sorting
* **Binary Search:** Works on sorted arrays; divides search space in half.
* **Bubble Sort:** Repeatedly swaps adjacent elements if out of order.
* **Merge Sort:** Divide-and-conquer sorting.
* **Quick Sort:** Picks a pivot and partitions elements around it.

## Security Relevance
* Efficient searching/sorting/log parsing matters when analyzing large security logs.
* Understanding data structures helps in reading code, memory layouts, and algorithm complexity during malware/exploit analysis.

## SQL & Database Security Fundamentals

### 1. ACID Properties (DBMS)
* **Atomicity:** All-or-nothing transaction (either fully completes or rolls back).
* **Consistency:** Database remains in a valid state before and after a transaction.
* **Isolation:** Concurrent transactions do not interfere with each other.
* **Durability:** Once committed, changes persist even after a crash.

### 2. Common Database Keys
* **Primary Key:** Uniquely identifies each row; cannot be NULL.
* **Foreign Key:** Links one table to another and enforces referential integrity.

### 3. SQL Injection (SQLi) Prevention
* SQLi happens when untrusted input is concatenated directly into SQL queries.
* **Prevention:** Use parameterized queries / prepared statements, input validation, and least-privilege database accounts.

# DSA Concepts & Security Context

## Key Concepts Revised
* **Binary Search:** Works on sorted arrays; repeatedly halves search space (O(log n)).
* **Bubble Sort:** Compares adjacent elements and swaps them (O(n²)).
* **Merge Sort / Quick Sort:** Divide-and-conquer sorting algorithms.
* **Stack:** LIFO (Last In, First Out) — push/pop.
* **Queue:** FIFO (First In, First Out) — enqueue/dequeue.
* **Singly Linked List:** Dynamic list of nodes connected by pointers.

## Why DSA Matters in Cybersecurity
* **Log Analysis & Searching:** Fast search/sorting helps process large security logs efficiently.
* **Algorithmic Complexity:** Understanding O(n) vs O(log n) helps identify performance bottlenecks and DoS/brute-force risks.
* **Memory & Data Structures:** Linked lists, stacks, and queues appear in exploit analysis, packet buffers, and malware behavior tracing.
