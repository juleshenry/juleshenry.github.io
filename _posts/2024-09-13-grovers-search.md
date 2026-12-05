---
layout: post
title: "Back-of-the-Envelope: Grover's Search"
date: 2024-09-13
mathjax: true
description: "Grover's algorithm as two mirrors rotating a vector: why it needs about √N queries, and why running it longer makes it worse."
kind: explainer
---

{% include grover-kit.html %}

# The Key-Ring Problem

You have a ring of $N$ unlabeled keys and one door. The only strategy is to try them: $N$ attempts in the worst case, about $\frac{N}{2}$ on average. This is **unstructured search**: find the one item out of $N$ that passes a test, with nothing to go on but the test itself. No classical strategy beats order $N$ tests.

The popular account of quantum computing says it tries every key at once. It does not. A quantum computer can hold all $N$ keys in superposition, but looking at that superposition returns one key at random, which is no better than guessing. What it offers instead is a state made of **amplitudes**, and amplitudes, unlike probabilities, can cancel. The right sequence of operations makes the wrong answers cancel and the right one accumulate *before* you look.

In 1996 Lov Grover showed how to do this for unstructured search in about $\frac{\pi}{4}\sqrt{N}$ tests: 785 for a million keys, where a classical search expects to need half a million. Bennett, Bernstein, Brassard and Vazirani had already proved that no quantum algorithm can do better than order $\sqrt{N}$, so Grover's algorithm is optimal.

This post derives the algorithm from vectors, matrices and dot products; no quantum mechanics is assumed. The order is: a warm-up picture, the notation, the algorithm (two mirrors and a circle), and then what the circle implies. That is the $\sqrt{N}$, and the fact that the algorithm has to be stopped on time, because running it longer makes it worse.

---

# Warm-Up: Rotation by Repeated Kicks

The whole algorithm reduces to one picture, and the picture needs no quantum mechanics.

A unit vector starts at a small angle $\theta$ above the horizontal axis. Each *kick* rotates it by $2\theta$ toward vertical. After $k$ kicks it sits at angle $(2k+1)\theta$, and it is vertical when

$$(2k+1)\theta = \frac{\pi}{2} \implies k \approx \frac{\pi}{4\theta}$$

If $\theta \approx \frac{1}{\sqrt{N}}$, that is about $\frac{\pi}{4}\sqrt{N}$ kicks. Because the kicks have a fixed size, the count that reaches vertical is known in advance, and every kick beyond it carries the vector *past* vertical. Additional work then makes the alignment worse.

In Grover's algorithm the vector is the quantum state, vertical is the answer, and one iteration is one kick. The rest of the post shows why.

---

# Quantum Vocabulary

The notation, in dependency order: each item uses only the ones before it.

## Amplitudes

A classical machine in one of $N$ unknown states is described by a **probability vector** $(p_0, p_1, \dots, p_{N-1})$: non-negative entries that sum to 1.

A quantum machine is described by an **amplitude vector** $(a_0, a_1, \dots, a_{N-1})$, which differs in three ways:

1. Amplitudes can be **negative** (and in general complex).
2. Looking at the machine gives outcome $x$ with probability $P(x) = \lvert a_x \rvert^2$.
3. The constraint is therefore $\sum_x \lvert a_x \rvert^2 = 1$: the vector has **length 1**. States live on a sphere, not on a simplex.

The sign matters even though squaring removes it, because amplitudes **add before they are squared**. If two computational paths reach the same outcome with amplitudes $+\tfrac{1}{2}$ and $-\tfrac{1}{2}$, the total is $0$ and that outcome never occurs. Probabilities can only accumulate; amplitudes can cancel. The cancellation is called **interference**, and it is what Grover's algorithm exploits.

## Kets

The notation is Dirac's, inherited from physics. A **ket** $\lvert \psi \rangle$ is a column vector of amplitudes:

$$\lvert \psi \rangle = \begin{pmatrix} a_0 \\ a_1 \\ \vdots \\ a_{N-1} \end{pmatrix}$$

For an integer label $x$, the **basis ket** $\lvert x \rangle$ is the standard basis vector $\mathbf{e}_x$, with a 1 in slot $x$ and zeros elsewhere. For $N = 4$:

$$\lvert 0 \rangle = \begin{pmatrix} 1 \\ 0 \\ 0 \\ 0 \end{pmatrix}, \quad
\lvert 1 \rangle = \begin{pmatrix} 0 \\ 1 \\ 0 \\ 0 \end{pmatrix}, \quad
\lvert 2 \rangle = \begin{pmatrix} 0 \\ 0 \\ 1 \\ 0 \end{pmatrix}, \quad
\lvert 3 \rangle = \begin{pmatrix} 0 \\ 0 \\ 0 \\ 1 \end{pmatrix}$$

The label is a name, not a scalar: $\lvert 3 \rangle$ is not three times $\lvert 1 \rangle$, and $\lvert 0 \rangle$ is not the zero vector but the unit vector named 0.

Any state is a weighted sum of basis kets:

$$\lvert \psi \rangle = \sum_{x=0}^{N-1} a_x \lvert x \rangle, \qquad \text{e.g.} \quad \tfrac{1}{2}\lvert 0 \rangle + \tfrac{1}{2}\lvert 1 \rangle - \tfrac{1}{2}\lvert 2 \rangle + \tfrac{1}{2}\lvert 3 \rangle = \begin{pmatrix} 1/2 \\ 1/2 \\ -1/2 \\ 1/2 \end{pmatrix}$$

The point of the notation is economy. When $N$ is astronomically large nobody writes the column, and kets let you name only the directions you care about. The analysis of Grover's algorithm uses two.

## Bras and Inner Products

A **bra** $\langle \psi \rvert$ is the conjugate transpose of the ket: the column laid on its side, each entry complex-conjugated.

$$\langle \psi \rvert = \begin{pmatrix} \overline{a_0} & \overline{a_1} & \cdots & \overline{a_{N-1}} \end{pmatrix}$$

A bra times a ket is a row times a column, which is a single number: the **inner product**, or bra-ket. If $\lvert \phi \rangle$ has amplitudes $b_x$:

$$\langle \phi \mid \psi \rangle = \sum_{x} \overline{b_x} \, a_x$$

Read it right to left: how much of $\psi$ points along $\phi$. The conjugate makes $\langle \psi \mid \psi \rangle = \sum_x \lvert a_x \rvert^2$ a real squared length. In Grover's algorithm every amplitude stays real, so every bra-ket below is an ordinary dot product.

Four facts do all the work:

<div class="gv-def" markdown="1">
**Orthonormality.** $\langle x \mid y \rangle = 1$ if $x = y$ and $0$ otherwise. Basis kets are perpendicular unit vectors.

**Picking out a component.** $\langle x \mid \psi \rangle = a_x$. The bra $\langle x \rvert$ reads slot $x$.

**Normalization.** A valid state has $\langle \psi \mid \psi \rangle = 1$.

**The Born rule.** Measuring $\lvert \psi \rangle$ yields outcome $x$ with probability $\lvert \langle x \mid \psi \rangle \rvert^2$. More generally, the probability of finding $\lvert \psi \rangle$ in the state $\lvert \phi \rangle$ is $\lvert \langle \phi \mid \psi \rangle \rvert^2$.
</div>

For real unit vectors, $\langle \phi \mid \psi \rangle$ is the cosine of the angle between them, and $\langle \phi \mid \psi \rangle = 0$ means the states are **orthogonal**. Combined with the Born rule, this makes quantum probabilities squared cosines of angles, which is why the algorithm can be analyzed as geometry.

**Example.** Let $\lvert u \rangle = \tfrac{1}{2}(\lvert 0 \rangle + \lvert 1 \rangle + \lvert 2 \rangle + \lvert 3 \rangle)$ be the uniform state and $\lvert \psi \rangle$ the example above. Then

$$\langle u \mid \psi \rangle = \tfrac{1}{2}\cdot\tfrac{1}{2} + \tfrac{1}{2}\cdot\tfrac{1}{2} + \tfrac{1}{2}\cdot\left(-\tfrac{1}{2}\right) + \tfrac{1}{2}\cdot\tfrac{1}{2} = \tfrac{1}{2}$$

so the two states are $60^\circ$ apart, and $\langle 2 \mid \psi \rangle = -\tfrac{1}{2}$ gives outcome 2 a probability of $\tfrac{1}{4}$.

## Ket-Bras

In the other order, a column times a row is a **matrix**, the **outer product**:

$$\lvert \psi \rangle \langle \phi \rvert \quad (N \times 1 \text{ times } 1 \times N = N \times N)$$

For example, with $N = 2$, $\lvert 0 \rangle\langle 0 \rvert = \begin{pmatrix} 1 \cr 0 \end{pmatrix}\begin{pmatrix} 1 & 0 \end{pmatrix} = \begin{pmatrix} 1 & 0 \cr 0 & 0 \end{pmatrix}$.

These are rarely multiplied out. Apply one to a ket and let the bra-ket collapse to a number first:

$$\big(\lvert \psi \rangle \langle \phi \rvert\big)\,\lvert \chi \rangle = \lvert \psi \rangle \, \underbrace{\langle \phi \mid \chi \rangle}_{\text{a number}}$$

In words: measure how much of $\chi$ lies along $\phi$, and output that much $\psi$.

Three ket-bras matter here, for any unit vector $\lvert u \rangle$:

<div class="gv-def" markdown="1">
**Projector.** $P_u = \lvert u \rangle\langle u \rvert$ keeps the component along $u$ and discards the rest: $P_u \lvert \chi \rangle = \langle u \mid \chi \rangle\,\lvert u \rangle$. Projecting twice changes nothing: $P_u^2 = \lvert u \rangle \langle u \mid u \rangle \langle u \rvert = P_u$.

**Mirror through the hyperplane perpendicular to $u$.** $I - 2\lvert u \rangle\langle u \rvert$. Write any vector as $c\lvert u \rangle + \lvert r \rangle$ with $\lvert r \rangle \perp \lvert u \rangle$. The operator sends it to $-c\lvert u \rangle + \lvert r \rangle$: it flips the $u$-part and leaves the rest alone.

**Mirror across the line through $u$.** $2\lvert u \rangle\langle u \rvert - I$ is the negative of the previous one: it keeps the $u$-part and flips everything perpendicular to it.
</div>

Grover's algorithm is one mirror of each kind, applied alternately.

## Hilbert Space

The space the state vectors live in has a name. A **Hilbert space** $\mathcal{H}$ is a complex vector space with an inner product, plus a completeness condition that matters only in infinite dimensions. In finite dimensions it holds automatically, so here

$$\mathcal{H} = \mathbb{C}^N \text{ with the bra-ket inner product.}$$

The inner product is what supplies **lengths** (normalization) and **angles** (probabilities).

**States are unit vectors, up to a phase.** Multiplying a state by $-1$, or by any $e^{i\gamma}$, changes no measurement probability, so $\lvert \psi \rangle$ and $-\lvert \psi \rangle$ are physically the same state. Only *relative* signs between components are observable. Grover's oracle flips the sign of one component, which is a relative sign.

**Qubits multiply dimensions.** One qubit has two basis states, so its Hilbert space is $\mathbb{C}^2$. For $n$ qubits it is the **tensor product** $\mathbb{C}^2 \otimes \cdots \otimes \mathbb{C}^2 = \mathbb{C}^{2^n}$. On vectors, the tensor product is the Kronecker product, which multiplies every entry of the first by every entry of the second:

$$\begin{pmatrix} a \\ b \end{pmatrix} \otimes \begin{pmatrix} c \\ d \end{pmatrix} = \begin{pmatrix} ac \\ ad \\ bc \\ bd \end{pmatrix}$$

Basis kets of $n$ qubits are labeled by bit strings read as binary numbers, $\lvert 1 \rangle \otimes \lvert 0 \rangle \otimes \lvert 1 \rangle = \lvert 101 \rangle = \lvert 5 \rangle$, so $n$ qubits index $N = 2^n$ keys.

**Amplitudes cannot be read.** 300 qubits carry $2^{300} \approx 2 \times 10^{90}$ amplitudes, more than there are atoms in the observable universe. But measurement returns *one* label $x$, drawn with probability $\lvert a_x \rvert^2$, and the superposition is gone. A uniform superposition over all keys, measured, is a uniformly random key, which is why "tries every key at once" is the wrong account. The accurate one: **a quantum algorithm rotates a unit vector in Hilbert space so that, when it is finally measured, it points almost entirely at the answer.**

## Unitary Matrices

Every operation on a quantum state must keep it a unit vector. The matrices that preserve length are the **unitary** ones, the complex analogue of rotations and reflections. $U$ is unitary if

$$U^\dagger U = I$$

where $U^\dagger$ ("U dagger") is the conjugate transpose. For a real matrix this is the orthogonality condition $R^T R = I$.

- Unitaries preserve inner products, $\langle U\phi \mid U\psi \rangle = \langle \phi \mid \psi \rangle$, and therefore every length and every angle.
- Every quantum gate is a unitary matrix, which makes quantum computation reversible and probability-preserving.

**Mirrors are unitary.** $M = I - 2\lvert u \rangle\langle u \rvert$ is its own conjugate transpose, so $M^\dagger M = M^2$, and

$$M^2 = I - 4\lvert u \rangle\langle u \rvert + 4\lvert u \rangle\underbrace{\langle u \mid u \rangle}_{1}\langle u \rvert = I$$

Reflecting twice returns every vector to where it started. Both of Grover's operations are mirrors, so both are legal quantum operations.

## The Hadamard Gate

The algorithm starts from a state with equal amplitude on every key. The **Hadamard gate** builds it:

$$H = \frac{1}{\sqrt{2}} \begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix}$$

$$H\lvert 0 \rangle = \frac{\lvert 0 \rangle + \lvert 1 \rangle}{\sqrt{2}}, \qquad H\lvert 1 \rangle = \frac{\lvert 0 \rangle - \lvert 1 \rangle}{\sqrt{2}}$$

Apply one $H$ to each of $n$ qubits, all starting in $\lvert 0 \rangle$, and expand the tensor product. For $n = 2$:

$$\frac{\lvert 0 \rangle + \lvert 1 \rangle}{\sqrt{2}} \otimes \frac{\lvert 0 \rangle + \lvert 1 \rangle}{\sqrt{2}} = \frac{1}{2}\big(\lvert 00 \rangle + \lvert 01 \rangle + \lvert 10 \rangle + \lvert 11 \rangle\big)$$

In general every bit string appears with the same amplitude, a **uniform superposition** over all $N = 2^n$ basis states:

$$\lvert \phi \rangle = H^{\otimes n}\lvert 0 \rangle^{\otimes n} = \frac{1}{\sqrt{N}} \sum_{x=0}^{N-1} \lvert x \rangle$$

Every key has amplitude $\frac{1}{\sqrt{N}}$ and probability $\frac{1}{N}$, so measuring now picks a key at random. One more fact for later: $H$ is its own inverse, $H^2 = I$.

Three further terms appear in every quantum text but not in this algorithm: Pauli matrices, Hermitian matrices and the Hamiltonian. They are in the [appendix](#appendix-three-more-terms).

---

# Grover's Search Algorithm

The algorithm alternates two reflections. Both act within a single plane of the $N$-dimensional state space, and in that plane their product is a rotation.

## The Oracle

The **oracle** $U_f$ is the quantum version of trying a key. It takes a basis state and flips its sign if that state is the solution:

$$U_f \lvert x \rangle = (-1)^{f(x)} \lvert x \rangle$$

where $f(x) = 1$ if $x$ is the solution and $f(x) = 0$ otherwise. Applied to a superposition, it flips the sign of one amplitude and leaves the others alone.

The oracle need not store the answer. It is a circuit that *checks* a candidate, as a lock checks a key or a program verifies a sudoku solution. Nor does it hand the answer over: it **marks** it with a relative minus sign, which changes no measurement probability. The rest of the algorithm converts that mark into probability.

If the solution is $\lvert s \rangle$, then

$$U_f = I - 2\lvert s \rangle\langle s \rvert$$

which is the **mirror** through the hyperplane orthogonal to $\lvert s \rangle$: it flips the $\lvert s \rangle$ component and keeps everything perpendicular to it.

## The Plane

Only two directions matter: the solution $\lvert s \rangle$ and the starting state $\lvert \phi \rangle$. They are not quite perpendicular, so for a second axis take the uniform superposition of everything *except* the solution:

$$\lvert s^\perp \rangle = \frac{1}{\sqrt{N-1}} \sum_{x \neq s} \lvert x \rangle$$

This is a unit vector orthogonal to $\lvert s \rangle$, and $\lvert \phi \rangle$ lies in the plane the two span, with coordinates

$$\langle s \mid \phi \rangle = \frac{1}{\sqrt{N}}, \qquad \langle s^\perp \mid \phi \rangle = \frac{N-1}{\sqrt{N-1}\,\sqrt{N}} = \sqrt{\frac{N-1}{N}}$$

Their squares sum to 1, so they are the sine and cosine of one angle $\theta$:

$$\lvert \phi \rangle = \sin\theta \, \lvert s \rangle + \cos\theta \, \lvert s^\perp \rangle, \qquad \sin\theta = \frac{1}{\sqrt{N}}$$

Draw $\lvert s^\perp \rangle$ horizontal and $\lvert s \rangle$ vertical. For large $N$, $\theta$ is tiny: the starting state is nearly horizontal, nearly perpendicular to the answer, and the probability of the answer is $\sin^2\theta = \frac{1}{N}$. This is the starting position of the warm-up.

In this plane the oracle is the reflection across the horizontal axis: it negates the $\lvert s \rangle$ coordinate and keeps the $\lvert s^\perp \rangle$ one. Alone, that only moves the state from $\theta$ above the axis to $\theta$ below it. A second reflection changes the outcome.

## Two Reflections Make a Rotation

> **Lemma**: Reflect across a line, then across a second line at angle $\alpha$ to the first. The result is a **rotation by $2\alpha$**.

**Proof.** In the plane, reflection across the line at angle $a$ from the horizontal is

$$\mathrm{Ref}_a = \begin{pmatrix} \cos 2a & \sin 2a \\ \sin 2a & -\cos 2a \end{pmatrix}$$

(it fixes $(\cos a, \sin a)$ and negates $(-\sin a, \cos a)$). Multiply two of them and apply the angle-difference identities:

$$\mathrm{Ref}_b \,\mathrm{Ref}_a = \begin{pmatrix} \cos 2(b-a) & -\sin 2(b-a) \\ \sin 2(b-a) & \cos 2(b-a) \end{pmatrix} = \mathrm{Rot}_{2(b-a)} \qquad \blacksquare$$

The rotation angle depends only on the angle *between* the mirrors, not on where the vector starts. Drag either mirror or the gold vector to check.

<div class="gv" id="gv-lemma">
  <div class="gv-title">Two mirrors make a rotation</div>
  <div class="gv-sub">Drag the round handles to turn mirror 1 (blue) or mirror 2 (orange), or drag the tip of the gold vector. Gray is after the first mirror; aqua is after both.</div>
  <svg id="gv-lemma-svg" viewBox="0 0 640 400" role="img" aria-label="Interactive: a vector reflected across two mirror lines through the origin ends up rotated by twice the angle between the mirrors"></svg>
  <div class="gv-read" id="gv-lemma-read" aria-live="polite"></div>
</div>
<p class="gv-cap">Move the gold vector anywhere: the gold-to-aqua arc never changes. It is always twice the angle between the mirrors.</p>

<script>
(function () {
  var C = GV.C, E = GV.el, svg = document.getElementById('gv-lemma-svg'), read = document.getElementById('gv-lemma-read');
  var cx = 320, cy = 200, R = 160;
  var a = 0.12, b = 0.62, g = -0.55;
  function X(ang, r) { return cx + r * Math.cos(ang); }
  function Y(ang, r) { return cy - r * Math.sin(ang); }
  function wrap(d) { while (d > Math.PI / 2) d -= Math.PI; while (d <= -Math.PI / 2) d += Math.PI; return d; }

  E('circle', { cx: cx, cy: cy, r: R, fill: 'none', stroke: C.grid, 'stroke-width': 1.5 }, svg);
  var m1 = E('line', { stroke: C.blue, 'stroke-width': 2, 'stroke-dasharray': '8 6' }, svg);
  var m2 = E('line', { stroke: C.orange, 'stroke-width': 2, 'stroke-dasharray': '8 6' }, svg);
  var arcM = E('path', { fill: 'none', stroke: C.ink2, 'stroke-width': 1.5 }, svg);
  var arcR = E('path', { fill: 'none', stroke: C.aqua, 'stroke-width': 3, opacity: 0.55 }, svg);
  var tM = E('text', { 'font-size': 14, fill: C.ink2, 'text-anchor': 'middle' }, svg);
  var tR = E('text', { 'font-size': 14, 'text-anchor': 'middle' }, svg); tR.style.fill = C.aqua;
  var v1 = GV.arrow(svg, '#777', 2.5), v2 = GV.arrow(svg, C.aqua, 3.5), v = GV.arrow(svg, C.gold, 3.5);
  var l1 = E('text', { 'font-size': 14 }, svg), l2 = E('text', { 'font-size': 14 }, svg), l0 = E('text', { 'font-size': 14 }, svg);
  l0.textContent = 'v'; l1.textContent = 'after mirror 1'; l2.textContent = 'after both';
  l0.style.fill = C.gold; l1.style.fill = '#999'; l2.style.fill = C.aqua;
  function handle(color) { return E('circle', { r: 11, fill: color, 'fill-opacity': 0.25, stroke: color, 'stroke-width': 2, 'class': 'gv-drag' }, svg); }
  var h1a = handle(C.blue), h1b = handle(C.blue), h2a = handle(C.orange), h2b = handle(C.orange), hv = handle(C.gold);

  function place(t, ang, r) {
    var c = Math.cos(ang), anchor = c > 0.3 ? 'start' : (c < -0.3 ? 'end' : 'middle');
    t.setAttribute('x', X(ang, r)); t.setAttribute('y', Y(ang, r) + 5); t.setAttribute('text-anchor', anchor);
  }
  function draw() {
    var L = R + 28;
    [[m1, a], [m2, b]].forEach(function (p) {
      p[0].setAttribute('x1', X(p[1], L)); p[0].setAttribute('y1', Y(p[1], L));
      p[0].setAttribute('x2', X(p[1] + Math.PI, L)); p[0].setAttribute('y2', Y(p[1] + Math.PI, L));
    });
    h1a.setAttribute('cx', X(a, L)); h1a.setAttribute('cy', Y(a, L));
    h1b.setAttribute('cx', X(a + Math.PI, L)); h1b.setAttribute('cy', Y(a + Math.PI, L));
    h2a.setAttribute('cx', X(b, L)); h2a.setAttribute('cy', Y(b, L));
    h2b.setAttribute('cx', X(b + Math.PI, L)); h2b.setAttribute('cy', Y(b + Math.PI, L));
    var d = wrap(b - a), g1 = 2 * a - g, g2 = g + 2 * d;
    v.set(cx, cy, X(g, R), Y(g, R)); v1.set(cx, cy, X(g1, R), Y(g1, R)); v2.set(cx, cy, X(g2, R), Y(g2, R));
    hv.setAttribute('cx', X(g, R)); hv.setAttribute('cy', Y(g, R));
    place(l0, g, R + 18); place(l1, g1, R + 18); place(l2, g2, R + 18);
    arcM.setAttribute('d', GV.arc(cx, cy, 46, a, a + d));
    tM.setAttribute('x', X(a + d / 2, 66)); tM.setAttribute('y', Y(a + d / 2, 66) + 5); tM.textContent = 'α';
    arcR.setAttribute('d', GV.arc(cx, cy, R, g, g + 2 * d));
    tR.setAttribute('x', X(g + d, R - 26)); tR.setAttribute('y', Y(g + d, R - 26) + 5); tR.textContent = '2α';
    read.innerHTML = 'angle between mirrors α = <b>' + GV.deg(Math.abs(d)) + '</b> &nbsp;·&nbsp; rotation of v = <b>' + GV.deg(Math.abs(2 * d)) + '</b>';
  }
  function ang(p) { return Math.atan2(cy - p.y, p.x - cx); }
  GV.drag(svg, h1a, function (p) { a = ang(p); draw(); });
  GV.drag(svg, h1b, function (p) { a = ang(p) - Math.PI; draw(); });
  GV.drag(svg, h2a, function (p) { b = ang(p); draw(); });
  GV.drag(svg, h2b, function (p) { b = ang(p) - Math.PI; draw(); });
  GV.drag(svg, hv, function (p) { g = ang(p); draw(); });
  draw();
})();
</script>

## The Diffusion Operator: Inversion About the Mean

The oracle is one mirror. For the second, Grover's algorithm uses the line through the starting state $\lvert \phi \rangle$, which is at angle $\theta$ to the oracle's mirror line. This is the **diffusion operator**:

$$D = 2\lvert \phi \rangle\langle \phi \rvert - I$$

To see what it does to amplitudes, apply it to $\lvert \psi \rangle = \sum_x a_x \lvert x \rangle$. Every entry of $\lvert \phi \rangle$ is $\frac{1}{\sqrt{N}}$, so

$$\langle \phi \mid \psi \rangle = \frac{1}{\sqrt{N}} \sum_x a_x = \sqrt{N}\,\bar{a}, \qquad \text{where } \bar{a} = \frac{1}{N}\sum_x a_x \text{ is the mean amplitude,}$$

and

$$D\lvert \psi \rangle = 2\lvert \phi \rangle \sqrt{N}\,\bar{a} - \lvert \psi \rangle = \sum_x \big(2\bar{a} - a_x\big)\lvert x \rangle$$

Every amplitude $a_x$ becomes $2\bar{a} - a_x$: it is **reflected about the mean**. An amplitude slightly above the mean lands slightly below it. One far *below* the mean, such as the one the oracle just made negative, lands far *above* it.

On hardware, $D$ is built as $H^{\otimes n}\,(2\lvert 0 \rangle\langle 0 \rvert - I)\,H^{\otimes n}$, where $\lvert 0 \rangle$ is key 0, the all-zeros string $\lvert 0 \cdots 0 \rangle$. $H^{\otimes n}$ maps that state to $\lvert \phi \rangle$ and is its own inverse, so a mirror about $\lvert 0 \cdots 0 \rangle$ sandwiched between Hadamards is a mirror about $\lvert \phi \rangle$.

**The smallest case, by hand.** Take $N = 4$ keys with key 2 as the answer.

| Step | Amplitudes $(a_0, a_1, a_2, a_3)$ | Mean $\bar{a}$ | $P(\text{key } 2)$ |
|---|---|---|---|
| Start, $\lvert \phi \rangle$ | $(\tfrac{1}{2}, \tfrac{1}{2}, \tfrac{1}{2}, \tfrac{1}{2})$ | $\tfrac{1}{2}$ | $\tfrac{1}{4}$ |
| Oracle $U_f$ | $(\tfrac{1}{2}, \tfrac{1}{2}, -\tfrac{1}{2}, \tfrac{1}{2})$ | $\tfrac{1}{4}$ | $\tfrac{1}{4}$ |
| Diffusion $D$: $2\bar{a} - a_x$ | $(0, 0, 1, 0)$ | | $\mathbf{1}$ |

After one query the answer is certain. The best classical strategy with one query (test one key, and if it fails, guess among the other three) succeeds with probability $\tfrac{1}{2}$. The oracle alone changed nothing measurable: the probability stayed at $\tfrac{1}{4}$ until the diffusion step made the minus sign interfere.

The same two steps for larger $N$ are below. Click any bar to choose which key is the answer.

<div class="gv" id="gv-amp">
  <div class="gv-title">Amplitude amplification, one mirror at a time</div>
  <div class="gv-sub" id="gv-amp-sub"></div>
  <svg id="gv-amp-svg" viewBox="0 0 640 300" role="img" aria-label="Interactive bar chart of amplitudes: the oracle flips the marked amplitude negative, diffusion reflects every amplitude about the mean"></svg>
  <div class="gv-read" id="gv-amp-read" aria-live="polite"></div>
  <div class="gv-ctl">
    <button class="gv-back">◀ Back</button>
    <button class="gv-next">Next ▶</button>
    <button class="gv-reset">Reset</button>
    <label>Keys N <select class="gv-n"><option>4</option><option selected>16</option><option>32</option><option>64</option></select></label>
  </div>
</div>
<p class="gv-cap">Orange is the answer; blue bars are the wrong keys; the dashed gold line is the mean the next diffusion will reflect about. Bar height is amplitude; probability is height squared. Keep clicking past the peak and watch the answer's bar shrink again.</p>

<script>
(function () {
  var C = GV.C, E = GV.el, root = document.getElementById('gv-amp'), svg = document.getElementById('gv-amp-svg');
  var sub = document.getElementById('gv-amp-sub'), read = document.getElementById('gv-amp-read');
  var bBack = root.querySelector('.gv-back'), bNext = root.querySelector('.gv-next'), bReset = root.querySelector('.gv-reset'), sel = root.querySelector('.gv-n');
  var x0 = 58, x1 = 626, y0 = 150, S = 118;
  var N, s, hist, shown, bars, hits, cancel = function () {};

  E('line', { x1: x0, x2: x1, y1: y0, y2: y0, stroke: C.dim, 'stroke-width': 1 }, svg);
  [1, 0.5, -0.5, -1].forEach(function (v) {
    E('line', { x1: x0, x2: x1, y1: y0 - v * S, y2: y0 - v * S, stroke: C.grid, 'stroke-width': 1 }, svg);
    var t = E('text', { x: x0 - 8, y: y0 - v * S + 4, 'font-size': 12, 'text-anchor': 'end' }, svg); t.style.fill = C.ink2; t.textContent = v;
  });
  var t0 = E('text', { x: x0 - 8, y: y0 + 4, 'font-size': 12, 'text-anchor': 'end' }, svg); t0.style.fill = C.ink2; t0.textContent = '0';
  var barG = E('g', {}, svg);
  var meanL = E('line', { x1: x0, x2: x1, stroke: C.gold, 'stroke-width': 2, 'stroke-dasharray': '7 5' }, svg);
  var meanT = E('text', { x: x1, 'font-size': 13, 'text-anchor': 'end' }, svg); meanT.style.fill = C.gold;

  function oracle(v) { return v.map(function (x, i) { return i === s ? -x : x; }); }
  function mean(v) { return v.reduce(function (p, q) { return p + q; }, 0) / v.length; }
  function diffuse(v) { var m = mean(v); return v.map(function (x) { return 2 * m - x; }); }

  function build() {
    GV.clear(barG); bars = []; hits = [];
    var w = (x1 - x0) / N;
    for (var i = 0; i < N; i++) {
      var r = E('rect', { x: x0 + i * w + w * 0.15, width: Math.max(1, w * 0.7), rx: Math.min(3, w * 0.1) }, barG);
      bars.push(r);
      var h = E('rect', { x: x0 + i * w, y: 20, width: w, height: 260, fill: 'transparent', style: 'cursor:pointer' }, barG);
      (function (j) { h.addEventListener('click', function () { s = j; reset(); }); })(i);
    }
  }
  function paint(v) {
    for (var i = 0; i < N; i++) {
      var y = y0 - v[i] * S;
      bars[i].setAttribute('y', Math.min(y, y0)); bars[i].setAttribute('height', Math.max(0.5, Math.abs(y - y0)));
      bars[i].setAttribute('fill', i === s ? C.orange : C.blue);
    }
  }
  function show(animate) {
    var cur = hist[hist.length - 1], step = hist.length - 1, k = Math.floor(step / 2), nextIsOracle = step % 2 === 0;
    var from = shown.slice();
    cancel();
    cancel = GV.tween(animate ? 650 : 0, function (t) {
      shown = from.map(function (f, i) { return f + (cur[i] - f) * t; });
      paint(shown);
    });
    var m = mean(cur);
    meanL.style.display = meanT.style.display = nextIsOracle ? 'none' : '';
    meanL.setAttribute('y1', y0 - m * S); meanL.setAttribute('y2', y0 - m * S);
    meanT.setAttribute('y', y0 - m * S - 6); meanT.textContent = 'mean ā = ' + m.toFixed(3);
    var th = Math.asin(1 / Math.sqrt(N)), kStar = Math.floor(Math.PI / (4 * th));
    if (step === 0) sub.textContent = 'Start: the uniform superposition |φ⟩. Every key has amplitude 1/√' + N + ' ≈ ' + (1 / Math.sqrt(N)).toFixed(3) + '. Next: the oracle.';
    else if (!nextIsOracle) sub.textContent = 'Oracle applied: the answer\'s amplitude flipped sign. Its probability is unchanged, but it now sits far below the mean. Next: diffusion.';
    else sub.textContent = 'Diffusion applied: every bar reflected about the dashed mean, so the answer shot up. That completes iteration ' + k + '. Next: the oracle again.';
    read.innerHTML = 'iterations k = <b>' + k + '</b> &nbsp;·&nbsp; P(answer) = <b>' + (cur[s] * cur[s]).toFixed(3) + '</b> &nbsp;·&nbsp; optimal k* = ' + kStar;
    bNext.textContent = nextIsOracle ? 'Next: oracle ▶' : 'Next: diffusion ▶';
    bBack.disabled = step === 0;
    bNext.disabled = step >= 4 * kStar + 4;
  }
  function reset() {
    var u = []; for (var i = 0; i < N; i++) u.push(1 / Math.sqrt(N));
    hist = [u]; shown = u.slice(); paint(shown); show(false);
  }
  function setN() { N = +sel.value; s = Math.floor(N * 0.6); build(); reset(); }
  bNext.addEventListener('click', function () {
    var cur = hist[hist.length - 1];
    hist.push((hist.length - 1) % 2 === 0 ? oracle(cur) : diffuse(cur)); show(true);
  });
  bBack.addEventListener('click', function () { if (hist.length > 1) { hist.pop(); show(true); } });
  bReset.addEventListener('click', reset);
  sel.addEventListener('change', setN);
  setN();
})();
</script>

## The Grover Iteration

One iteration applies both mirrors, oracle first:

$$G = D \cdot U_f$$

Neither mirror moves the state out of the plane. Written out,

$$U_f\lvert \psi \rangle = \lvert \psi \rangle - 2\langle s \mid \psi \rangle\,\lvert s \rangle, \qquad D\lvert \psi \rangle = 2\langle \phi \mid \psi \rangle\,\lvert \phi \rangle - \lvert \psi \rangle$$

so each output combines $\lvert \psi \rangle$ itself with a multiple of $\lvert s \rangle$ or $\lvert \phi \rangle$, and a state that starts in the plane of $\lvert s \rangle$ and $\lvert \phi \rangle$ stays in it. Within the plane, $U_f$ reflects across the $\lvert s^\perp \rangle$ axis and $D$ reflects across the line through $\lvert \phi \rangle$, and those two lines are $\theta$ apart. By the lemma, $G$ is a rotation by $2\theta$ toward $\lvert s \rangle$. The state starts at angle $\theta$, so after $k$ iterations it sits at angle

$$(2k+1)\,\theta \quad \text{from } \lvert s^\perp \rangle, \qquad P(\text{answer}) = \sin^2\!\big((2k+1)\theta\big).$$

This is the kick of the warm-up. The full algorithm:

1. **Initialize**: Prepare $\lvert 0 \rangle^{\otimes n}$ and apply $H^{\otimes n}$ to create $\lvert \phi \rangle$.
2. **Iterate**: Apply $G$ a total of $k$ times.
3. **Measure**: The outcome is $s$ with probability $\sin^2\!\big((2k+1)\theta\big)$.

What remains is the choice of $k$. First, here are the bars from the previous demo drawn as a single vector in the plane:

<div class="gv" id="gv-plane">
  <div class="gv-title">The Grover iteration in the (|s⊥⟩, |s⟩) plane</div>
  <div class="gv-sub" id="gv-plane-sub"></div>
  <svg id="gv-plane-svg" viewBox="0 0 640 420" role="img" aria-label="Step-by-step animation: the state vector is reflected across the horizontal axis by the oracle, then across the phi line by diffusion, rotating toward the solution by two theta per iteration"></svg>
  <div class="gv-read" id="gv-plane-read" aria-live="polite"></div>
  <div class="gv-ctl">
    <button class="gv-back">◀ Back</button>
    <button class="gv-next">Next ▶</button>
    <button class="gv-play">Play</button>
    <button class="gv-reset">Reset</button>
    <label>Keys N <select class="gv-n"><option>4</option><option selected>16</option><option>64</option><option>256</option></select></label>
  </div>
</div>
<p class="gv-cap">The highlighted dashed line is the mirror about to act. Gray is where the state was one step ago. Oracle then diffusion: two reflections, one rotation by 2θ.</p>

<script>
(function () {
  var C = GV.C, E = GV.el, root = document.getElementById('gv-plane'), svg = document.getElementById('gv-plane-svg');
  var sub = document.getElementById('gv-plane-sub'), read = document.getElementById('gv-plane-read');
  var bBack = root.querySelector('.gv-back'), bNext = root.querySelector('.gv-next'), bPlay = root.querySelector('.gv-play'), bReset = root.querySelector('.gv-reset'), sel = root.querySelector('.gv-n');
  var cx = 320, cy = 210, R = 160;
  function X(a, r) { return cx + r * Math.cos(a); }
  function Y(a, r) { return cy - r * Math.sin(a); }

  E('circle', { cx: cx, cy: cy, r: R, fill: 'none', stroke: C.grid, 'stroke-width': 1.5 }, svg);
  var mirO = E('line', { x1: cx - R - 30, x2: cx + R + 30, y1: cy, y2: cy, 'stroke-dasharray': '8 6' }, svg);
  var mirD = E('line', { 'stroke-dasharray': '8 6' }, svg);
  E('line', { x1: cx, x2: cx, y1: cy + R + 20, y2: cy - R - 20, stroke: C.grid, 'stroke-width': 1 }, svg);
  var arcP = E('path', { fill: 'none', stroke: C.gold, 'stroke-width': 1.5, opacity: 0.7 }, svg);
  var arcT = E('text', { 'font-size': 13 }, svg); arcT.style.fill = C.gold;
  var aS = GV.arrow(svg, C.orange, 3), aP = GV.arrow(svg, C.blue, 3);
  aS.set(cx, cy, cx, cy - R); aP.set(cx, cy, cx + R, cy);
  var tS = E('text', { x: cx + 10, y: cy - R - 6, 'font-size': 15 }, svg); tS.style.fill = C.orange; tS.textContent = '|s⟩ answer';
  var tP = E('text', { x: cx + R + 8, y: cy + 22, 'font-size': 15, 'text-anchor': 'end' }, svg); tP.style.fill = C.blue; tP.textContent = '|s⊥⟩';
  var tF = E('text', { 'font-size': 15 }, svg); tF.style.fill = C.aqua; tF.textContent = '|φ⟩';
  var ghost = GV.arrow(svg, '#5a5a5a', 2.5), st = GV.arrow(svg, C.gold, 4);
  var tPsi = E('text', { 'font-size': 15 }, svg); tPsi.style.fill = C.gold; tPsi.textContent = '|ψ⟩';

  var N, th, seq, i, shownAng, playing = false, timer = null, cancel = function () {};
  function build() {
    N = +sel.value; th = Math.asin(1 / Math.sqrt(N));
    var maxK = Math.ceil(Math.PI / (2 * th)); seq = [th];
    for (var j = 1; j <= 2 * maxK; j++) seq.push(j % 2 ? -seq[j - 1] : 2 * th - seq[j - 1]);
    mirD.setAttribute('x1', X(th, R + 30)); mirD.setAttribute('y1', Y(th, R + 30));
    mirD.setAttribute('x2', X(th + Math.PI, R + 30)); mirD.setAttribute('y2', Y(th + Math.PI, R + 30));
    tF.setAttribute('x', X(th, R + 34)); tF.setAttribute('y', Y(th, R + 34) + (th < 0.2 ? -8 : 0));
    i = 0; shownAng = th; draw(shownAng); label(false);
  }
  function draw(a) {
    st.set(cx, cy, X(a, R), Y(a, R));
    tPsi.setAttribute('x', X(a, R + 14) + (Math.cos(a) < 0 ? -26 : 4)); tPsi.setAttribute('y', Y(a, R + 14) + 5);
  }
  function label(animate) {
    var a = seq[i], prev = i ? seq[i - 1] : a, nextOracle = i % 2 === 0, k = Math.floor(i / 2);
    ghost.g.style.display = i ? '' : 'none';
    ghost.set(cx, cy, X(prev, R), Y(prev, R));
    mirO.setAttribute('stroke', nextOracle ? C.blue : C.dim); mirO.setAttribute('stroke-width', nextOracle ? 2.5 : 1);
    mirD.setAttribute('stroke', nextOracle ? C.dim : C.aqua); mirD.setAttribute('stroke-width', nextOracle ? 1 : 2.5);
    var from = shownAng;
    cancel();
    cancel = GV.tween(animate ? 700 : 0, function (t) { shownAng = from + (a - from) * t; draw(shownAng); });
    arcP.style.display = arcT.style.display = nextOracle ? '' : 'none';
    var r0 = 56;
    arcP.setAttribute('d', GV.arc(cx, cy, r0, 0, a));
    arcT.setAttribute('x', X(a / 2, r0 + 12) + 2); arcT.setAttribute('y', Y(a / 2, r0 + 12) + 4);
    arcT.textContent = '(2k+1)θ = ' + (2 * k + 1) + 'θ';
    if (i === 0) sub.textContent = 'Start at |φ⟩, angle θ = ' + GV.deg(th) + ' above |s⊥⟩. Next: the oracle reflects across the blue |s⊥⟩ line.';
    else if (!nextOracle) sub.textContent = 'Oracle: mirrored across |s⊥⟩, the state dips below the axis. Next: diffusion reflects across the aqua |φ⟩ line.';
    else sub.textContent = 'Diffusion: mirrored across |φ⟩. Net effect of the pair: a rotation of 2θ = ' + GV.deg(2 * th) + ' toward |s⟩.';
    var p = Math.pow(Math.sin(a), 2), kStar = Math.floor(Math.PI / (4 * th));
    read.innerHTML = 'iterations k = <b>' + k + '</b> &nbsp;·&nbsp; angle = <b>' + GV.deg(a) + '</b> &nbsp;·&nbsp; P(answer) = sin² = <b>' + p.toFixed(3) + '</b> &nbsp;·&nbsp; optimal k* = ' + kStar;
    bBack.disabled = i === 0; bNext.disabled = i === seq.length - 1;
  }
  function go(d) { var j = Math.max(0, Math.min(seq.length - 1, i + d)); if (j !== i) { i = j; label(true); } }
  function stop() { playing = false; clearInterval(timer); bPlay.textContent = 'Play'; }
  bNext.addEventListener('click', function () { stop(); go(1); });
  bBack.addEventListener('click', function () { stop(); go(-1); });
  bReset.addEventListener('click', function () { stop(); i = 0; label(true); });
  bPlay.addEventListener('click', function () {
    if (playing) { stop(); return; }
    if (i === seq.length - 1) { i = 0; label(true); }
    playing = true; bPlay.textContent = 'Pause';
    timer = setInterval(function () { if (i >= seq.length - 1) stop(); else go(1); }, 950);
  });
  sel.addEventListener('change', function () { stop(); build(); });
  build();
})();
</script>

## The Plane Inside the Full Space

The bars show the same invariance from another side. The oracle and the diffusion operator treat every wrong key identically, so the wrong keys' amplitudes start equal and **stay equal**. The state is always of the form $\alpha\lvert s \rangle + \beta\lvert s^\perp \rangle$, however many dimensions surround it.

The smallest case in which the surrounding space is visible is $N = 3$: three keys, with states on the unit sphere in $\mathbb{R}^3$. Below, key 2 is the answer. The state never leaves the aqua great circle, and the two wrong-key amplitudes $a_0$ and $a_1$ never differ. Drag to turn the sphere.

<div class="gv" id="gv-sphere">
  <div class="gv-title">Three keys: the state is trapped on one great circle</div>
  <div class="gv-sub" id="gv-sphere-sub">Each axis is one key. Drag to rotate.</div>
  <div class="gv-3d" id="gv-sphere-3d" role="img" aria-label="3D sphere for N equals 3: the Grover state vector moves step by step along a single great circle through the answer axis and the uniform superposition"></div>
  <div class="gv-read" id="gv-sphere-read" aria-live="polite"></div>
  <div class="gv-ctl">
    <button class="gv-next">Next step ▶</button>
    <button class="gv-play">Play</button>
    <button class="gv-reset">Reset</button>
  </div>
</div>
<p class="gv-cap">For N = 3 the rotation per iteration is 2θ ≈ 70.5°, so one iteration already gives P ≈ 0.926 and a second overshoots badly. Small N is coarse; large N rotates in fine steps.</p>

<script>
(function () {
  var root = document.getElementById('gv-sphere'), el = document.getElementById('gv-sphere-3d');
  var sub = document.getElementById('gv-sphere-sub'), read = document.getElementById('gv-sphere-read');
  var bNext = root.querySelector('.gv-next'), bPlay = root.querySelector('.gv-play'), bReset = root.querySelector('.gv-reset');
  var th = Math.asin(1 / Math.sqrt(3)), seq = [th];
  for (var j = 1; j <= 12; j++) seq.push(j % 2 ? -seq[j - 1] : 2 * th - seq[j - 1]);

  GV.ready3(function (THREE) {
    function boot() {
      if (el.clientWidth < 16) { setTimeout(boot, 120); return; }
      var W = el.clientWidth, H = el.clientHeight;
      var scene = new THREE.Scene(); scene.background = new THREE.Color(0x121212);
      var camera = new THREE.PerspectiveCamera(40, W / H, 0.05, 100);
      camera.position.set(0, 0.3, W < 520 ? 5.2 : 4.3); camera.lookAt(0, 0, 0);
      var renderer = new THREE.WebGLRenderer({ antialias: true });
      renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2)); renderer.setSize(W, H);
      el.appendChild(renderer.domElement);
      scene.add(new THREE.AmbientLight(0xffffff, 0.55));
      var dl = new THREE.DirectionalLight(0xffffff, 0.9); dl.position.set(3, 4, 5); scene.add(dl);
      var world = new THREE.Group(); scene.add(world);

      // key axes: |0> -> x, |1> -> z, |2> (answer) -> y (up)
      function V(a0, a1, a2) { return new THREE.Vector3(a0, a2, a1); }
      function line(pts, color, opts) {
        opts = opts || {};
        var g = new THREE.BufferGeometry().setFromPoints(pts);
        var m = opts.dash ? new THREE.LineDashedMaterial({ color: color, dashSize: 0.06, gapSize: 0.05, transparent: true, opacity: opts.op || 1 })
                          : new THREE.LineBasicMaterial({ color: color, transparent: true, opacity: opts.op || 1 });
        var l = new THREE.Line(g, m); if (opts.dash) l.computeLineDistances(); world.add(l); return l;
      }
      function circle(u, v, color, op) {
        var pts = []; for (var t = 0; t <= 128; t++) { var a = t / 128 * Math.PI * 2; pts.push(u.clone().multiplyScalar(Math.cos(a)).add(v.clone().multiplyScalar(Math.sin(a)))); }
        return line(pts, color, { op: op });
      }
      function label(text, color, pos, scale) {
        var c = document.createElement('canvas'); c.width = 256; c.height = 96;
        var x = c.getContext('2d'); x.font = '500 46px system-ui, sans-serif'; x.fillStyle = color; x.textAlign = 'center'; x.textBaseline = 'middle';
        x.fillText(text, 128, 48);
        var tex = new THREE.CanvasTexture(c); tex.colorSpace = THREE.SRGBColorSpace;
        var sp = new THREE.Sprite(new THREE.SpriteMaterial({ map: tex, depthTest: false, transparent: true }));
        sp.scale.set(0.5 * (scale || 1), 0.1875 * (scale || 1), 1); sp.position.copy(pos); world.add(sp); return sp;
      }

      var sph = new THREE.Mesh(new THREE.SphereGeometry(1, 48, 32), new THREE.MeshPhongMaterial({ color: 0x3a3a3a, transparent: true, opacity: 0.18, depthWrite: false }));
      world.add(sph);
      circle(V(1, 0, 0), V(0, 1, 0), 0x3a3a3a, 1); circle(V(1, 0, 0), V(0, 0, 1), 0x3a3a3a, 1); circle(V(0, 1, 0), V(0, 0, 1), 0x3a3a3a, 1);
      line([V(-1.25, 0, 0), V(1.25, 0, 0)], 0x8a8a8a); line([V(0, -1.25, 0), V(0, 1.25, 0)], 0x8a8a8a);
      line([V(0, 0, -1.25), V(0, 0, 1.25)], 0xd95926);
      label('|0⟩', '#c3c2b7', V(1.42, 0, 0)); label('|1⟩', '#c3c2b7', V(0, 1.42, 0)); label('|2⟩ = |s⟩', '#f08a5d', V(0, 0, 1.33));

      var sHat = V(0, 0, 1), pHat = V(1, 1, 0).normalize(), phi = V(1, 1, 1).normalize();
      var disk = new THREE.Mesh(new THREE.CircleGeometry(1, 96), new THREE.MeshBasicMaterial({ color: 0x199e70, transparent: true, opacity: 0.16, side: THREE.DoubleSide, depthWrite: false }));
      disk.quaternion.setFromUnitVectors(new THREE.Vector3(0, 0, 1), new THREE.Vector3().crossVectors(pHat, sHat).normalize());
      world.add(disk);
      circle(pHat, sHat, 0x199e70, 0.95);
      line([phi.clone().multiplyScalar(-1.2), phi.clone().multiplyScalar(1.2)], 0x199e70, { dash: true });
      label('|φ⟩', '#3fc79a', phi.clone().multiplyScalar(1.34), 0.9);
      label('|s⊥⟩', '#6fa8f0', pHat.clone().multiplyScalar(1.3), 0.9);
      line([V(0, 0, 0), pHat.clone()], 0x3987e5);

      var arrow = new THREE.Group(), mat = new THREE.MeshBasicMaterial({ color: 0xf2b21b });
      var shaft = new THREE.Mesh(new THREE.CylinderGeometry(0.026, 0.026, 0.86, 16), mat); shaft.position.y = 0.43;
      var head = new THREE.Mesh(new THREE.ConeGeometry(0.06, 0.14, 20), mat); head.position.y = 0.93;
      arrow.add(shaft); arrow.add(head); world.add(arrow);
      var trail = new THREE.Group(); world.add(trail);
      var dotGeo = new THREE.SphereGeometry(0.025, 12, 8), dotMat = new THREE.MeshBasicMaterial({ color: 0xa07a14 });
      var up = new THREE.Vector3(0, 1, 0);
      function stateAt(a) { return pHat.clone().multiplyScalar(Math.cos(a)).add(sHat.clone().multiplyScalar(Math.sin(a))); }
      function setArrow(a) { arrow.quaternion.setFromUnitVectors(up, stateAt(a).normalize()); }

      var i = 0, shown = th, playing = false, timer = null, cancel = function () {};
      function show(animate) {
        var a = seq[i], from = shown;
        cancel();
        cancel = GV.tween(animate ? 700 : 0, function (t) { shown = from + (a - from) * t; setArrow(shown); });
        while (trail.children.length > i) trail.remove(trail.children[trail.children.length - 1]);
        for (var j = trail.children.length; j < i; j++) { var d = new THREE.Mesh(dotGeo, dotMat); d.position.copy(stateAt(seq[j])); trail.add(d); }
        var a0 = Math.cos(a) / Math.SQRT2, a2 = Math.sin(a), k = Math.floor(i / 2);
        sub.textContent = i === 0 ? 'Start at |φ⟩ = (|0⟩+|1⟩+|2⟩)/√3. Each axis is one key. Drag to rotate.'
          : (i % 2 ? 'Oracle: the |2⟩ component flips sign. The state stays on the aqua circle.' : 'Diffusion: reflected across |φ⟩. Iteration ' + k + ' complete, still on the aqua circle.');
        read.innerHTML = 'a₀ = a₁ = <b>' + a0.toFixed(3) + '</b> &nbsp;·&nbsp; a₂ = <b>' + a2.toFixed(3) + '</b> &nbsp;·&nbsp; P(|2⟩) = <b>' + (a2 * a2).toFixed(3) + '</b> &nbsp;·&nbsp; iterations k = ' + k;
        bNext.disabled = i === seq.length - 1;
      }
      function stop() { playing = false; clearInterval(timer); bPlay.textContent = 'Play'; }
      bNext.addEventListener('click', function () { stop(); if (i < seq.length - 1) { i++; show(true); } });
      bReset.addEventListener('click', function () { stop(); i = 0; show(true); });
      bPlay.addEventListener('click', function () {
        if (playing) { stop(); return; }
        if (i === seq.length - 1) { i = 0; show(true); }
        playing = true; bPlay.textContent = 'Pause';
        timer = setInterval(function () { if (i >= seq.length - 1) stop(); else { i++; show(true); } }, 1000);
      });
      show(false);

      var rotX = 0.42, rotY = -0.62, drag = false, touched = false, lx = 0, ly = 0, visible = true, cvs = renderer.domElement;
      cvs.addEventListener('pointerdown', function (e) { drag = touched = true; lx = e.clientX; ly = e.clientY; cvs.setPointerCapture(e.pointerId); cvs.style.cursor = 'grabbing'; });
      cvs.addEventListener('pointermove', function (e) {
        if (!drag) return;
        rotY += (e.clientX - lx) * 0.008; rotX = Math.max(-1.3, Math.min(1.3, rotX + (e.clientY - ly) * 0.008));
        lx = e.clientX; ly = e.clientY;
      });
      function release() { drag = false; cvs.style.cursor = 'grab'; }
      cvs.addEventListener('pointerup', release); cvs.addEventListener('pointercancel', release);
      window.addEventListener('resize', function () {
        var w = el.clientWidth; if (w < 16) return;
        camera.aspect = w / el.clientHeight; camera.updateProjectionMatrix(); renderer.setSize(w, el.clientHeight);
      });
      if (window.IntersectionObserver) new IntersectionObserver(function (es) { visible = es[0].isIntersecting; }).observe(el);
      (function loop() {
        requestAnimationFrame(loop);
        if (!visible) return;
        if (!touched) rotY += 0.0025;
        world.rotation.set(rotX, rotY, 0);
        renderer.render(scene, camera);
      })();
    }
    boot();
  });
})();
</script>

---

# Why $\sqrt{N}$

The state points straight at $\lvert s \rangle$ when

$$(2k+1)\theta = \frac{\pi}{2}$$

For large $N$ the angle is small, and the Taylor series gives

$$\sin\theta = \theta - \frac{\theta^3}{6} + \cdots \approx \theta \quad\implies\quad \theta = \arcsin\!\left(\frac{1}{\sqrt{N}}\right) \approx \frac{1}{\sqrt{N}}$$

Substituting:

$$(2k+1) \cdot \frac{1}{\sqrt{N}} \approx \frac{\pi}{2} \quad\implies\quad k \approx \frac{\pi}{4}\sqrt{N} - \frac{1}{2}$$

Since $k$ must be a whole number, take $k^{\ast} = \left\lfloor \frac{\pi}{4\theta} \right\rfloor$, which lands within half a step of vertical:

| Keys $N$ | $\theta$ | $k^{\ast}$ | $P(\text{answer})$ at $k^{\ast}$ | Classical, same number of queries |
|---|---|---|---|---|
| $4$ | $30^\circ$ | $1$ | $1$ | $0.5$ |
| $16$ | $14.5^\circ$ | $3$ | $0.961$ | $0.25$ |
| $64$ | $7.2^\circ$ | $6$ | $0.997$ | $0.11$ |
| $1{,}024$ | $1.8^\circ$ | $25$ | $0.9995$ | $0.025$ |
| $10^6$ | $0.057^\circ$ | $785$ | $> 0.999999$ | $0.0008$ |

The classical column is the best possible with $k$ queries: test $k$ keys, and if none works, guess one of the rest. That succeeds with probability exactly $\frac{k+1}{N}$.

Grover's algorithm therefore solves unstructured search with $O(\sqrt{N})$ oracle queries, a **quadratic speedup** over the classical $O(N)$. By the Bennett–Bernstein–Brassard–Vazirani bound, every quantum algorithm for the problem needs $\Omega(\sqrt{N})$ queries (at least a constant times $\sqrt{N}$), so the speedup cannot be improved.

---

# The Overshoot: Why Grover's Algorithm Must Be Halted

In classical search, more work never hurts: each failed key narrows the possibilities. Grover's algorithm is different. The success probability after $k$ iterations is

$$P(k) = \sin^2\!\big((2k+1)\theta\big)$$

which is periodic in $k$. It peaks near 1 at $k^{\ast} \approx \frac{\pi}{4}\sqrt{N}$ and then comes back down:

| Iterations $k$ | Angle $(2k+1)\theta$ | $P(k)$ | State |
|---|---|---|---|
| $0$ | $\theta \approx \frac{1}{\sqrt{N}}$ | $\frac{1}{N}$ | Uniform start |
| $\frac{\pi}{8}\sqrt{N}$ | $\frac{\pi}{4}$ | $0.5$ | Halfway |
| $\frac{\pi}{4}\sqrt{N}$ | $\frac{\pi}{2}$ | $\approx 1$ | **Measure here** |
| $\frac{3\pi}{8}\sqrt{N}$ | $\frac{3\pi}{4}$ | $0.5$ | Past the answer |
| $\frac{\pi}{2}\sqrt{N}$ | $\pi$ | $\approx 0$ | Answer gone |

At twice the optimal count the state has rotated through $\lvert s \rangle$ and down to the horizontal axis on the far side, where the answer is almost never measured. The extra iterations destroyed a result that was already in hand.

The bars show the mechanism. Once the answer's amplitude is large, the oracle's sign flip drags the mean below zero. Reflecting about a negative mean pulls the answer's bar back *down* and sends the wrong keys' bars negative, so they gain probability at the answer's expense.

## The Overshoot Explorer

Set $N$ and $k$ with the sliders. The best classical strategy is plotted for comparison.

<div class="gv" id="gv-over">
  <div class="gv-title">Stop at the right moment</div>
  <div class="gv-sub">The circle shows the state after k iterations; the plot shows the success probability for every k. Gold dots are Grover; the blue line is the best classical strategy with the same number of queries.</div>
  <div class="gv-pair">
    <svg id="gv-over-circ" viewBox="0 0 320 320" role="img" aria-label="State vector on the circle after k Grover iterations"></svg>
    <svg id="gv-over-plot" viewBox="0 0 420 320" role="img" aria-label="Plot of success probability versus number of iterations, quantum oscillating and classical rising slowly"></svg>
  </div>
  <div class="gv-read" id="gv-over-read" aria-live="polite"></div>
  <div class="gv-ctl">
    <label>Keys N = <b id="gv-over-nv">64</b> <input type="range" id="gv-over-n" min="2" max="12" value="6" step="1"></label>
    <label>Iterations k = <b id="gv-over-kv">0</b> <input type="range" id="gv-over-k" min="0" max="20" value="0" step="1"></label>
  </div>
</div>
<p class="gv-cap">The first peak is the one you want; the curve rises again later, but every extra lap costs another ~√N queries for nothing.</p>

<script>
(function () {
  var C = GV.C, E = GV.el;
  var cs = document.getElementById('gv-over-circ'), ps = document.getElementById('gv-over-plot'), read = document.getElementById('gv-over-read');
  var nS = document.getElementById('gv-over-n'), kS = document.getElementById('gv-over-k'), nV = document.getElementById('gv-over-nv'), kV = document.getElementById('gv-over-kv');
  var cx = 160, cy = 160, R = 118;
  E('circle', { cx: cx, cy: cy, r: R, fill: 'none', stroke: C.grid, 'stroke-width': 1.5 }, cs);
  var aS = GV.arrow(cs, C.orange, 2.5), aP = GV.arrow(cs, C.blue, 2.5);
  aS.set(cx, cy, cx, cy - R); aP.set(cx, cy, cx + R, cy);
  var t1 = E('text', { x: cx + 8, y: cy - R + 4, 'font-size': 14 }, cs); t1.style.fill = C.orange; t1.textContent = '|s⟩';
  var t2 = E('text', { x: cx + R - 4, y: cy + 20, 'font-size': 14, 'text-anchor': 'end' }, cs); t2.style.fill = C.blue; t2.textContent = '|s⊥⟩';
  var arc = E('path', { fill: 'none', stroke: C.gold, 'stroke-width': 1.5, opacity: 0.6 }, cs);
  var st = GV.arrow(cs, C.gold, 3.5);

  var L = 46, Rr = 404, T = 18, B = 272;
  var grid = E('g', {}, ps), curve = E('path', { fill: 'none', stroke: C.gold, 'stroke-width': 1.2, opacity: 0.45 }, ps);
  var cl = E('path', { fill: 'none', stroke: C.blue, 'stroke-width': 2 }, ps);
  var kLine = E('line', { y1: T, y2: B, stroke: C.aqua, 'stroke-width': 1.5, 'stroke-dasharray': '5 4' }, ps);
  var kLab = E('text', { y: T + 12, 'font-size': 12 }, ps); kLab.style.fill = C.aqua;
  var dots = E('g', {}, ps);
  var cur = E('circle', { r: 7, fill: 'none', stroke: C.ink, 'stroke-width': 2 }, ps);
  var xl = E('text', { x: (L + Rr) / 2, y: 312, 'font-size': 13, 'text-anchor': 'middle' }, ps); xl.style.fill = C.ink2; xl.textContent = 'iterations k';

  var N, th, kMax, kStar;
  function px(k) { return L + (Rr - L) * k / kMax; }
  function py(p) { return B - (B - T) * p; }
  function P(k) { return Math.pow(Math.sin((2 * k + 1) * th), 2); }
  function setN() {
    N = Math.pow(2, +nS.value); th = Math.asin(1 / Math.sqrt(N));
    kStar = Math.floor(Math.PI / (4 * th)); kMax = Math.max(6, Math.ceil(3 * Math.PI / (4 * th)));
    kS.max = kMax; if (+kS.value > kMax) kS.value = kMax;
    nV.textContent = N;
    GV.clear(grid);
    [0, 0.25, 0.5, 0.75, 1].forEach(function (p) {
      E('line', { x1: L, x2: Rr, y1: py(p), y2: py(p), stroke: C.grid }, grid);
      var t = E('text', { x: L - 6, y: py(p) + 4, 'font-size': 11, 'text-anchor': 'end' }, grid); t.style.fill = C.ink2; t.textContent = p;
    });
    var step = Math.max(1, Math.ceil(kMax / 8));
    for (var k = 0; k <= kMax; k += step) {
      var t = E('text', { x: px(k), y: B + 18, 'font-size': 11, 'text-anchor': 'middle' }, grid); t.style.fill = C.ink2; t.textContent = k;
    }
    var d = '';
    for (var j = 0; j <= 400; j++) { var x = kMax * j / 400; d += (j ? 'L' : 'M') + px(x).toFixed(1) + ',' + py(P(x)).toFixed(1); }
    curve.setAttribute('d', d);
    var dc = '';
    for (var q = 0; q <= kMax; q++) dc += (q ? 'L' : 'M') + px(q).toFixed(1) + ',' + py(Math.min(1, (q + 1) / N)).toFixed(1);
    cl.setAttribute('d', dc);
    GV.clear(dots);
    var r = kMax > 60 ? 1.8 : 3.2;
    for (k = 0; k <= kMax; k++) E('circle', { cx: px(k), cy: py(P(k)), r: r, fill: C.gold }, dots);
    kLine.setAttribute('x1', px(kStar)); kLine.setAttribute('x2', px(kStar));
    kLab.setAttribute('x', px(kStar) + 5); kLab.textContent = 'k* = ' + kStar;
    setK();
  }
  function setK() {
    var k = +kS.value, a = (2 * k + 1) * th, p = P(k), c = Math.min(1, (k + 1) / N);
    kV.textContent = k;
    st.set(cx, cy, cx + R * Math.cos(a), cy - R * Math.sin(a));
    arc.setAttribute('d', GV.arc(cx, cy, 40, 0, Math.min(a, 2 * Math.PI - 0.01)));
    cur.setAttribute('cx', px(k)); cur.setAttribute('cy', py(p));
    var note = k < kStar ? 'still climbing' : (k === kStar ? 'measure now' : 'overshot: you did more work and lost probability');
    read.innerHTML = 'Grover P = <b>' + p.toFixed(4) + '</b> &nbsp;·&nbsp; classical P = <b>' + c.toFixed(4) + '</b> &nbsp;·&nbsp; angle = ' + GV.deg(a) + ' &nbsp;·&nbsp; ' + note;
  }
  nS.addEventListener('input', setN);
  kS.addEventListener('input', setK);
  setN();
})();
</script>

Two settings worth trying:

- $N = 64$: drag $k$ up slowly. The probability rises to nearly 1 at $k = 6$, then falls back toward 0.
- $N = 1024$: the rise is slower and smoother, peaking at $k = 25$, and the classical line has barely left the floor.

Stopping on time requires knowing $N$. With $M$ correct answers instead of one it requires knowing $M$ too, since then $\sin\theta = \sqrt{M/N}$ and $k^{\ast} \approx \frac{\pi}{4}\sqrt{N/M}$. When $M$ is unknown, a variant due to Boyer, Brassard, Høyer and Tapp picks iteration counts from a growing random schedule and still finishes in $O(\sqrt{N/M})$ expected queries.

---

# The Circuit

Read the circuit left to right. A column of Hadamards prepares $\lvert \phi \rangle$. Each iteration is then the oracle $U_f$ followed by the diffusion operator, drawn as $H$, $U_0$, $H$. The gate $U_0 = I - 2\lvert 0 \rangle\langle 0 \rvert$ is the mirror $2\lvert 0 \rangle\langle 0 \rvert - I$ up to an overall sign, which is an unobservable global phase. The bottom wire is a helper qubit in $\lvert - \rangle = \frac{\lvert 0 \rangle - \lvert 1 \rangle}{\sqrt{2}}$: each $\oplus$ flips it when that gate's condition holds ($f(x) = 1$ for $U_f$, $x = 0$ for $U_0$), and flipping $\lvert - \rangle$ multiplies it by $-1$, which is the standard way to produce a sign flip. Measuring the top $n$ wires after the last iteration (not drawn) gives $s$ with high probability.

![Grover's search circuit diagram](/blog/assets/2024/grovers/grove5.png)

[Quirk](https://algassert.com/quirk) is a free drag-and-drop circuit simulator that shows amplitudes live. A 3-qubit Grover circuit built there reproduces the bars from this post.

---

# Conclusion

Grover's algorithm finds one item among $N$ in about $\frac{\pi}{4}\sqrt{N}$ queries by alternating two mirrors. Together they rotate a unit vector by a fixed angle within a two-dimensional slice of Hilbert space. The algorithm stops when that vector points at the answer, and continuing past that point undoes the result.

Unstructured search can look contrived, since real databases are indexed. The technique underneath it, **amplitude amplification**, is general: it gives a quadratic speedup wherever exhaustive search is the bottleneck, and it appears as a subroutine in many other quantum algorithms.

For a condensed, hand-written sketch of the derivation based on Nielsen and Chuang, see [this PDF](/blog/assets/2025/grovers/sketch.pdf).

### Further Resources

- [3Blue1Brown: But what is quantum computing? (Grover's Algorithm)](https://www.youtube.com/watch?v=RQWpF2Gb-gU) (2025), and the companion post [Where my explanation of Grover's algorithm failed](https://3blue1brown.substack.com/p/where-my-explanation-of-grovers-algorithm). The best visual treatment there is, and a thorough dismantling of the "tries everything in parallel" myth.
- [IBM Quantum Learning: Grover's algorithm](https://quantum.cloud.ibm.com/learning/en/modules/computer-science/grovers): build and run it in Qiskit.
- [Quirk](https://algassert.com/quirk): an in-browser circuit simulator with live amplitude displays.
- [Gordon Ma: A Visual Introduction to Grover's Algorithm and Reflections](https://www.youtube.com/watch?v=c30KrWjHaw4) (video)

### Sources

L. K. Grover. "A fast quantum mechanical algorithm for database search." *Proceedings of the 28th ACM Symposium on Theory of Computing* (STOC), May 1996, pp. 212–219. arXiv: quant-ph/9605043.

C. H. Bennett, E. Bernstein, G. Brassard, U. Vazirani. "Strengths and weaknesses of quantum computing." *SIAM Journal on Computing* 26(5), 1997. arXiv: quant-ph/9701001.

M. Boyer, G. Brassard, P. Høyer, A. Tapp. "Tight bounds on quantum searching." *Fortschritte der Physik* 46, 1998. arXiv: quant-ph/9605034.

M. A. Nielsen and I. L. Chuang. *Quantum Computation and Quantum Information*. 10th anniversary ed. Cambridge University Press, 2010. ISBN: 978-1-107-00217-3.

---

# Appendix: Three More Terms

Nothing above uses these, but they appear in every quantum text.

## Pauli Matrices

The three **Pauli matrices** are the basic single-qubit operations:

$$\sigma_x = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}, \quad
\sigma_y = \begin{pmatrix} 0 & -i \\ i & 0 \end{pmatrix}, \quad
\sigma_z = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}$$

- $\sigma_x$ is the **bit flip** (the NOT gate): $\sigma_x \lvert 0\rangle = \lvert 1\rangle$.
- $\sigma_z$ is the **phase flip**: $\sigma_z \lvert 1\rangle = -\lvert 1\rangle$. Outcome probabilities are unchanged, but the sign can later interfere. Grover's oracle is a phase flip aimed at one key out of $N$.
- $\sigma_y = i\sigma_x\sigma_z$ combines both.

Each Pauli matrix is both Hermitian ($\sigma = \sigma^\dagger$) and unitary ($\sigma^\dagger \sigma = I$), so it squares to the identity, like the Hadamard gate and the mirrors. Together with $I$, they form a basis for all $2 \times 2$ Hermitian matrices.

## Hermitian Matrices

A matrix $A$ is **Hermitian** (self-adjoint) if $A = A^\dagger$: every diagonal entry is real, and each entry above the diagonal is the complex conjugate of its mirror image below. For example, $\begin{pmatrix} 2 & 1-i \cr 1+i & 3 \end{pmatrix}$.

- All eigenvalues are **real**.
- Eigenvectors for distinct eigenvalues are **orthogonal**.
- A Hermitian matrix is diagonalized by a unitary matrix (the spectral theorem): $A = \sum_j \lambda_j \lvert v_j \rangle\langle v_j \rvert$, a weighted sum of projectors.

Anything that can be physically **measured** (energy, position, momentum) is represented by a Hermitian operator, and its eigenvalues are the possible results, which is why they have to be real.

## The Hamiltonian

The **Hamiltonian** $\hat{H}$ is the Hermitian matrix representing the total energy of a quantum system. It governs time evolution through the **Schrödinger equation**:

$$i\hbar \frac{d}{dt} \lvert \psi(t) \rangle = \hat{H} \lvert \psi(t) \rangle$$

This is a first-order linear ODE, the matrix version of $\frac{dy}{dx} = ky$ with solution $y = y_0 e^{kx}$. When $\hat{H}$ is time-independent its solution is

$$\lvert \psi(t) \rangle = e^{-i\hat{H}t/\hbar} \lvert \psi(0) \rangle$$

The operator $e^{-i\hat{H}t/\hbar}$ is unitary, so time evolution in quantum mechanics is a rotation of the state vector in Hilbert space. Grover's iteration is a discrete rotation of the same kind.

> **Notation**: three objects share a letter. The Hamiltonian is $\hat{H}$, the Hadamard gate is $H$, and the Hilbert space is $\mathcal{H}$.
