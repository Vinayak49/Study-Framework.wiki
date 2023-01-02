## Problem Statement
We encounter collisions while populating any hash table. We need techniques to resolve these collisions. 

## What is collision?
Collision is condition when a hash function results same value for two keys.

## Collision resolution techniques
When a collision is encountered, we use following techniques to resolve those collisions-
1. **Closed Addressing (Open Hashing)**
   1. Chaining
2. **Open Addressing (Closed Hashing)**
   1. Linear probing
   2. Quadratic probing
   3. Random probing
   4. Double hashing

## 1. Closed Addressing
**1. Chaining**-
  1. Hash table is filled as per the hash function.
  2. If a collision is met, a linked list from that node as head is started.
  3. With every collision, the size of Linked List is increased by one and the value is stored.
  4. It requires extra space.
  5. Unlimited number of elements can be stored.

## 2. Open Addressing
**1. Linear probing**-
  1. If a collision is met, then the new element is put at the just next position of the current key in the hash table.
  2. If **L = h(k)** is Hash function and we have a collision.
  3. Then new position will follow **L(new) = (L+i) mod m** [L = position and i = number of collisions]
  4. Mod is used because if we reach the last index file facing collisions we can go to first element again.
  5. Problem was Primary clustering, thus quadratic probing was introduced.

**2. Quadratic probing**-
  1. At any collision, the new position is calculated by squaring the number of elements filled after it.
  2. It is similar to linear probing but rather than finding the new element linearly, it squares the 'i'.
  3. **L(new) = (L + i^2) mod m.**
  4. Problem was Secondary clustering 

**3. Random probing**
  1. This is not a popular method but a base for double hashing method.
  2. This is similar to linear probing.
  3. Here, in the collision function, we multiply a random number which is constant for all collisions is multiplied to 'i'.
  4. **L(new) = (L + i*r) mod m.**
  5. This also had problem of Secondary clustering.

**4. Double hashing**
  1. Double hashing is similar to random probing.
  2. The value of r variable is calculated using an another hash function.
  3. So we need two hash functions in this method.
  4. Hash function => L = Hash1(k). // single hashing
  5. Random variable => r = Hash2(k) // Double hashing
  6. L(new) = (L + r) mod m.

