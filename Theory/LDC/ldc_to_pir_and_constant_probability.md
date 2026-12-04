# LDC-to-PIR Conversion and Constant Probability

## 1. What is an LDC?

A **locally decodable code (LDC)** lets someone recover one selected bit of an original message by reading only a small number of positions of its encoded representation, even if some encoded symbols have been corrupted.

- Original message: \(x \in \{0,1\}^n\)
- Encoded codeword: \(C(x)\), with \(m\) positions
- Target bit: \(x_i\)
- Local decoder: queries only \(q\) positions to recover \(x_i\)

A decoder may guarantee

\[
\Pr[D^{C(x)}(i)=x_i] \geq \frac12+\epsilon.
\]

The probability is over the decoder's randomness (and, where applicable, the corruption model).

## 2. How can an LDC be converted into PIR?

**Private Information Retrieval (PIR)** lets a user retrieve database bit \(x_i\) without revealing the index \(i\) to an individual server.

The connection uses the fact that an LDC decoder reads only a few codeword positions. If each individual server's query position is distributed uniformly—independently of the requested index—those positions can be used as private server queries.

### Conceptual protocol

Assume \(q\) non-colluding servers each hold the same database \(x\), or can provide the relevant codeword symbols.

1. **Encode the database.** Form the codeword \(C(x)\).
2. **Choose decoder queries.** The user runs the local decoder's query-selection procedure for target index \(i\), producing positions \(j_1,\ldots,j_q\).
3. **Ask the servers.** The user sends query \(j_k\) to server \(k\). Each server returns the needed symbol, such as \(C(x)_{j_k}\).
4. **Decode locally.** The user applies the LDC decoding rule to the returned symbols to estimate \(x_i\).
5. **Correctness.** Retrieval succeeds with the decoder's stated probability, for example \(1/2+\epsilon\).

### Why is the index private?

For **perfect single-server privacy**, the query seen by each individual server must have the same distribution regardless of which index \(i\) the user wants.

If each server's query position is uniform over the \(m\) codeword positions, then

\[
\Pr[j_k=a\mid i]=\frac1m
\]

for every position \(a\) and requested index \(i\). That server's query alone therefore reveals no information about \(i\).

This assumes servers **do not collude**. If they combine their queries, they may learn more.

> **Important:** Smoothness alone does not automatically imply perfect privacy. The direct privacy argument needs a suitable **uniform-query decoder**, or a transformation that obtains one while adjusting parameters and success probability. The paper discusses this conversion.

## 3. What does “constant probability” mean?

In asymptotic analysis, a probability is **constant** when it is bounded by a fixed value independent of input size \(n\).

- \(0.2\), \(0.6\), and \(0.99\): constants
- \(1/n\) or \(1/\log n\): not constants, because they shrink as \(n\) grows

### Constant advantage over random guessing

For a bit, random guessing succeeds with probability \(1/2\). A decoder with success probability

\[
\frac12+\epsilon
\]

has advantage \(\epsilon\) over random guessing.

For example, \(\epsilon=0.1\) means success probability \(0.6\), or 60%. If \(\epsilon\) stays fixed as \(n\) grows, the decoder has a **constant advantage**.

Constant probability does not have to mean nearly 100%; it can be 60% or 70%, provided the guarantee does not vanish with input size.

## 4. Amplifying success probability

If a decoder has a fixed advantage over random guessing, independent repetitions followed by majority vote can increase its success probability.

For example, repeat a 60%-accurate bit prediction several times independently and take the majority. The majority is more likely to be correct than one prediction.

For fixed \(\epsilon>0\), the repetitions needed for a chosen confidence depend on \(\epsilon\) and the desired confidence—not on database length \(n\). This is the intuition behind amplification.

## 5. Keep these concepts separate

| Concept | Meaning |
|---|---|
| **Correctness** | The user recovers the requested bit with the required probability. |
| **Privacy** | An individual server's query distribution does not reveal which bit was requested. |
| **Uniform queries** | Each server's query position is uniform over possible positions, independent of the requested index. |
| **Non-colluding servers** | Servers do not share their received queries with one another. |
| **Constant probability** | A probability guarantee independent of input length. |
| **Constant advantage** | For binary prediction, success exceeds random guessing by a fixed \(\epsilon>0\). |

## 6. Main takeaway

An LDC lets a user recover a selected message bit using only a few codeword symbols. When its decoder's queries can be made uniform from each server's perspective, those symbol requests become PIR queries: servers answer without learning the requested index, and the user locally decodes the answers.

The key bridge is **uniformity of each server's query distribution**, not merely the fact that the decoder asks few questions.
