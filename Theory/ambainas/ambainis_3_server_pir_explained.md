# Ambainis (1997): Building a 3-Server PIR from a 2-Server Protocol

*A step-by-step, blackboard-friendly explanation of the construction, the communication formulas, and the inner-PIR composition idea.*

---

## 1. The goal

A user wants one bit \(x_i\) from a database

\[
X=(x_0,x_1,\ldots,x_{n-1})
\]

stored identically by several non-colluding servers.

**Private Information Retrieval (PIR)** should provide:

1. **Correctness:** the user recovers \(x_i\).
2. **Privacy:** any one server's view does not reveal which index \(i\) was requested.
3. **Efficiency:** communication is much smaller than downloading all \(n\) bits.

The servers are assumed not to collude. If they combine their queries, they may be able to infer the requested index.

This note explains the recursive idea in Ambainis's 1997 construction. The key insight is that a two-server protocol can produce a long answer, while the user needs only a fixed number of positions in that answer. A smaller PIR protocol can privately retrieve those positions.

---

## 2. The multidimensional representation

Choose a dimension

\[
d=2k-1,
\]

where \(k\) is the number of actual servers in the final protocol. For the **three-server case**,

\[
k=3,\qquad d=2(3)-1=5.
\]

Let

\[
\ell=\lfloor n^{1/d}\rfloor.
\]

We picture the database as a \(d\)-dimensional array with side length approximately \(\ell\). Its coordinates are

\[
(i_1,i_2,\ldots,i_d),\qquad i_j\in\{0,\ldots,\ell-1\}.
\]

The requested database item is at coordinate

\[
i=(i_1,\ldots,i_d).
\]

If \(n\) is not exactly \(\ell^d\), the array can be padded with dummy positions. Padding does not change the asymptotic communication bound.

For three servers:

\[
d=5,\quad \ell\approx n^{1/5}.
\]

---

## 3. Random subset queries and virtual servers

For each dimension \(j\), the user independently chooses a uniformly random subset

\[
S_j\subseteq\{0,\ldots,\ell-1\}.
\]

The user then toggles the target coordinate's membership:

\[
S'_j=S_j\triangle\{i_j\}.
\]

Here \(\triangle\) is symmetric difference:
- if \(i_j\in S_j\), remove it;
- if \(i_j\notin S_j\), add it.

So \(S_j\) and \(S'_j\) differ at exactly the target coordinate \(i_j\).

### Why use random subsets?

For any fixed target coordinate \(i_j\), if \(S_j\) is uniformly random, then \(S'_j\) is also uniformly random. A server receiving only one of these independently randomized subset patterns cannot tell which coordinate was toggled.

### Virtual-server labels

Consider every binary label

\[
\alpha=(\alpha_1,\ldots,\alpha_d)\in\{0,1\}^d.
\]

There are \(2^d\) labels. Each label describes one virtual answer:

- use \(S_j\) when \(\alpha_j=0\);
- use \(S'_j\) when \(\alpha_j=1\).

The virtual answer is the XOR of all database bits selected by this Cartesian-product selection:

\[
A_\alpha=
\bigoplus_{\substack{z_j\in T_j(\alpha)\\j=1,\ldots,d}}
X[z_1,\ldots,z_d],
\]

where

\[
T_j(\alpha)=
\begin{cases}
S_j,&\alpha_j=0,\\
S'_j,&\alpha_j=1.
\end{cases}
\]

This is a conceptual family of answers; the protocol does not necessarily have \(2^d\) physical servers.

---

## 4. Why XORing all virtual answers gives the requested bit

The user can reconstruct

\[
x_i=\bigoplus_{\alpha\in\{0,1\}^d} A_\alpha.
\]

Let's see why.

Consider an arbitrary database location

\[
z=(z_1,\ldots,z_d).
\]

In a particular dimension \(j\):
- if \(z_j\) belongs to both \(S_j\) and \(S'_j\), it is eligible for both label choices;
- if it belongs to neither, it is eligible for neither;
- if it belongs to exactly one, only one of the two label choices includes it.

The only coordinate value that differs between \(S_j\) and \(S'_j\) is \(i_j\). Therefore, a location \(z\) is included in the virtual answers with parity:
- odd only when \(z_j=i_j\) in every dimension;
- even otherwise.

When XORing, even occurrences cancel:

\[
a\oplus a=0.
\]

Thus every database bit cancels except the target bit, which occurs once:

\[
\boxed{\bigoplus_{\alpha\in\{0,1\}^d} A_\alpha=x_i.}
\]

---

## 5. Split the virtual answers between two logical sides

The construction separates labels according to the number of 1s (their Hamming weight).

### Side 1: labels with zero or one 1

There are:
- one label with zero 1s: \(000\ldots0\);
- \(d\) labels with exactly one 1.

Total:

\[
\boxed{1+d.}
\]

The first server can compute these answers from its query \(S_1,\ldots,S_d\), plus answers obtained by toggling one subset element in one dimension.

It sends

\[
1+d\ell
\]

bits: one base answer, and \(d\ell\) one-coordinate-toggle candidates.

### Side 2: labels with at least two 1s

There are \(2^d\) total labels. Subtract the zero-one labels:

\[
\boxed{q=2^d-(1+d)=2^d-d-1.}
\]

These are the virtual answers the user needs from side 2.

**Important distinction:** \(q\) is the number of virtual answers needed, not the length of side 2's entire candidate message.

Side 2 computes a larger candidate list so that it can cover all possible target-coordinate choices without knowing the target. The full candidate list has length

\[
\boxed{m=O(\ell^{d-2})}.
\]

The user privately retrieves the \(q\) required positions from this \(m\)-bit list.

---

## 6. Three-server example: \(k=3\), \(d=5\)

For three actual servers:

\[
k=3,\qquad d=5,\qquad \ell\approx n^{1/5}.
\]

There are

\[
2^5=32
\]

virtual labels.

### Which labels belong to Side 1?

- Hamming weight 0: `00000` — one label.
- Hamming weight 1: `10000`, `01000`, `00100`, `00010`, `00001` — five labels.

So Side 1 is responsible for

\[
1+5=6
\]

virtual answers.

### Which labels belong to Side 2?

All labels with at least two 1s:

\[
32-6=\boxed{26}.
\]

Thus

\[
\boxed{q=26.}
\]

The user eventually needs 26 specific bits from Side 2's candidate response. However, Side 2's full candidate response is longer:

\[
m=O(\ell^3)
\]

for \(d=5\), because \(d-2=3\).

Why does the exponent become 3? Side 2's candidate construction enumerates changes in up to \(d-2=3\) dimensions. The number of combinations is dominated by the three-dimension choices, which scale like \(\ell^3\); \(d\) is a constant.

---

## 7. How Side 2 constructs its candidate list

The user sends Side 2 the toggled subsets

\[
S'_1,\ldots,S'_d.
\]

Side 2 does **not** know the target coordinates \(i_1,\ldots,i_d\). It therefore cannot know which coordinate toggle would convert \(S'_j\) back into \(S_j\).

But it can compute candidates for every possible toggle.

For a dimension \(j\), a possible toggle is

\[
S'_j\triangle\{t\},\qquad t\in\{0,\ldots,\ell-1\}.
\]

Side 2 enumerates the allowed combinations of these changes across dimensions (up to \(d-2\) dimensions changed in the relevant candidate family). It computes the XOR answer for each combination and places the answers into a fixed, agreed ordering.

### Candidate-list size

The number of combinations with exactly \(r\) changed dimensions is

\[
\binom dr\ell^r.
\]

The construction includes \(r=0,\ldots,d-2\), so the total candidate count is bounded by

\[
m\leq \sum_{r=0}^{d-2}\binom dr\ell^r.
\]

Since \(d\) is fixed and the largest power is \(\ell^{d-2}\),

\[
\boxed{m=O(\ell^{d-2}).}
\]

For \(d=5\):

\[
m\leq
\binom50+
\binom51\ell+
\binom52\ell^2+
\binom53\ell^3
=1+5\ell+10\ell^2+10\ell^3,
\]

so

\[
\boxed{m=O(\ell^3).}
\]

This is a candidate-answer list, not just 26 bits.

---

## 8. Why the user knows the required positions

Take a virtual label \(\alpha\) with at least two 1s.

For every dimension:
- if \(\alpha_j=1\), the virtual answer uses \(S'_j\);
- if \(\alpha_j=0\), it uses \(S_j\).

But the user knows

\[
S_j=S'_j\triangle\{i_j\}.
\]

Therefore, for every zero-coordinate of \(\alpha\), the user knows exactly which candidate toggle \(t=i_j\) converts Side 2's \(S'_j\) into the desired \(S_j\).

The label, the target coordinates, and the agreed candidate ordering identify a particular position in Side 2's candidate list.

So the user can determine the desired indices

\[
T=(t_1,\ldots,t_q)\subseteq\{1,\ldots,m\}
\]

**before seeing the candidate answer values**.

The values at those positions depend on the database, but the positions do not.

This distinction is central:

> The user knows *which locations in the response are needed*, but must not reveal those locations to a server, because that could leak the requested database index.

---

## 9. The inner PIR: what is assumed?

The construction uses an existing \((k-1)\)-server PIR protocol as a black box.

For the three-server construction, \(k-1=2\). So it assumes a **two-server PIR protocol** with the following interface.

### Inner-protocol interface

There is an \(m\)-bit string

\[
R=(r_1,r_2,\ldots,r_m)
\]

replicated at two non-colluding inner servers.

A user wants \(r_t\) for a chosen index \(t\).

The inner PIR:
1. lets the user create two queries \(Q_1,Q_2\);
2. sends one query to each inner server;
3. each server computes a response from its copy of \(R\);
4. the user combines the responses and recovers \(r_t\);
5. each individual server's query distribution is independent of \(t\).

The last condition is the privacy property. The servers must not be able to infer which candidate bit the user wants.

### Important: this is not an assumption that the servers reveal only the selected bit

The inner servers may send larger responses. The protocol guarantees that the user recovers the selected bit while each server individually learns nothing about the selected index.

The user does **not** send \(t\) directly to a server.

---

## 10. A small concrete example of the inner PIR

To illustrate the *idea* (not the asymptotically optimal inner protocol used in the theorem), use the basic two-server XOR PIR on a toy 8-bit candidate list:

\[
R=(r_1,r_2,\ldots,r_8).
\]

Suppose the user wants \(r_6\).

The user randomly chooses a subset \(A\subseteq\{1,\ldots,8\}\), for example

\[
A=\{1,2,5,7\}.
\]

It sends:
- Server A: subset \(A=\{1,2,5,7\}\);
- Server B: subset \(A\triangle\{6\}=\{1,2,5,6,7\}\).

The servers return XORs:

\[
y_A=r_1\oplus r_2\oplus r_5\oplus r_7,
\]

\[
y_B=r_1\oplus r_2\oplus r_5\oplus r_6\oplus r_7.
\]

Then

\[
y_A\oplus y_B=r_6.
\]

Each server's subset is uniformly random (because \(A\) is random and toggling the fixed target index preserves uniformity). So either server alone cannot infer that index 6 was requested.

This toy protocol has \(O(m)\) communication, so it is **not** the efficient inner protocol that yields Ambainis's final exponent. It is just an easy correctness/privacy illustration.

For the asymptotic proof, use the established two-server PIR with communication

\[
C_2(m)=O(m^{1/3})
\]

(Chor et al.'s base protocol), not the elementary \(O(m)\) XOR example.

---

## 11. How the inner PIR is embedded into the three actual servers

We now have three physical servers holding the original database \(X\).

### Step A — Outer query

The user chooses random subsets \(S_1,\ldots,S_5\), derives \(S'_1,\ldots,S'_5\), and sends:
- outer query \(S_1,\ldots,S_5\) to physical Server 1;
- outer query \(S'_1,\ldots,S'_5\) to the other physical servers (Servers 2 and 3).

### Step B — Server 1's response

Server 1 computes the six Side-1 virtual answers (the zero-one-weight labels) and sends them.

Its response size is

\[
1+d\ell=1+5\ell=O(\ell).
\]

### Step C — Servers 2 and 3 independently construct the same candidate list

Because Servers 2 and 3 have the same database and receive the same outer query \(S'_1,\ldots,S'_5\), each can independently compute the same candidate string

\[
R=(r_1,\ldots,r_m),\qquad m=O(\ell^3).
\]

Neither needs to know the target index.

### Step D — User launches inner two-server PIR

The user knows the 26 desired candidate positions

\[
T=\{t_1,\ldots,t_{26}\}.
\]

For each required position, the user runs the inner two-server PIR using:
- physical Server 2 as inner server 1;
- physical Server 3 as inner server 2.

Each server locally computes \(R\) and answers its inner query. The user recovers the 26 needed candidate bits privately.

Since 26 is a constant (for fixed \(k=3\)), running the inner PIR 26 times only multiplies communication by a constant.

### Step E — Reconstruction

The user now has:
- the six virtual answers from Server 1;
- the 26 required virtual answers from the candidate string.

Together these are all 32 virtual answers. XORing them gives the requested database bit.

---

## 12. Why this preserves privacy

There are two privacy layers.

### Outer layer

Each physical server receives one randomized subset-vector pattern. The random subsets are uniformly distributed, and toggling the target coordinate preserves uniformity. The outer query by itself does not reveal the target coordinate.

### Inner layer

Servers 2 and 3 know the candidate string \(R\), but the user needs only 26 of its positions. The user does not reveal those positions directly. Instead, it uses the inner two-server PIR, whose privacy guarantees that either server's individual inner query does not reveal the selected candidate position.

Thus:
- Server 1 sees only the outer randomized query;
- Server 2 sees its outer query and one inner PIR query;
- Server 3 sees its outer query and the other inner PIR query.

Under the non-collusion assumption, neither Server 2 nor Server 3 individually learns which candidate bits were selected. If Servers 2 and 3 collude, they may combine their inner views and defeat the inner privacy guarantee.

---

## 13. Communication derivation for three servers

Let \(\ell\approx n^{1/5}\).

### User-to-server communication

The user sends \(d\) subset bit-vectors of length \(\ell\) to each outer side:

\[
2d\ell=10\ell=O(\ell).
\]

### Server 1 response

\[
1+d\ell=1+5\ell=O(\ell).
\]

### Candidate string

\[
m=O(\ell^{d-2})=O(\ell^3).
\]

The user does not download all \(m\) bits. It privately retrieves \(q=26\) selected bits using a two-server PIR.

### Inner communication

Use the efficient two-server PIR bound:

\[
C_2(m)=O(m^{1/3}).
\]

Therefore,

\[
C_2(m)=O((\ell^3)^{1/3})=O(\ell).
\]

Because 26 is a constant, retrieving all 26 required bits still costs \(O(\ell)\).

### Total

\[
C_3(n)=O(\ell)+O(\ell)+O(\ell)=O(\ell).
\]

Since

\[
\ell\approx n^{1/5},
\]

we get

\[
\boxed{C_3(n)=O(n^{1/5}).}
\]

This is the three-server instance of the general \(O(n^{1/(2k-1)})\) bound.

---

## 14. General derivation for \(k\) servers

Set

\[
d=2k-1,\qquad \ell\approx n^{1/d}.
\]

The outer two-side construction has:
- Side 1 communication \(O(\ell)\);
- Side 2 candidate string length \(m=O(\ell^{d-2})\);
- a constant number \(q=2^d-d-1\) of required positions for fixed \(k\).

The \(k-1\)-server inner PIR has inductive communication

\[
C_{k-1}(m)=O\left(m^{1/(2(k-1)-1)}\right).
\]

Simplify the denominator:

\[
2(k-1)-1=2k-3=d-2.
\]

Thus

\[
C_{k-1}(m)
=O\left(m^{1/(d-2)}\right).
\]

Substitute \(m=O(\ell^{d-2})\):

\[
C_{k-1}(m)
=O\left((\ell^{d-2})^{1/(d-2)}\right)
=O(\ell).
\]

Adding outer communication:

\[
C_k(n)=O(\ell)+O(\ell)=O(\ell).
\]

Finally,

\[
\ell\approx n^{1/d}=n^{1/(2k-1)}.
\]

Therefore,

\[
\boxed{C_k(n)=O(n^{1/(2k-1)}).}
\]

The induction starts from the established two-server PIR bound \(C_2(n)=O(n^{1/3})\).

---

## 15. Common misunderstandings

### “Does Side 2 send only 26 bits in the three-server example?”

No. It computes a candidate string of length \(m=O(\ell^3)\). The user needs only 26 specific positions from that string and obtains them through inner PIR.

### “Why not just tell Side 2 which 26 positions I want?”

Because the selected positions depend on the requested database index. Sending them plainly could reveal the target. The inner PIR hides the selection.

### “Are the candidate bit values known to the user in advance?”

No. The user knows the *indices* of the required candidate bits, not their values. The inner PIR obtains the values.

### “Can the toy XOR inner PIR prove the \(n^{1/5}\) bound?”

No. It demonstrates correctness and privacy intuitively but communicates \(O(m)\). The asymptotic proof needs the efficient two-server PIR with \(O(m^{1/3})\) communication.

### “Are the 32 virtual servers actual physical servers?”

No. They are a mathematical set of answers used to prove that XOR reconstruction works. The construction emulates the required virtual answers using three physical servers and an inner PIR.

---

## 16. Blackboard summary

Write these lines:

\[
k=3\Rightarrow d=2k-1=5,\quad \ell=n^{1/5}.
\]

\[
2^d=32\text{ virtual answers}.
\]

\[
q=2^d-d-1=32-5-1=26
\]

needed from Side 2.

\[
m=O(\ell^{d-2})=O(\ell^3)
\]

candidate bits in Side 2's response.

Use two-server PIR to privately retrieve 26 specified positions:

\[
C_2(m)=O(m^{1/3})=O((\ell^3)^{1/3})=O(\ell).
\]

Outer communication is also \(O(\ell)\), hence

\[
\boxed{C_3(n)=O(n^{1/5}).}
\]

**One-sentence intuition:** A large answer is computed locally by the replicated servers, but the user privately fetches only the constant number of pieces needed to reconstruct the desired bit, using a smaller PIR protocol as a subroutine.
