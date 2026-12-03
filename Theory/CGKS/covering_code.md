
# Multidimensional PIR Using Covering Codes

## Complete Reference Notes

This document explains:

1. Basic XOR-based PIR.
2. Multidimensional PIR construction.
3. How the \(2^d\) virtual servers work.
4. Subset representation using bit vectors.
5. Covering codes and Hamming distance.
6. Emulating virtual servers using actual servers.
7. Worked examples for \(d=2\) and \(d=3\).
8. Communication complexity derivation.
9. How the parameter \(k\) is selected.
10. Comparison between the original and covering-code schemes.

---

# 1. Basic Notation

| Symbol | Meaning |
|---|---|
| \(n\) | Number of database bits |
| \(d\) | Number of dimensions |
| \(\ell\) | Length of each dimension |
| \(i=(i_1,\ldots,i_d)\) | Target database coordinate |
| \(2^d\) | Number of virtual servers |
| \(k\) | Number of actual servers selected using a covering code |

We assume:

\[
n=\ell^d
\]

Therefore:

\[
\ell=n^{1/d}
\]

The database is arranged as a \(d\)-dimensional cube, with each dimension having length \(\ell\).

For example:

- \(d=1\): a one-dimensional array.
- \(d=2\): a two-dimensional matrix.
- \(d=3\): a three-dimensional cube.

All database entries are bits, and server responses are calculated using XOR.

---

# 2. Basic XOR-Based PIR Idea

Suppose a user wants database bit \(x_i\), without revealing its index to an individual server.

The user randomly selects a subset:

\[
S\subseteq[n]
\]

The user sends:

- Server 1: \(S\)
- Server 2: \(S\oplus i\)

Here, \(S\oplus i\) means toggling the membership of index \(i\).

Each server returns the XOR of the database elements in its received subset.

\[
A_1=\bigoplus_{j\in S}x_j
\]

\[
A_2=\bigoplus_{j\in S\oplus i}x_j
\]

The user XORs the two responses:

\[
A_1\oplus A_2=x_i
\]

Why?

Every element other than \(x_i\) appears twice and cancels:

\[
a\oplus a=0
\]

The target bit appears only once.

### Privacy

Each server sees a uniformly random subset.

Toggling a fixed index in a uniformly random subset preserves uniformity. Therefore, an individual server cannot determine the requested index.

This assumes the servers do not collude.

---

# 3. Multidimensional PIR Construction

Instead of using just one dimension, arrange the database into a \(d\)-dimensional structure.

Assume:

\[
n=\ell^d
\]

The target database entry is:

\[
x_{i_1,i_2,\ldots,i_d}
\]

## Step 1: Generate random subsets

For each dimension \(t\), the user independently selects a random subset:

\[
S_t^0\subseteq[\ell]
\]

The user constructs a second subset:

\[
S_t^1=S_t^0\oplus i_t
\]

Toggling means:

- If \(i_t\) is present, remove it.
- If \(i_t\) is absent, add it.

Thus, every dimension has two possible subsets:

\[
S_t^0,\quad S_t^1
\]

## Step 2: Create virtual servers

Each virtual server is identified by a binary string:

\[
\alpha=(\alpha_1,\alpha_2,\ldots,\alpha_d)
\]

where each \(\alpha_t\in\{0,1\}\).

There are:

\[
\boxed{2^d\text{ virtual servers}}
\]

For example, when \(d=3\), the virtual servers are:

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

## Step 3: Send queries

Virtual server \(\alpha\) receives:

\[
(S_1^{\alpha_1},S_2^{\alpha_2},\ldots,S_d^{\alpha_d})
\]

For example:

| Virtual server | Query received |
|---|---|
| 000 | \(S_1^0,S_2^0,S_3^0\) |
| 001 | \(S_1^0,S_2^0,S_3^1\) |
| 010 | \(S_1^0,S_2^1,S_3^0\) |
| 011 | \(S_1^0,S_2^1,S_3^1\) |
| 100 | \(S_1^1,S_2^0,S_3^0\) |
| 101 | \(S_1^1,S_2^0,S_3^1\) |
| 110 | \(S_1^1,S_2^1,S_3^0\) |
| 111 | \(S_1^1,S_2^1,S_3^1\) |

## Step 4: Server computes XOR

Each server calculates:

\[
A_\alpha=
\bigoplus_{a_1\in S_1^{\alpha_1}}
\cdots
\bigoplus_{a_d\in S_d^{\alpha_d}}
x_{a_1,\ldots,a_d}
\]

In other words, the server XORs every database entry belonging to the selected subarray or subcube.

## Step 5: User reconstructs the target

The user XORs all \(2^d\) responses:

\[
\boxed{
\bigoplus_{\alpha\in\{0,1\}^d}A_\alpha
=x_{i_1,\ldots,i_d}
}
\]

### Why does this work?

Consider any database entry.

- If it is the target entry, it appears exactly once.
- If it is not the target, it appears either zero times or an even number of times.

All non-target entries cancel because:

\[
a\oplus a=0
\]

Only the requested database bit remains.

---

# 4. Worked Example: Two Dimensions

Let:

\[
d=2,\qquad \ell=3,\qquad n=9
\]

The database is a \(3\times3\) matrix:

| | Column 1 | Column 2 | Column 3 |
|---|---:|---:|---:|
| Row 1 | 0 | 1 | 1 |
| Row 2 | 1 | 0 | 1 |
| Row 3 | 0 | 1 | 0 |

The user wants:

\[
x_{23}=1
\]

Therefore:

\[
i=(2,3)
\]

## Step 1: Choose random subsets

Suppose the user chooses:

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

## Step 2: Queries to four servers

Since \(d=2\):

\[
2^2=4
\]

virtual servers are required.

| Server | Selected rows | Selected columns |
|---|---|---|
| 00 | {1,2} | {1,3} |
| 01 | {1,2} | {1} |
| 10 | {1} | {1,3} |
| 11 | {1} | {1} |

## Step 3: Calculate server answers

**Server 00**

Selected entries:

\[
x_{11},x_{13},x_{21},x_{23}
\]

\[
A_{00}=0\oplus1\oplus1\oplus1=1
\]

**Server 01**

Selected entries:

\[
x_{11},x_{21}
\]

\[
A_{01}=0\oplus1=1
\]

**Server 10**

Selected entries:

\[
x_{11},x_{13}
\]

\[
A_{10}=0\oplus1=1
\]

**Server 11**

Selected entry:

\[
x_{11}
\]

\[
A_{11}=0
\]

## Step 4: Reconstruction

\[
A_{00}\oplus A_{01}\oplus A_{10}\oplus A_{11}
\]

\[
=1\oplus1\oplus1\oplus0
\]

\[
\boxed{=1=x_{23}}
\]

The target is successfully recovered.

### Visual explanation of cancellation

| Database entry | Number of appearances |
|---|---:|
| \(x_{11}\) | 4 |
| \(x_{13}\) | 2 |
| \(x_{21}\) | 2 |
| \(x_{23}\) (target) | 1 |

All non-target entries appear an even number of times and cancel.

---

# 5. Subset Representation Using Bit Vectors

A subset of \([\ell]\) is represented using exactly \(\ell\) bits.

For:

\[
\ell=3
\]

Each bit position corresponds to an element:

```text
Position:  1 2 3
```

| Subset | Bit vector |
|---|---|
| Empty set | 000 |
| {1} | 100 |
| {2} | 010 |
| {3} | 001 |
| {1,2} | 110 |
| {1,3} | 101 |
| {2,3} | 011 |
| {1,2,3} | 111 |

We use the convention that the leftmost bit represents element 1.

## Example of toggling

Suppose:

\[
S_3^0=\{1,3\}
\]

Its bit representation is:

```text
101
```

Suppose the target coordinate is:

\[
i_3=2
\]

The second bit must be toggled:

```text
  101
⊕ 010
-----
  111
```

Therefore:

\[
S_3^1=\{1,2,3\}
\]

**Important distinction:**

- Each subset query requires \(\ell\) bits.
- Each ordinary server XOR answer requires 1 bit.
- An emulated server answer may require \(\ell\) candidate answer bits.

The subset representation and the response representation are different things.

---

# 6. Original Communication Complexity

Each virtual server receives:

- \(d\) subsets.
- Each subset has \(\ell\) bits.

Therefore, upload per server:

\[
d\ell
\]

Each server returns one XOR bit.

There are \(2^d\) servers.

## Upload

\[
U_{\text{original}}=2^d d\ell
\]

## Download

\[
D_{\text{original}}=2^d
\]

## Total

\[
C_{\text{original}}=2^d d\ell+2^d
\]

\[
\boxed{
C_{\text{original}}=2^d(d\ell+1)
}
\]

Since:

\[
\ell=n^{1/d}
\]

we can also write:

\[
\boxed{
C_{\text{original}}
=2^d(dn^{1/d}+1)
}
\]

This counts total communication in bits:

\[
\text{Communication}=\text{Upload}+\text{Download}
\]

---

# 7. Covering Codes

The original construction requires \(2^d\) virtual servers.

The covering-code technique reduces the number of actual participating servers.

## What is a covering code?

A radius-1 covering code is a subset:

\[
C\subseteq\{0,1\}^d
\]

such that every binary string of length \(d\) is at Hamming distance at most 1 from at least one codeword.

### Hamming distance

Hamming distance is the number of bit positions in which two binary strings differ.

Examples:

\[
H(000,001)=1
\]

\[
H(000,011)=2
\]

\[
H(000,111)=3
\]

A radius-1 covering code ensures every virtual server label is either:

1. An actual server label, or
2. A label differing from an actual server label in exactly one position.

This allows actual servers to emulate the missing virtual servers.

---

# 8. Covering Code Example for d = 3

There are:

\[
2^3=8
\]

virtual server labels:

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

Choose the covering code:

\[
\boxed{C=\{000,111\}}
\]

Therefore:

\[
k=2
\]

## Coverage by 000

The strings at Hamming distance at most 1 from 000 are:

```text
       000
      / | \
    001 010 100
```

## Coverage by 111

The strings at Hamming distance at most 1 from 111 are:

```text
       111
      / | \
    011 101 110
```

Together:

```text
Actual server 000:
    000
    001
    010
    100

Actual server 111:
    111
    011
    101
    110
```

All eight virtual server labels are covered.

Only two actual servers are required.

---

# 9. How Does Emulation Work?

The important observation:

A real server can calculate its own answer directly, but it does not know the target coordinate needed to calculate a neighboring virtual server's exact answer.

Instead, it calculates all possible answers corresponding to the possible target coordinates.

The user selects the correct answer privately.

## Example: Emulating Virtual Server 001

Suppose actual server `000` receives:

\[
(S_1^0,S_2^0,S_3^0)
\]

To emulate virtual server `001`, it needs to compute the answer for:

\[
(S_1^0,S_2^0,S_3^1)
\]

Only the third dimension changes.

Recall:

\[
S_3^1=S_3^0\oplus i_3
\]

The server does not know \(i_3\).

There are \(\ell\) possible values:

\[
i_3\in\{1,2,\ldots,\ell\}
\]

Therefore, it computes \(\ell\) candidate XOR answers.

## 9.1 Concrete example with ell = 3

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

Bit representations:

```text
S1^0 = 110
S2^0 = 101
S3^0 = 101
```

We need to generate the possible versions of \(S_3^1\).

### Candidate 1: Assume i3 = 1

Toggle the first bit:

```text
  101
⊕ 100
-----
  001
```

Thus:

\[
S_3^1=\{3\}
\]

The server calculates:

\[
A_1=
x_{113}\oplus x_{133}
\oplus x_{213}\oplus x_{233}
\]

### Candidate 2: Assume i3 = 2

Toggle the second bit:

```text
  101
⊕ 010
-----
  111
```

Thus:

\[
S_3^1=\{1,2,3\}
\]

The server calculates:

\[
\begin{aligned}
A_2={}&x_{111}\oplus x_{112}\oplus x_{113}\\
&\oplus x_{131}\oplus x_{132}\oplus x_{133}\\
&\oplus x_{211}\oplus x_{212}\oplus x_{213}\\
&\oplus x_{231}\oplus x_{232}\oplus x_{233}
\end{aligned}
\]

### Candidate 3: Assume i3 = 3

Toggle the third bit:

```text
  101
⊕ 001
-----
  100
```

Thus:

\[
S_3^1=\{1\}
\]

The server calculates:

\[
A_3=
x_{111}\oplus x_{131}
\oplus x_{211}\oplus x_{231}
\]

## 9.2 What does the server send?

The server sends:

\[
\boxed{(A_1,A_2,A_3)}
\]

This is a vector of 3 bits.

The user knows the actual target coordinate \(i_3\), so it selects:

\[
A_{i_3}
\]

For example, if the actual target coordinate is \(i_3=2\), the user selects \(A_2\).

**Important:** The server sends all three candidate answers together. It does not ask the user which one to compute.

The server does not learn which candidate the user selects.

## 9.3 Why does emulation cost ell bits?

For a normal virtual server:

\[
\text{Response}=1\text{ bit}
\]

For an emulated virtual server:

\[
\text{Response}=\ell\text{ candidate bits}
\]

Therefore:

\[
\boxed{\text{Emulation download cost}=\ell}
\]

---

# 10. All Emulations Performed by Server 000

The actual server `000` directly computes its own answer.

It also emulates three neighboring virtual servers.

| Virtual server | Changed dimension | Number of candidate answers |
|---|---|---:|
| 000 | None | 1 bit |
| 001 | Dimension 3 | \(\ell\) bits |
| 010 | Dimension 2 | \(\ell\) bits |
| 100 | Dimension 1 | \(\ell\) bits |

For \(d=3\):

\[
\text{Response from 000}=1+3\ell
\]

Similarly, server `111` handles:

| Virtual server | Changed dimension | Number of candidate answers |
|---|---|---:|
| 111 | None | 1 bit |
| 110 | Dimension 3 | \(\ell\) bits |
| 101 | Dimension 2 | \(\ell\) bits |
| 011 | Dimension 1 | \(\ell\) bits |

Its response length is also:

\[
1+3\ell
\]

The user reconstructs all eight virtual-server answers and XORs them as in the original protocol.

---

# 11. General Communication Complexity with Covering Codes

Let:

- \(d\) = number of dimensions.
- \(\ell=n^{1/d}\).
- \(2^d\) = total virtual servers.
- \(k\) = number of actual servers/codewords.

## 11.1 Upload Communication

Each actual server receives:

- \(d\) subsets.
- Each subset contains \(\ell\) bits.

Upload per actual server:

\[
d\ell
\]

For \(k\) actual servers:

\[
\boxed{U=kd\ell}
\]

## 11.2 Download Communication

There are \(k\) actual servers.

Each actual server sends its own answer:

\[
k\times1=k
\]

There are:

\[
2^d-k
\]

remaining virtual servers.

Each is emulated by a radius-1 neighbor.

Each emulated answer requires:

\[
\ell
\]

candidate bits.

Therefore:

\[
\boxed{D=k+(2^d-k)\ell}
\]

## 11.3 Total Communication

\[
C=U+D
\]

Substituting:

\[
C=kd\ell+k+(2^d-k)\ell
\]

Expanding:

\[
C=kd\ell+k+2^d\ell-k\ell
\]

Grouping terms:

\[
C=k+(kd-k)\ell+2^d\ell
\]

\[
C=k+(d-1)k\ell+2^d\ell
\]

Therefore:

\[
\boxed{
C=k+\left(2^d+(d-1)k\right)\ell
}
\]

Since:

\[
\ell=n^{1/d}
\]

the final formula is:

\[
\boxed{
C_{\text{cover}}
=
k+\left(2^d+(d-1)k\right)n^{1/d}
}
\]

---

# 12. Understanding Each Term in the Formula

The formula is:

\[
\boxed{
k+\left(2^d+(d-1)k\right)n^{1/d}
}
\]

Let's understand where every term comes from.

| Term | Meaning |
|---|---|
| \(k\) | One direct answer bit from each actual server |
| \(2^d\) | Number of virtual servers |
| \((d-1)k\) | Additional upload cost after combining upload and emulation download |
| \(n^{1/d}\) | Length of each dimension, or \(\ell\) |

The formula can also be understood as:

\[
\underbrace{kd\ell}_{\text{Upload}}
+
\underbrace{k}_{\text{Direct answers}}
+
\underbrace{(2^d-k)\ell}_{\text{Emulated answers}}
\]

This is the easiest form to remember when explaining the formula.

---

# 13. How Is k Selected?

The parameter \(k\) is the number of codewords in a radius-1 covering code.

It is not selected arbitrarily.

We need a code that covers all:

\[
2^d
\]

binary strings of length \(d\).

A single codeword covers:

- Itself.
- Its \(d\) one-bit neighbors.

Thus, each codeword covers at most:

\[
d+1
\]

strings.

If there are \(k\) codewords, the maximum possible number of covered strings is:

\[
k(d+1)
\]

To cover all \(2^d\) strings:

\[
k(d+1)\geq2^d
\]

Therefore:

\[
\boxed{
k\geq\left\lceil\frac{2^d}{d+1}\right\rceil
}
\]

This is called a covering-code lower bound.

**Important:** This is a lower bound, not a guarantee that a code of exactly that size exists. The selected codewords must actually cover every string.

The smallest possible valid \(k\) is the radius-1 covering number, often denoted:

\[
K(d,1)
\]

Since the communication formula increases with \(k\) for \(d>1\), a smaller valid covering code is better for communication.

## Example: d = 3

\[
k\geq\left\lceil\frac{8}{4}\right\rceil
\]

\[
k\geq2
\]

The code:

\[
C=\{000,111\}
\]

covers all eight virtual servers.

Therefore:

\[
\boxed{k=2}
\]

is achievable and optimal.

## Example: d = 4

\[
k\geq\left\lceil\frac{16}{5}\right\rceil
\]

\[
k\geq4
\]

A radius-1 covering code of size 4 exists.

Therefore:

\[
\boxed{k=4}
\]

is achievable and optimal.

---

# 14. Numerical Comparison: Original vs Covering Code

Consider:

\[
d=3
\]

\[
\ell=3
\]

\[
n=3^3=27
\]

\[
k=2
\]

## 14.1 Original 8-server scheme

Number of servers:

\[
2^3=8
\]

Upload per server:

\[
d\ell=3\times3=9
\]

Total upload:

\[
U=8\times9=72
\]

Each server returns 1 bit.

Total download:

\[
D=8
\]

Total:

\[
C_{\text{original}}=72+8
\]

\[
\boxed{C_{\text{original}}=80\text{ bits}}
\]

## 14.2 Covering-code scheme

Number of actual servers:

\[
k=2
\]

Upload per server:

\[
3\times3=9
\]

Total upload:

\[
U=2\times9=18
\]

Each actual server sends:

- 1 direct answer bit.
- 3 emulated answers, each containing 3 candidate bits.

Response per server:

\[
1+3\times3=10
\]

Total download:

\[
D=2\times10=20
\]

Total:

\[
C_{\text{cover}}=18+20
\]

\[
\boxed{C_{\text{cover}}=38\text{ bits}}
\]

## 14.3 Verify using the general formula

\[
C=k+(2^d+(d-1)k)n^{1/d}
\]

Substitute:

\[
C=2+(8+(3-1)\times2)\times3
\]

\[
C=2+(8+4)\times3
\]

\[
C=2+36
\]

\[
\boxed{C=38\text{ bits}}
\]

Both methods give the same result.

## Comparison table

| Metric | Original scheme | Covering-code scheme |
|---|---:|---:|
| Virtual servers | 8 | 8 |
| Actual servers | 8 | 2 |
| Upload | 72 bits | 18 bits |
| Download | 8 bits | 20 bits |
| Total communication | 80 bits | 38 bits |

Communication reduction:

\[
\frac{80-38}{80}\times100
\]

\[
\boxed{52.5\%}
\]

The covering-code scheme reduces total communication by 52.5% in this example.

Notice that download actually increases:

\[
8\rightarrow20
\]

But upload decreases significantly:

\[
72\rightarrow18
\]

The upload savings are larger than the extra download cost.

---

# 15. Is Covering-Code Communication Always Lower?

Original scheme:

\[
C_{\text{original}}=2^d(d\ell+1)
\]

Covering-code scheme:

\[
C_{\text{cover}}=k+(2^d+(d-1)k)\ell
\]

Subtract:

\[
C_{\text{original}}-C_{\text{cover}}
\]

\[
=2^d(d\ell+1)-k-(2^d+(d-1)k)\ell
\]

Rearranging:

\[
=2^d d\ell+2^d-k-2^d\ell-(d-1)k\ell
\]

\[
=2^d(d-1)\ell+2^d-k-(d-1)k\ell
\]

Taking common factors:

\[
\boxed{
C_{\text{original}}-C_{\text{cover}}
=(2^d-k)(1+(d-1)\ell)
}
\]

Since:

\[
k<2^d
\]

the difference is positive.

Therefore:

\[
\boxed{
C_{\text{cover}}<C_{\text{original}}
}
\]

for a valid covering code with fewer actual servers.

If \(k=2^d\), no servers are saved and the formula reduces to the original communication cost.

---

# 16. Privacy Considerations

Does emulation reveal the target coordinate to the actual server?

No, under the non-collusion assumption.

Consider actual server `000`.

It receives:

\[
(S_1^0,S_2^0,S_3^0)
\]

Each subset \(S_t^0\) is selected uniformly at random.

The server generates all possible answers for neighboring virtual servers.

For example, to emulate `001`, it calculates candidates for every possible \(i_3\).

It does not know which candidate corresponds to the actual target.

The user chooses the correct answer locally.

Similarly, server `111` receives:

\[
(S_1^1,S_2^1,S_3^1)
\]

Since toggling a fixed coordinate is a bijection over all subsets, each \(S_t^1\) is also uniformly random.

Thus, the query distribution seen by an individual actual server is independent of the target coordinate.

### Important assumption

The servers must not collude.

If servers compare their queries, they may discover relationships between the subsets and infer the requested coordinate.

---

# 17. Communication vs Computation

The covering-code technique reduces communication, but this does not mean it reduces every resource requirement.

| Property | Original scheme | Covering-code scheme |
|---|---|---|
| Number of actual servers | \(2^d\) | \(k\) |
| Upload | Higher | Lower |
| Download | Lower | Higher |
| Server computation | Direct answers | Multiple candidate answers |
| Total communication | Higher | Lower |
| Privacy | Against individual servers | Against individual servers, under same assumptions |

The emulating server performs additional XOR calculations.

For example, in the \(d=3\) construction, each actual server calculates:

- One direct answer.
- Three groups of \(\ell\) candidate answers.

Thus, there is a communication-versus-computation trade-off.

---

# 18. Final Revision Cheat Sheet

| Concept | Formula |
|---|---|
| Database size | \(n=\ell^d\) |
| Side length | \(\ell=n^{1/d}\) |
| Virtual servers | \(2^d\) |
| Original upload | \(2^d d\ell\) |
| Original download | \(2^d\) |
| Original total communication | \(2^d(d\ell+1)\) |
| Radius-1 coverage | Hamming distance \(\leq1\) |
| Lower bound on \(k\) | \(\lceil2^d/(d+1)\rceil\) |
| Covering-code upload | \(kd\ell\) |
| Covering-code download | \(k+(2^d-k)\ell\) |
| Covering-code total | \(k+(2^d+(d-1)k)n^{1/d}\) |

## Key Takeaways

1. Multidimensional PIR uses \(2^d\) virtual servers to retrieve one database bit privately.
2. Each server receives \(d\) random subsets, each represented using \(\ell\) bits.
3. XORing all virtual-server answers cancels every non-target database entry.
4. A radius-1 covering code selects a smaller set of actual servers.
5. Each actual server computes its own answer and emulates neighboring virtual servers.
6. An emulated answer costs \(\ell\) bits because the server sends all possible candidate answers.
7. The parameter \(k\) is determined by the size of a valid radius-1 covering code.
8. A smaller valid \(k\) reduces total communication.
9. The technique trades additional server computation and download for fewer actual servers and lower upload.
10. Privacy relies on non-colluding servers.

**One-line intuition:**

Covering codes allow a small number of actual servers to simulate all the virtual servers. Instead of contacting every virtual server separately, the user receives candidate answers from a smaller set of servers and privately selects the answers needed for reconstruction.
