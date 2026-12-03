
# Multidimensional XOR-Based PIR Without Covering Codes

## 1. Introduction

The multidimensional PIR construction extends the basic two-server XOR-based PIR protocol to multiple dimensions.

Instead of using only two servers, it uses:

\[
\boxed{2^d\text{ virtual servers}}
\]

where \(d\) is the number of dimensions.

The database is arranged as a multidimensional cube, and the user generates random subsets independently for each dimension.

Each server computes the XOR of the database entries in its selected subarray.

The user XORs all server responses to recover the requested database bit.

This document explains the original multidimensional construction, without covering-code optimization or server emulation.

---

## 2. Notation and Database Structure

Let:

| Symbol | Meaning |
|---|---|
| \(n\) | Number of database bits |
| \(d\) | Number of dimensions |
| \(\ell\) | Length of each dimension |
| \(i=(i_1,\ldots,i_d)\) | Target database coordinate |
| \(2^d\) | Number of servers |

Assume:

\[
n=\ell^d
\]

Therefore:

\[
\boxed{\ell=n^{1/d}}
\]

The database is arranged as a \(d\)-dimensional array.

### Examples

| Dimensions | Database structure | Number of entries |
|---|---|---|
| \(d=1\) | Array | \(\ell\) |
| \(d=2\) | Matrix | \(\ell^2\) |
| \(d=3\) | Cube | \(\ell^3\) |
| \(d=4\) | 4-dimensional array | \(\ell^4\) |

For a three-dimensional database:

```text
             3D Database
             -----------
             3 × 3 × 3

        Dimension 1: Rows
        Dimension 2: Columns
        Dimension 3: Depth
```

A database entry is represented as:

\[
x_{a_1,a_2,\ldots,a_d}
\]

The user wants:

\[
x_{i_1,i_2,\ldots,i_d}
\]

---

## 3. Random Query Generation

The user independently selects a random subset for each dimension.

For dimension \(t\):

\[
S_t^0\subseteq[\ell]
\]

Then the user creates:

\[
S_t^1=S_t^0\oplus i_t
\]

Here, toggling means:

- Remove \(i_t\) if it is already present.
- Add \(i_t\) if it is absent.

Thus, each dimension has two possible query subsets:

\[
S_t^0,\quad S_t^1
\]

The subsets are independently generated across dimensions.

---

## 4. Why Are There 2^d Servers?

Each server chooses one of the two subset options in every dimension.

For every dimension, the server label contains either:

- 0: use \(S_t^0\).
- 1: use \(S_t^1\).

A server is identified by a binary string:

\[
\alpha=(\alpha_1,\alpha_2,\ldots,\alpha_d)
\]

where:

\[
\alpha_t\in\{0,1\}
\]

Since there are two choices for each of the \(d\) dimensions:

\[
\boxed{\text{Number of servers}=2^d}
\]

### Example: d = 2

There are:

\[
2^2=4
\]

servers:

```text
00
01
10
11
```

### Example: d = 3

There are:

\[
2^3=8
\]

servers:

```text
000
001
010
011
100
101
110
111
```

Each server receives a different combination of the random subsets.

---

## 5. Query Distribution

The general rule is:

\[
Q_\alpha=
(S_1^{\alpha_1},S_2^{\alpha_2},\ldots,S_d^{\alpha_d})
\]

For \(d=3\):

| Server | Dimension 1 | Dimension 2 | Dimension 3 |
|---|---|---|---|
| 000 | \(S_1^0\) | \(S_2^0\) | \(S_3^0\) |
| 001 | \(S_1^0\) | \(S_2^0\) | \(S_3^1\) |
| 010 | \(S_1^0\) | \(S_2^1\) | \(S_3^0\) |
| 011 | \(S_1^0\) | \(S_2^1\) | \(S_3^1\) |
| 100 | \(S_1^1\) | \(S_2^0\) | \(S_3^0\) |
| 101 | \(S_1^1\) | \(S_2^0\) | \(S_3^1\) |
| 110 | \(S_1^1\) | \(S_2^1\) | \(S_3^0\) |
| 111 | \(S_1^1\) | \(S_2^1\) | \(S_3^1\) |

Each server receives exactly one subset per dimension.

---

## 6. Server Computation

Each server calculates the XOR of every database entry in its selected multidimensional subarray.

For server \(\alpha\):

\[
\boxed{
A_\alpha=
\bigoplus_{a_1\in S_1^{\alpha_1}}
\cdots
\bigoplus_{a_d\in S_d^{\alpha_d}}
x_{a_1,\ldots,a_d}
}
\]

The server returns one bit.

The user receives \(2^d\) answers.

---

# 7. Worked Example: d = 2

Let:

\[
d=2,\quad \ell=3
\]

Therefore:

\[
n=3^2=9
\]

The database is:

| | Column 1 | Column 2 | Column 3 |
|---|---:|---:|---:|
| Row 1 | 0 | 1 | 1 |
| Row 2 | 1 | 0 | 1 |
| Row 3 | 0 | 1 | 0 |

Suppose the user wants:

\[
x_{23}=1
\]

Therefore:

\[
i=(2,3)
\]

## Step 1: Generate random subsets

Suppose the user selects:

\[
S_1^0=\{1,2\}
\]

\[
S_2^0=\{1,3\}
\]

Toggle the target coordinates:

\[
S_1^1=S_1^0\oplus2=\{1\}
\]

\[
S_2^1=S_2^0\oplus3=\{1\}
\]

## Step 2: Send queries

There are four servers:

```text
             User
              |
         Target x23
              |
        Random subsets
          /       \
         /         \
       S1          S2
      /  \        /  \
     0    1      0    1
```

The four query combinations are:

| Server | Rows | Columns |
|---|---|---|
| 00 | {1,2} | {1,3} |
| 01 | {1,2} | {1} |
| 10 | {1} | {1,3} |
| 11 | {1} | {1} |

## Step 3: Calculate answers

**Server 00**

\[
A_{00}=x_{11}\oplus x_{13}\oplus x_{21}\oplus x_{23}
\]

\[
=0\oplus1\oplus1\oplus1
\]

\[
\boxed{A_{00}=1}
\]

**Server 01**

\[
A_{01}=x_{11}\oplus x_{21}
\]

\[
=0\oplus1
\]

\[
\boxed{A_{01}=1}
\]

**Server 10**

\[
A_{10}=x_{11}\oplus x_{13}
\]

\[
=0\oplus1
\]

\[
\boxed{A_{10}=1}
\]

**Server 11**

\[
A_{11}=x_{11}
\]

\[
\boxed{A_{11}=0}
\]

## Step 4: Reconstruction

\[
x_{23}=A_{00}\oplus A_{01}\oplus A_{10}\oplus A_{11}
\]

\[
=1\oplus1\oplus1\oplus0
\]

\[
\boxed{x_{23}=1}
\]

The requested bit is recovered.

---

# 8. Why Does Reconstruction Work?

Consider the database entry:

\[
x_{a_1,a_2,\ldots,a_d}
\]

It may appear in multiple server responses.

When we XOR all \(2^d\) answers, the target appears exactly once.

Every non-target entry appears an even number of times or zero times.

## Example for d = 2

For the earlier example:

| Database entry | Appearance count |
|---|---:|
| \(x_{11}\) | 4 |
| \(x_{13}\) | 2 |
| \(x_{21}\) | 2 |
| \(x_{23}\) (target) | 1 |

Therefore:

\[
x_{11}\oplus x_{11}\oplus x_{11}\oplus x_{11}=0
\]

\[
x_{13}\oplus x_{13}=0
\]

\[
x_{21}\oplus x_{21}=0
\]

Only:

\[
x_{23}
\]

remains.

Thus:

\[
\boxed{\bigoplus_{\alpha\in\{0,1\}^d}A_\alpha=x_i}
\]

---

# 9. Worked Example: d = 3

Now consider a three-dimensional database.

Let:

\[
d=3,\quad \ell=3
\]

Then:

\[
n=3^3=27
\]

The database is a \(3\times3\times3\) cube.

Suppose the user wants:

\[
x_{2,3,2}
\]

Therefore:

\[
i=(2,3,2)
\]

## Step 1: Generate random subsets

Suppose:

\[
S_1^0=\{1,2\}
\]

\[
S_2^0=\{1,3\}
\]

\[
S_3^0=\{1,3\}
\]

Toggle the target coordinate in each dimension:

\[
S_1^1=\{1\}
\]

\[
S_2^1=\{1\}
\]

\[
S_3^1=\{1\}
\]

## Step 2: The eight server queries

| Server | Query |
|---|---|
| 000 | \(S_1^0,S_2^0,S_3^0\) |
| 001 | \(S_1^0,S_2^0,S_3^1\) |
| 010 | \(S_1^0,S_2^1,S_3^0\) |
| 011 | \(S_1^0,S_2^1,S_3^1\) |
| 100 | \(S_1^1,S_2^0,S_3^0\) |
| 101 | \(S_1^1,S_2^0,S_3^1\) |
| 110 | \(S_1^1,S_2^1,S_3^0\) |
| 111 | \(S_1^1,S_2^1,S_3^1\) |

Each server calculates the XOR of the selected 3D subcube.

## Step 3: Server responses

Each server returns one bit:

```text
          8 Virtual Servers
        / / / / / / / /
       A000 A001 ... A111
              |
              |
       XOR all responses
              |
              v
       Requested database bit
```

The user calculates:

\[
\begin{aligned}
x_{232}={}&A_{000}\oplus A_{001}\oplus A_{010}\oplus A_{011}\\
&\oplus A_{100}\oplus A_{101}\oplus A_{110}\oplus A_{111}
\end{aligned}
\]

The non-target entries cancel in pairs.

---

# 10. Privacy Analysis

The construction provides privacy against individual servers.

For every dimension \(t\):

\[
S_t^0
\]

is selected uniformly at random.

The second subset is:

\[
S_t^1=S_t^0\oplus i_t
\]

Toggling a fixed coordinate is a bijection over all possible subsets.

Therefore:

\[
S_t^1
\]

is also uniformly random.

An individual server receives one subset per dimension. Its query distribution is independent of the target coordinate.

### Non-collusion assumption

The servers must not share their queries.

If servers collude, they may compare the two subset choices in each dimension and infer the target coordinate.

---

# 11. Communication Complexity

We count total bits sent by the user and the servers.

Recall:

\[
n=\ell^d
\]

There are:

\[
2^d
\]

servers.

Each server receives:

- \(d\) subsets.
- Each subset contains \(\ell\) bits.

Therefore, upload per server is:

\[
d\ell
\]

Each server returns one XOR bit.

## 11.1 Upload

\[
U=2^d d\ell
\]

## 11.2 Download

\[
D=2^d
\]

## 11.3 Total Communication

\[
C=U+D
\]

\[
C=2^d d\ell+2^d
\]

\[
\boxed{C=2^d(d\ell+1)}
\]

Since:

\[
\ell=n^{1/d}
\]

the final expression is:

\[
\boxed{
C_{\text{original}}
=2^d(dn^{1/d}+1)
}
\]

This is the communication complexity of the original multidimensional construction without covering-code emulation.

---

# 12. Numerical Communication Example

Consider:

\[
d=3,\quad n=27
\]

Therefore:

\[
\ell=27^{1/3}=3
\]

Number of servers:

\[
2^3=8
\]

## Upload

Each server receives:

\[
d\ell=3\times3=9\text{ bits}
\]

Total upload:

\[
U=8\times9=72\text{ bits}
\]

## Download

Each server returns one bit:

\[
D=8\text{ bits}
\]

## Total

\[
C=72+8
\]

\[
\boxed{C=80\text{ bits}}
\]

---

# 13. Advantages and Limitations

## Advantages

- Extends the basic two-server XOR-PIR idea to multiple dimensions.
- Uses simple XOR operations.
- Provides information-theoretic privacy against individual servers.
- Each server returns only one answer bit.
- The construction is conceptually simple.

## Limitations

- Number of servers grows exponentially with dimension:

\[
2^d
\]

- Upload communication can be large.
- Every server stores the entire database.
- Requires non-colluding servers.
- Increasing the number of dimensions increases the number of participating servers.

---

# 14. Quick Revision Sheet

| Concept | Formula |
|---|---|
| Database size | \(n=\ell^d\) |
| Side length | \(\ell=n^{1/d}\) |
| Target coordinate | \((i_1,\ldots,i_d)\) |
| Random subsets | \(S_t^0\) |
| Toggled subsets | \(S_t^1=S_t^0\oplus i_t\) |
| Number of servers | \(2^d\) |
| Query to server \(\alpha\) | \((S_1^{\alpha_1},\ldots,S_d^{\alpha_d})\) |
| Server response | XOR of selected subcube entries |
| Reconstruction | XOR all \(2^d\) answers |
| Upload | \(2^d d\ell\) |
| Download | \(2^d\) |
| Total communication | \(2^d(d\ell+1)\) |
| Equivalent total formula | \(2^d(dn^{1/d}+1)\) |

---

# 15. Key Takeaways

1. The multidimensional protocol generalizes the basic two-server XOR-PIR construction.
2. The database is arranged into a \(d\)-dimensional cube.
3. The user chooses two random subsets per dimension.
4. Every virtual server receives one subset per dimension.
5. There are \(2^d\) possible combinations of subsets.
6. Each server returns one XOR bit.
7. XORing all responses cancels all non-target entries.
8. Each individual server sees a uniformly distributed query.
9. The construction assumes non-colluding servers.
10. Total communication is:

\[
\boxed{2^d(dn^{1/d}+1)}
\]

**One-line intuition:**

The multidimensional protocol uses \(2^d\) combinations of random subsets. Every server returns an XOR of its selected subcube, and XORing all responses cancels every non-target database entry, leaving the requested bit.
