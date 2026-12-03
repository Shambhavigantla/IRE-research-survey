
# Basic Two-Server XOR-Based PIR

## 1. Introduction

Private Information Retrieval (PIR) allows a user to retrieve a particular database element without revealing which element they are interested in.

In the basic two-server XOR-based PIR protocol:

- There are two non-colluding servers.
- Both servers hold an identical copy of the database.
- The user wants to retrieve one database bit.
- Each server receives a query that looks uniformly random.
- The user combines the two server responses to recover the requested bit.

The central idea is to use randomness and XOR operations so that the requested database bit is recovered without revealing its index to either individual server.

---

## 2. Problem Setup

Let the database be:

\[
X=(x_1,x_2,\ldots,x_n)
\]

where each database element is a bit:

\[
x_i\in\{0,1\}
\]

Suppose the user wants to retrieve:

\[
x_i
\]

where \(i\in[n]\).

The user must retrieve this bit without revealing the index \(i\) to either server.

Both servers possess the same database:

```text
          Database X
         /          \
        /            \
   Server 1        Server 2
```

The servers are assumed to be non-colluding.

This means they do not communicate with each other or share their queries.

---

## 3. Protocol Overview

The protocol has three main steps:

1. Generate random queries.
2. Send one query to each server.
3. XOR the server responses to recover the target bit.

### Step 1: Generate a random subset

The user independently chooses a uniformly random subset:

\[
S\subseteq[n]
\]

Every database index has an equal probability of being included.

The user creates a second subset:

\[
S'=S\oplus i
\]

Here, \(S\oplus i\) means toggling membership of index \(i\).

- If \(i\in S\), remove it.
- If \(i\notin S\), add it.

All other indices remain unchanged.

### Step 2: Send queries

The user sends:

| Server | Query |
|---|---|
| Server 1 | \(S\) |
| Server 2 | \(S\oplus i\) |

### Step 3: Server responses

Each server XORs the database elements corresponding to the received subset.

Server 1 returns:

\[
A_1=\bigoplus_{j\in S}x_j
\]

Server 2 returns:

\[
A_2=\bigoplus_{j\in S\oplus i}x_j
\]

### Step 4: Reconstruct the requested bit

The user XORs both answers:

\[
A_1\oplus A_2
\]

Every element other than \(x_i\) appears in both responses or neither response.

The target element appears in exactly one response.

Therefore:

\[
\boxed{A_1\oplus A_2=x_i}
\]

---

## 4. Worked Example

Suppose the database contains 5 bits:

\[
X=(1,0,1,1,0)
\]

The user wants:

\[
x_3=1
\]

Therefore:

\[
i=3
\]

### Step 1: Select a random subset

Suppose the user randomly selects:

\[
S=\{1,2,4\}
\]

The bit-vector representation is:

```text
Database indices:  1 2 3 4 5
Selected subset:   1 1 0 1 0
```

Therefore:

\[
S=11010
\]

### Step 2: Toggle the target index

The target index is:

\[
i=3
\]

Since index 3 is not present in \(S\), we add it.

\[
S'=S\oplus3
\]

Bit-vector operation:

```text
Original S:  11010
Toggle i=3:  00100
             -----
New S':      11110
```

Thus:

\[
S'=\{1,2,3,4\}
\]

### Step 3: Send queries

```text
             User
              |
       Wants x3 = 1
              |
       Random subset S
           11010
          /     \
         /       \
    Server 1   Server 2
      11010      11110
```

### Step 4: Calculate server responses

**Server 1**

It receives:

\[
S=\{1,2,4\}
\]

It calculates:

\[
A_1=x_1\oplus x_2\oplus x_4
\]

Substitute the values:

\[
A_1=1\oplus0\oplus1
\]

\[
\boxed{A_1=0}
\]

**Server 2**

It receives:

\[
S'=\{1,2,3,4\}
\]

It calculates:

\[
A_2=x_1\oplus x_2\oplus x_3\oplus x_4
\]

Substitute:

\[
A_2=1\oplus0\oplus1\oplus1
\]

\[
\boxed{A_2=1}
\]

### Step 5: Recover the target

The user XORs the responses:

\[
A_1\oplus A_2=0\oplus1
\]

\[
\boxed{x_3=1}
\]

The requested bit is successfully retrieved.

---

## 5. Why Does XOR Work?

Consider the two responses:

\[
A_1=x_1\oplus x_2\oplus x_4
\]

\[
A_2=x_1\oplus x_2\oplus x_3\oplus x_4
\]

Combining:

\[
A_1\oplus A_2
\]

\[
=x_1\oplus x_2\oplus x_4
\oplus x_1\oplus x_2\oplus x_3\oplus x_4
\]

Rearranging:

\[
=(x_1\oplus x_1)
\oplus(x_2\oplus x_2)
\oplus(x_4\oplus x_4)
\oplus x_3
\]

Since:

\[
a\oplus a=0
\]

we get:

\[
=0\oplus0\oplus0\oplus x_3
\]

Therefore:

\[
\boxed{A_1\oplus A_2=x_3}
\]

This cancellation property is the foundation of the protocol.

---

## 6. Why Is the Protocol Private?

The user chooses \(S\) uniformly at random.

Server 1 sees:

\[
S
\]

Server 2 sees:

\[
S\oplus i
\]

Both queries have uniform distributions independent of the requested index.

### Server 1

It receives a uniformly random subset.

Therefore, it cannot determine which index the user wants.

### Server 2

Toggling a fixed index in a uniformly random subset is a bijection over all possible subsets.

Therefore, \(S\oplus i\) is also uniformly random.

Server 2 cannot determine the target index either.

### Important assumption: Non-colluding servers

If both servers communicate and compare their queries, they can identify which index differs.

Therefore, the protocol guarantees privacy against an individual server, not against colluding servers.

---

## 7. Communication Complexity

Communication complexity counts the number of bits transmitted between the user and servers.

Assume the database has \(n\) bits.

### Upload

The user sends:

- \(n\) bits to Server 1.
- \(n\) bits to Server 2.

Therefore:

\[
U=2n
\]

### Download

Each server returns one XOR bit.

Therefore:

\[
D=2
\]

### Total Communication

\[
C=U+D
\]

\[
\boxed{C=2n+2}
\]

The communication complexity is:

\[
\boxed{O(n)}
\]

The protocol provides information-theoretic privacy, but communication grows linearly with the database size.

---

## 8. Advantages and Limitations

### Advantages

- Simple construction.
- Information-theoretic privacy against individual servers.
- No computational hardness assumption is required for privacy.
- Easy to understand and implement.
- Uses simple XOR operations.

### Limitations

- Requires two non-colluding servers.
- Both servers must store the complete database.
- Upload communication is large.
- Each server receives \(n\) query bits.
- Total communication is linear in database size.

---

## 9. Quick Revision

| Concept | Explanation |
|---|---|
| Database | \(X=(x_1,\ldots,x_n)\) |
| Target | \(x_i\) |
| Random query | \(S\) |
| Second query | \(S\oplus i\) |
| Server 1 response | \(\bigoplus_{j\in S}x_j\) |
| Server 2 response | \(\bigoplus_{j\in S\oplus i}x_j\) |
| Reconstruction | \(A_1\oplus A_2=x_i\) |
| Upload | \(2n\) bits |
| Download | 2 bits |
| Total | \(2n+2\) bits |
| Privacy assumption | Non-colluding servers |

### Key Intuition

The user creates two random-looking queries that differ only at the requested index. The servers independently calculate XOR responses. When the user XORs the responses, all unwanted database elements cancel, leaving only the requested bit.
