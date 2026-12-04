# Beimel--Ishai--Kushilevitz--Raymond (2002): Breaking the (O(n\^{1/(2k-1)})) Barrier

**Authors:** Amos Beimel, Yuval Ishai, Eyal Kushilevitz, Jean-François
Raymond\
**Topic:** Information-theoretic, multi-server Private Information
Retrieval (PIR)

## 1. Why this paper matters

A (k)-server PIR protocol lets a user retrieve one bit (x_i) from an
(n)-bit database while ensuring that every individual server learns
nothing about the requested index (i).

Before this work, the best general communication upper bound for a
constant number (k) of servers was Ambainis's

\[ O(n\^{1/(2k-1)}). \]

BIKR improve the exponent to

\[
O_k`\left`{=tex}(n\^{`\frac{2\log\log k}{k\log k}`{=tex}}`\right`{=tex}),`\qquad `{=tex}k`\ge3`{=tex}.
\]

For three servers, their concrete bound is (O(n^{4/21})=O(n^{1/5.25})),
improving on (O(n\^{1/5})).

    Servers   Previous exponent   BIKR exponent
  --------- ------------------- ---------------
          2               (1/3)             ---
          3               (1/5)        (1/5.25)
          4               (1/7)        (1/7.87)
          5               (1/9)       (1/10.83)
          6              (1/11)       (1/13.78)

The paper treats (k) as a constant with respect to (n).

## 2. PIR model

The database is (x=(x_1,`\ldots`{=tex},x_n)`\in`{=tex}{0,1}\^n). The
user wants (x_i). There are (k) replicated servers.

The protocol must satisfy:

-   **Correctness:** The user recovers (x_i).
-   **Privacy:** The query distribution seen by any one server is
    independent of (i).
-   **Efficiency:** Total query and answer communication is sublinear in
    (n).

The privacy guarantee is against each individual server, not against
collusion of all servers.

## 3. Represent the database as a polynomial

Associate each index (i) with a distinct binary vector
(E(i)`\in`{=tex}{0,1}\^m) of Hamming weight (d). We need

\[ `\binom `{=tex}md`\ge `{=tex}n, \]

so for constant (d), (m=`\Theta`{=tex}(n\^{1/d})).

Define the polynomial over (GF(2)):

\[ P_x(Z_1,`\ldots`{=tex},Z_m)
=`\sum`{=tex}*{i=1}\^{n}x_i`\prod`{=tex}*{`\ell`{=tex}:E(i)*`\ell=1`{=tex}}Z*`\ell`{=tex}.
\]

Every monomial has degree (d). At the encoding (E(i)), exactly the
monomial associated with (i) evaluates to 1, so

\[ P_x(E(i))=x_i. \]

Thus, retrieving (x_i) is equivalent to privately evaluating (P_x) at
(E(i)).

## 4. Hide the evaluation point using additive shares

The user randomly chooses (y_1,`\ldots`{=tex},y_k`\in`{=tex}{0,1}\^m)
such that

\[ E(i)=y_1+`\cdots`{=tex}+y_k \]

where addition is over (GF(2)), i.e. XOR.

Server (S_j) receives every share except (y_j).

For three servers:

  Server   Receives    Does not know
  -------- ----------- ---------------
  (S_1)    (y_2,y_3)   (y_1)
  (S_2)    (y_1,y_3)   (y_2)
  (S_3)    (y_1,y_2)   (y_3)

Any (k-1) shares are uniformly distributed. Hence a single server learns
nothing about (E(i)) or (i).

Substitute

\[ Z_h=`\sum`{=tex}*{j=1}\^kY*{j,h} \]

into (P_x), obtaining

\[ Q_x({Y\_{j,h}})=
P_x`\left`{=tex}(`\sum`{=tex}*jY*{j,1},`\ldots`{=tex},`\sum`{=tex}*jY*{j,m}`\right`{=tex}).
\]

At the actual shares,

\[ Q_x(y_1,`\ldots`{=tex},y_k)=P_x(E(i))=x_i. \]

The challenge is to evaluate this without sending too many coefficients.

## 5. The old (O(n\^{1/(2k-1)})) barrier

Consider a monomial of (Q_x). It contains at most (d) variables
(Y\_{j,h}). Each variable (Y\_{j,h}) is unknown only to server (S_j);
all other servers know it.

Some server must therefore be missing at most

\[ `\left`{=tex}`\lfloor `{=tex}d/k`\right`{=tex}`\rfloor`{=tex} \]

variables of the monomial. Assign the monomial to such a server.

### Case 1: (d=k-1)

Then (`\lfloor`{=tex}(k-1)/k`\rfloor=0`{=tex}). The assigned server
knows every variable in its monomial and can compute it. This gives
communication (O(m)=O(n\^{1/(k-1)})).

### Case 2: (d=2k-1)

Now (`\lfloor`{=tex}(2k-1)/k`\rfloor=1`{=tex}). After substituting the
variables it knows, each server gets a degree-1 polynomial in its own
unknown variables:

\[ P_j(Y\_{j,1},`\ldots`{=tex},Y\_{j,m}). \]

A degree-1 polynomial has (m+1) coefficients. Sending these coefficients
costs (O(m)), which is

\[ O(n\^{1/(2k-1)}). \]

Increasing (d) reduces (m), but increases the residual polynomial degree
and its coefficient count. This direct strategy does not beat the
barrier.

**Obstacle:** The user needs only the value of each polynomial at its
secret share, but cannot reveal that share to the server. Sending all
coefficients is expensive.

## 6. BIKR's breakthrough: overlapping subanswers

BIKR organize the polynomial into pieces that are known to multiple
servers, rather than only server-specific pieces.

Their recursive strategy has three desired properties:

1.  Queries are short.
2.  The user needs only a small number of bits from each answer.
3.  Different servers share some subanswers, so the user can privately
    retrieve needed bits from those shared pieces using a smaller-server
    PIR protocol.

Instead of transmitting a long answer, the relevant subset of servers
runs a smaller PIR protocol to reveal only the coefficients the user
needs.

The overlap or **replication** among subanswers is the key resource.

## 7. Claim 3.3: a combinatorial guarantee

The paper introduces two parameters:

-   (`\lambda`{=tex}): threshold for how many times a server's variables
    may occur in a monomial.
-   (k_0): minimum number of servers required in a shared component.

For a monomial (M), define

\[ V(M)={j`\in[k]`{=tex}:`\text{variables belonging to server }`{=tex}j
`\text{ occur at most }`{=tex}`\lambda`{=tex}`\text{ times in }`{=tex}M}.
\]

Claim 3.3 states that if

\[
d`\le`{=tex}(`\lambda`{=tex}+1)k-(`\lambda-1`{=tex})k_0+(`\lambda-2`{=tex}),
\]

then every monomial satisfies at least one condition:

1.  Some server is missing at most one variable of (M).
2.  (\|V(M)\|`\ge `{=tex}k_0).

### Proof intuition

Assume neither condition holds.

-   Every server must be missing at least two variables, so each
    server's variables occur at least twice.
-   Fewer than (k_0) servers can have at most (`\lambda`{=tex})
    occurrences.
-   Therefore at least (k-k_0+1) servers occur at least
    (`\lambda`{=tex}+1) times.

The monomial then has at least

\[ (k-k_0+1)(`\lambda`{=tex}+1)+2(k_0-1) \]

variables, which equals

\[ (`\lambda`{=tex}+1)k-(`\lambda-1`{=tex})k_0+(`\lambda-2`{=tex})+1. \]

This is greater than (d), a contradiction.

**Interpretation:** Every monomial is either easy for one server to
handle, or shared by enough servers to support recursive PIR.

## 8. Three-server example for Claim 3.3

Choose the paper's parameters:

\[ k=3,`\quad`{=tex}`\lambda=2`{=tex},`\quad `{=tex}k_0=2. \]

The degree condition becomes

\[ d`\le`{=tex}(2+1)3-(2-1)2+(2-2)=7. \]

Choose (d=7).

A server belongs to (V(M)) if its variables occur at most twice. Claim
3.3 guarantees that every degree-7 monomial either has at least two such
servers, or has a server missing at most one variable.

Illustrative occurrence patterns (the counts sum to 7):

  -----------------------------------------------------------------------
  Occurrences             Servers occurring at    Result
  ((S_1,S_2,S_3))         most twice              
  ----------------------- ----------------------- -----------------------
  ((3,2,2))               (S_2,S_3)               Shared component

  ((4,2,1))               (S_2,S_3)               Shared component

  ((5,1,1))               (S_2,S_3)               Shared component

  ((5,2,0))               (S_2,S_3)               Shared component
  -----------------------------------------------------------------------

These are illustrative count patterns, not a complete listing of the
protocol's monomials.

## 9. Claim 3.4: decompose the polynomial

Claim 3.4 uses Claim 3.3 to split the evaluation into shared and
individual components:

\[ P_x(z)=
`\sum`{=tex}*{`\substack{V\subseteq[k]\\|V|\ge k_0}`{=tex}}P_V(z)
+`\sum`{=tex}*{j=1}\^{k}P_j(y_j), `\qquad `{=tex}z=`\sum`{=tex}\_jy_j.
\]

The pieces have these properties:

### Shared components (P_V)

-   (P_V) can be computed from (P_x) and the shares held by servers
    outside (V).
-   Its degree is at most (`\lambda`{=tex}\|V\|).
-   The servers in (V) share enough information to construct the same
    coefficient database.

### Individual components (P_j)

-   (P_j) can be computed by server (S_j) from the shares it knows.
-   It has degree at most 1.
-   It has only (m+1) coefficients.

Thus the polynomial evaluation becomes a sum of low-degree shared pieces
and degree-1 individual pieces.

## 10. How Claim 3.4 constructs the shared pieces

It is enough to explain one monomial, because the construction extends
by summing over all monomials.

Take

\[ P(Z_1,`\ldots`{=tex},Z_d)=Z_1Z_2`\cdots `{=tex}Z_d. \]

After substitution,

\[
Q=`\prod`{=tex}*{q=1}\^{d}`\left`{=tex}(`\sum`{=tex}*{j=1}\^{k}Y\_{j,q}`\right`{=tex}).
\]

An expanded monomial has form

\[ M=Y\_{j_1,1}Y\_{j_2,2}`\cdots `{=tex}Y\_{j_d,d}. \]

For this monomial, define

\[ T(M)=
`\left`{=tex}(`\prod`{=tex}*{q:j_q`\in `{=tex}V(M)}Z_q`\right`{=tex})
`\left`{=tex}(`\prod`{=tex}*{q:j_q`\notin `{=tex}V(M)}Y\_{j_q,q}`\right`{=tex}).
\]

Interpretation:

-   Where the selected server (j_q) belongs to (V(M)), replace the
    selected variable by the full sum (Z_q).
-   Otherwise, keep the selected (Y)-variable.

The coefficient of this block is known to all servers in (V(M)). Its
degree in the (Z)-variables is at most (`\lambda`{=tex}\|V(M)\|).

The paper repeatedly transfers these blocks into the corresponding (P_V)
components. When no monomials with (\|V(M)\|`\ge `{=tex}k_0) remain,
Claim 3.3 guarantees that every remaining monomial has some server
missing at most one variable. These remaining monomials are assigned to
the degree-1 (P_j) components.

The algorithm's ordering ensures termination: newly introduced monomials
have a smaller (V(M)), or a smaller relevant count, unless they are
eliminated together.

## 11. Derive the three-server communication bound

Use

\[
k=3,`\quad`{=tex}`\lambda=2`{=tex},`\quad `{=tex}k_0=2,`\quad `{=tex}d=7.
\]

For a shared subset (V) of size 2,

\[ `\deg`{=tex}(P_V)`\le`{=tex}`\lambda`{=tex}\|V\|=4. \]

Its coefficient database has size at most

\[ O(m\^4). \]

Since (m=O(n\^{1/7})),

\[ O(m^4)=O(n^{4/7}). \]

The user needs only a constant number of relevant coefficients from each
component, but cannot reveal their positions. The two servers therefore
run a 2-server PIR protocol on this coefficient database.

A 2-server PIR protocol has communication (O(N\^{1/3})) for database
size (N). Hence,

\[ C_2(n\^{4/7}) =O((n^{4/7})^{1/3}) =O(n\^{4/21}). \]

The initial overhead is (O(n\^{1/7})). Therefore,

\[ C_3(n)=O(n^{1/7}+n^{4/21}) =`\boxed{O(n^{4/21})}`{=tex}. \]

Since (4/21`\approx0.1905`{=tex}\<0.2=1/5), this improves Ambainis's
three-server bound.

## 12. The general recursive theorem

Theorem 3.5 states that if a PIR protocol (P) is available, suitable
parameters (d,`\lambda`{=tex},k_0) give a new protocol (P') with

\[ C\_{P'}(n,k)= O_k`\left`{=tex}( n\^{1/d}
+`\sum`{=tex}\_{`\ell`{=tex}=k_0}\^{k}
`\binom{k}{\ell}`{=tex}C_P(n\^{`\lambda`{=tex}`\ell`{=tex}/d},`\ell`{=tex})
`\right`{=tex}). \]

The parameters must satisfy

\[
d`\le`{=tex}(`\lambda`{=tex}+1)k-(`\lambda-1`{=tex})k_0+(`\lambda-2`{=tex}),
`\qquad `{=tex}k_0\<k. \]

The sum accounts for recursive PIR calls among subsets of (`\ell`{=tex})
servers.

### Four-server example

The paper chooses

\[
k=4,`\quad`{=tex}`\lambda=2`{=tex},`\quad `{=tex}k_0=3,`\quad `{=tex}d=9.
\]

It uses the improved 3-server protocol with exponent (4/21):

\[ O`\left`{=tex}(n^{1/9}+(n^{6/9})\^{4/21}`\right`{=tex})
=O(n\^{8/63}). \]

This improves on the previous 4-server exponent (1/7).

## 13. General asymptotic result

The paper proves that for every positive integer (i), there is a
protocol (P_i) satisfying

\[ C\_{P_i}(n,k)=O_k(n\^{2/(ik)}) \]

for constant (k`\ge`{=tex}(i-1)!).

Choosing (i) approximately (`\log `{=tex}k/`\log`{=tex}`\log `{=tex}k)
yields

\[ `\boxed{
C_P(n,k)=
O_k\left(n^{\frac{2\log\log k}{k\log k}}\right)
}`{=tex} \]

for (k`\ge3`{=tex}).

The authors note that their parameter analysis is essentially optimal
within the freedom of their particular construction; this is not a lower
bound for all possible PIR protocols.

## 14. Connection to locally decodable codes

A locally decodable code encodes a message (x) into a longer string (y),
such that a message bit (x_i) can be recovered by reading only a small
number of positions of (y), even if some fraction of (y) has been
corrupted.

Katz and Trevisan established a close relation between
information-theoretic PIR and locally decodable codes. BIKR use this
connection to improve (k)-query binary LDC constructions.

The abstract states an LDC length of the form

\[
`\exp`{=tex}`\left`{=tex}(n\^{O(`\log`{=tex}`\log `{=tex}k/(k`\log `{=tex}k)}`\right`{=tex}).
\]

The paper also gives a direct construction of binary PIR protocols and
LDCs, with improvements for small values of (k).

## 15. Comparison with Ambainis (1997)

  ---------------------------------------------------------------------------------------------------
  Aspect                  Ambainis                BIKR
  ----------------------- ----------------------- ---------------------------------------------------
  Main technique          Multidimensional        Polynomial decomposition plus recursive PIR
                          construction plus       
                          recursive PIR           

  Recursively retrieved   Selected entries from a Needed coefficients from shared polynomial
  object                  candidate answer list   components

  Server-answer structure Primarily               Deliberate overlap among subsets of servers
                          server-specific         

  Main obstacle addressed Cost of privately       Cost of sending polynomial coefficients without
                          retrieving candidate    revealing the evaluation point
                          entries                 

  Three-server            (O(n\^{1/5}))           (O(n\^{4/21}))
  communication                                   

  General exponent        (1/(2k-1))              (O(`\log`{=tex}`\log `{=tex}k/(k`\log `{=tex}k)))
  ---------------------------------------------------------------------------------------------------

**Central insight:** BIKR change how answers are organized. By making
parts of the answer available to multiple servers, the user can
recursively retrieve only the needed information from shared components.

## 16. Blackboard-ready summary

1.  **Problem:** Retrieve (x_i) privately from (k) replicated servers.
2.  **Prior barrier:** Ambainis achieved (O(n\^{1/(2k-1)})).
3.  **Polynomial encoding:** Represent (x_i) as (P_x(E(i))), with
    (m=`\Theta`{=tex}(n\^{1/d})).
4.  **Secret sharing:** Choose (y_1+`\cdots`{=tex}+y_k=E(i)); each
    server receives all shares except its own.
5.  **Old obstacle:** Assigning monomials to individual servers gives
    degree-1 residual polynomials at (d=2k-1).
6.  **New idea:** Split the polynomial into shared components (P_V) and
    individual degree-1 components (P_j).
7.  **Claim 3.3:** Every monomial is either easy for one server or
    involves at least (k_0) low-occurrence servers.
8.  **Claim 3.4:** Use this dichotomy to construct the decomposition.
9.  **Recursive PIR:** Privately retrieve only the needed coefficients
    from shared components.
10. **Three-server result:** Set (`\lambda=2`{=tex},k_0=2,d=7),
    obtaining (O(n\^{4/21})).
11. **General result:** Improve the exponent to
    (O(`\log`{=tex}`\log `{=tex}k/(k`\log `{=tex}k))).
12. **Application:** The improved PIR protocols yield improved locally
    decodable code constructions.

**One-line takeaway:** The BIKR breakthrough is to preserve overlap
among server answers, allowing the user to recursively retrieve only the
needed information from shared components instead of downloading long
coefficient lists.

## Reference

Beimel, A., Ishai, Y., Kushilevitz, E., & Raymond, J.-F. (2002).
*Breaking the (O(n\^{1/(2k-1)})) Barrier for Information-Theoretic
Private Information Retrieval.*

These notes follow the paper's Sections 1--5, especially Claims 3.3 and
3.4, Theorem 3.5, Example 3.7, Lemma 3.8, and Corollary 3.9.
