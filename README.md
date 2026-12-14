# A sharp exponent bound in the Birch–Erdős theorem

Let $p,q>1$ be coprime integers. Write $\mathrm{FS}_0(S)$ for the set of finite sums of distinct elements of $S$, including the empty sum. A set $S\subseteq\mathbb N$ is **complete** if $\mathrm{FS}_0(S)$ contains every sufficiently large positive integer.

In 1959, Birch [1] proved that $\{p^a q^b:a,b\ge0\}$ is complete, answering a conjecture of Erdős. His paper also records Davenport's observation that the exponent $b$ can be bounded independently of the integer being represented. This leads to the question of how small that bound can be. Let $K(p,q)$ be the least nonnegative integer $K$ for which

$$
\{p^a q^b:a\ge0,\ 0\le b\le K\}
$$

is complete.

Hegyvári [2] obtained an effective bound for $K(p,q)$, subsequently improved by Fang [3]. Bergelson and Simmons [4, Corollary 1.12] proved the uniform estimate $K(p,q)\le4p-5$. Fang and Chen [5] also obtained explicit bounds for both the exponent range and the threshold beyond which every integer is representable. The 2026 preprint of Song and Yue [6] states the further bound $K(p,q)\le2p-3$ for $p\ge3$. We prove the following bound by an elementary argument.

> There is an absolute constant $p_0$ such that, for every $p\ge p_0$ and every $q>1$ coprime to $p$,
>
> $$
> K(p,q)\le p-1.
> $$
>
> This uniform bound is best possible. In fact,
>
> $$
> K(p,p+1)=p-1\qquad(p\ge p_0).
> $$

All requirements that $p$ be sufficiently large below are independent of $q$, and can be absorbed into the same absolute constant $p_0$.

## 1. Why $p-1$ cannot be replaced by $p-2$

For this part, $p\ge3$ is enough. Take $q=p+1$ and allow only $0\le b\le p-2$. We claim that none of the integers

$$
(p-1)p^t\qquad(t\ge0)
$$

is representable.

Suppose first that $t\ge1$ and such a representation exists. Reducing modulo $p$, only the terms with $a=0$ remain. Since

$$
q^b\equiv1\pmod p,
$$

the number of these terms is divisible by $p$. There are at most $p-1$ available terms, so none is used. Divide the representation by $p$ and repeat. After $t$ divisions, this gives a representation of $p-1$.

But every available term other than $1$ is at least $p$, and $1$ can be used only once. Thus $p-1$ is not representable for $p\ge3$, which also handles $t=0$.

There are therefore infinitely many missing integers, so the uniform bound cannot be reduced to $p-2$.

## 2. How the proof fits together

Fix a sufficiently large $p$, and put

$$
Y=\{p^a q^b:a\ge0,\ 0\le b<p\},\qquad
r=\lceil p^{4/5}\rceil,
$$

$$
E=\{0,\ldots,r-1\},\qquad
U=\{r,\ldots,p-1\}.
$$

Coprimality ensures that distinct exponent pairs give distinct terms. We reserve the few columns indexed by $E$ for arithmetic progressions, and use the remaining columns to complete the representations. Three facts suffice.

1. There is a positive integer $d$ coprime to $q$ such that, for every $L\ge0$,

   $$
   \operatorname{FS}_0\{p^a q^b:a\ge L,\ b\in E\}
   $$

   contains arbitrarily long arithmetic progressions with common difference $dp^L$.

2. We can fix $L\ge1$ and a finite set $F\subset Y$ such that $\operatorname{FS}_0(F)$ contains a complete residue system modulo $dp^L$, and

   $$
   F\cap\{p^a q^b:a\ge L,\ b\in E\}=\varnothing.
   $$

3. For this fixed $F$, put

   $$
   S_n=Y\setminus\bigl(F\cup\{p^a q^b:a<n,\ b\in E\}\bigr).
   $$

   There is a positive integer $M$, independent of $n$, such that every sufficiently large integer $x$ admits $u\in\operatorname{FS}_0(S_n)$ with

   $$
   0\le x-u<M.
   $$

   The threshold for $x$ may depend on $n$.

Here is how these facts give completeness. Write

$$
C_F=\sum_{f\in F}f.
$$

By the first fact, choose a progression

$$
v+dp^L\{0,1,\ldots,J\}
\subseteq
\operatorname{FS}_0\{p^a q^b:L\le a<n,\ b\in E\},
$$

where $Jdp^L\ge C_F+M$. Each member of a finite progression has a finite representation, so all these representations fit inside a common truncation $a<n$.

For a sufficiently large $x$, the third fact gives $u\in\operatorname{FS}_0(S_n)$ such that

$$
0\le x-v-C_F-u<M.
$$

The second fact gives $f\in\operatorname{FS}_0(F)$ such that

$$
f\equiv x-v-u\pmod{dp^L}.
$$

Since $0\le f\le C_F$, we have

$$
x-v-u-f=jdp^L\qquad(0\le j\le J).
$$

Hence

$$
x=(v+jdp^L)+f+u.
$$

The three sums use disjoint sets of original terms. Thus $Y$ is complete. We now prove the three facts in order.

## 3. Arbitrarily long progressions with a fixed difference

We first find a nonnegative integer $c$, a positive integer $d$ coprime to $q$, and a finite set $D\subseteq\mathbb N_0$ containing a complete residue system modulo $p$, such that

$$
c+d\bigl(D+\{0,1\}\bigr)
\subseteq\operatorname{FS}_0\{q^b:b\in E\}.
$$

Take $Q=-q$ if $q\equiv-1\pmod p$, and $Q=q$ otherwise. Let $t$ be the multiplicative order of $Q$ modulo $p$.

### When $t<p^{1/4}$

Put

$$
u=Q^t,\qquad d=|u-1|,\qquad h=\lceil\sqrt p\rceil.
$$

Choose exactly one of $1,u$, and independently choose exactly $h$ terms from

$$
u^2,u^3,\ldots,u^{2h+1}.
$$

The largest exponent of $q$ used here is $(2h+1)t<r$.

Since $u\equiv1\pmod p$, any two $h$-element index sets $J,J'$ satisfy

$$
\frac{\sum_{j\in J}u^j-\sum_{j\in J'}u^j}{u-1}
\equiv\sum_{j\in J}j-\sum_{j\in J'}j\pmod p.
$$

The sums of $h$ distinct integers from a block of $2h$ consecutive integers form an interval of $h^2+1\ge p$ integers. This follows by moving the indices, one at a time, from the leftmost $h$ positions to the rightmost $h$ positions.

Subtract the least of the corresponding $h$-term sums and divide by $d$. The resulting set $D\subseteq\mathbb N_0$ covers every residue class modulo $p$. The independent choice between $1$ and $u$ gives a further translation by $d$.

This also works when $Q<0$: replacing the negative terms in a finite list by their absolute values translates its entire set of subset sums. Translating back to the positive terms gives the required inclusion. Also,

$$
\gcd(d,q)=1.
$$

In particular, when $q\equiv\pm1\pmod p$, we can take $t=1$ and hence

$$
d=|Q-1|,\qquad Q\in\{q,-q\},\quad Q\equiv1\pmod p.
$$

### When $t\ge p^{1/4}$

Here $Q=q$. We show that the subset sums of $q,q^2,\ldots,q^{r-1}$ cover every residue class modulo $p$. We can then take

$$
c=0,\qquad d=1,\qquad
D=\operatorname{FS}_0\{q,q^2,\ldots,q^{r-1}\}.
$$

Work in $G=\mathbb Z/p\mathbb Z$. We use the following elementary inequality: if $0\in V$ and every nonzero element of $V$ is a unit, then

$$
|X+V|\ge\min\{p,|X|+|V|-1\}
\qquad(\varnothing\ne X\subseteq G).
$$

For completeness, induct on $|V|$. If $X\ne G$ and $V\ne\{0\}$, choose $x\in X$ with $x+V\not\subseteq X$, and put

$$
X'=X\cup(x+V),\qquad V'=V\cap(X-x).
$$

Then

$$
0\in V'\subsetneq V,\qquad
X'+V'\subseteq X+V,\qquad
|X'|+|V'|=|X|+|V|,
$$

so induction gives the inequality. Such an $x$ exists because a nonempty proper subset of $G$ cannot be invariant under translation by a unit.

Select terms from $q,q^2,\ldots,q^{r-1}$ successively, and let $X$ be the subset sums of the terms already chosen. As long as at most $(r-1)/2$ terms have been used, the distinct residues of the remaining terms form a set $V$ with

$$
|V|\ge\frac{r-1}{2\lceil(r-1)/t\rceil}
\ge\frac{p^{1/4}}4.
$$

Applying the inequality to $V\cup\{0\}$ repeatedly, every residue is a sum of at most

$$
k=\lceil4p^{3/4}\rceil
$$

elements of $V$, with repetitions allowed.

Moreover,

$$
\sum_{z\in G}|(X+z)\setminus X|=|X|(p-|X|),
$$

and the function $z\mapsto|(X+z)\setminus X|$ is subadditive. It follows that some available $v\in V$ satisfies

$$
|(X+v)\setminus X|
\ge\frac{|X|(p-|X|)}{kp}
\ge\frac{\min\{|X|,p-|X|\}}{2k}.
$$

Choose a remaining term with this residue. While $|X|<p/2$, this rule increases $|X|$ by a fixed proportion of its current size. Once $|X|\ge p/2$, it decreases the number of missing residues by a fixed proportion. Thus all residues are covered after

$$
O(k\log p)=o(r)
$$

choices, before half the terms have been used.

### Passing from the finite pattern to long progressions

Put

$$
V_0=\{0\},\qquad
V_j=D+\{0,1\}+pV_{j-1}\qquad(j\ge1).
$$

Suppose every interval of consecutive integers contained in any $V_j$ has at most $J$ elements. Then each consecutive component of $D+pV_{j-1}$ also has at most $J$ elements. Taking its union with its translate by $1$ adds at least one element for each component. Since $D$ covers every residue class modulo $p$,

$$
|V_j|
\ge\left(1+\frac1J\right)|D+pV_{j-1}|
\ge p\left(1+\frac1J\right)|V_{j-1}|.
$$

This contradicts

$$
\max V_j\le(\max D+1)\frac{p^j-1}{p-1}.
$$

Thus the sets $V_j$ contain arbitrarily long intervals of consecutive integers.

Using the finite pattern independently in successive rows places a translate of $dp^L V_j$ inside

$$
\operatorname{FS}_0\{p^a q^b:L\le a<L+j,\ b\in E\}.
$$

This proves the first fact.

## 4. Reserving a complete residue system

Write

$$
d=d_0d_1,
$$

where every prime divisor of $d_0$ divides $p$, and $\gcd(d_1,p)=1$. Choose $s\ge1$ such that $d_0\mid p^s$.

We first deal with the modulus $d_0p^L$.

### The case $q\not\equiv\pm1\pmod p$

For a nonempty set $X\subseteq\mathbb Z/p\mathbb Z$ and units $u,v$ with $v\not\equiv\pm u\pmod p$, we have

$$
|X+\{0,u\}+\{0,v\}|
\ge\min\{p,|X|+3\}.
$$

Indeed, passing from $X$ to $X+\{0,u\}$ increases the size of a nonempty proper subset by at least one. If this increase is exactly one, the resulting set is a cyclic interval with step $u$. When its size is between $2$ and $p-2$, translation by $v\not\equiv\pm u$ adds at least two elements. The remaining sizes give the inequality directly.

Pair consecutive terms in $\{q^b:b\in U\}$. Since

$$
3\lfloor |U|/2\rfloor\ge p-1,
$$

their subset sums cover every residue class modulo $p$. Choosing successively in the rows $a=0,\ldots,2s-1$ therefore covers every residue class modulo $p^{2s}$.

Take $L=s$. Since $d_0p^L\mid p^{2s}$, the finite set

$$
F_0=\{p^a q^b:0\le a<2s,\ b\in U\}
$$

has subset sums covering every residue class modulo $d_0p^L$, and uses no column from $E$.

### The case $q\equiv\pm1\pmod p$

Use the choice from the preceding section:

$$
d=|Q-1|,\qquad Q\equiv1\pmod p.
$$

Write

$$
g=Q-1=p^\ell u,\qquad \ell\ge1,\quad p\nmid u.
$$

We do not require $u$ to be coprime to $p$. Work first with the signed terms $Q^b$; changing them back to positive terms only translates their subset sum set.

For a choice of indices $J\subseteq\{0,\ldots,p-1\}$ in one row, write

$$
\sum_{b\in J}Q^b=k+gv,\qquad
k=|J|,\qquad
v=\sum_{b\in J}\frac{Q^b-1}{Q-1}.
$$

For fixed $k$,

$$
v\equiv\sum_{b\in J}b\pmod{p^\ell},
$$

and the sums on the right form an interval of $k(p-k)+1$ consecutive integers. Thus:

- If $1\le k\le p-1$, the possible values of $v$ cover every residue class modulo $p$.
- If $3\le k\le p-3$ and $\ell\ge2$, then for each residue class modulo $p$ there are two possible values of $v$ differing by $p$ modulo $p^2$.

Given an integer $x$, choose the counts $k_i$ row by row so that the sum through row $i$ is congruent to $x$ modulo $p^{i+1}$. This determines $k_i$ only modulo $p$; the parameter $v_i$ first affects row $i+\ell$.

We can first arrange that

$$
1\le k_j\le p-1
$$

for $j=0$ or $1$. If $x\not\equiv0\pmod p$, row $0$ already has this property. Otherwise, we may choose $k_0=0$ or $p$. These choices change the residue required in the next row by

$$
\frac1p\sum_{b=0}^{p-1}Q^b
\equiv1+\frac{g(p-1)}2\not\equiv0\pmod p.
$$

For even $p>2$, the expression on the right is congruent to either $1$ or $1+p/2$, so it is still nonzero. At least one choice therefore gives $1\le k_1\le p-1$.

Whenever $1\le k_j\le p-1$, we can choose $v_j\pmod p$ so that

$$
3\le k_{j+\ell}\le p-3.
$$

The required residue in that row has the form $c-uv_j$. If $h=\gcd(u,p)$, then $h\le p/2$. For sufficiently large $p$, the interval $[3,p-3]$ contains at least $h$ consecutive integers, and hence meets every residue class modulo $h$.

If $\ell\ge2$ and $3\le k_j\le p-3$, then, after fixing $v_j\pmod p$, we can choose between two values differing by $p$ modulo $p^2$. They leave the residue required in row $j+\ell$ unchanged, but change the residue required in the following row by

$$
u\not\equiv0\pmod p.
$$

Since $\ell\ge2$, the parameter $v_{j+\ell}$ does not yet affect that following row. Thus we can arrange $1\le k_{j+\ell+1}\le p-1$ without fixing the subset in row $j+\ell$.

We can now increase the number of consecutive rows with counts between $1$ and $p-1$. Suppose there are $n\le\ell$ such rows, with their parameters $v_i$ still unchosen. Moving forward by $\ell$ rows, we can make all $n$ counts lie between $3$ and $p-3$. If $n<\ell$, move forward by another $\ell$ rows and use the two choices in the last row. This gives $n+1$ consecutive rows with counts between $1$ and $p-1$.

The choices can be made successively because $v_i$ first affects row $i+\ell$, while each block under consideration has length at most $\ell$.

Starting at $j\in\{0,1\}$, at most $\ell-1$ such increases give a block of $\ell$ rows beginning no later than

$$
j+2\ell(\ell-1)\le2\ell^2-2\ell+1.
$$

The property then continues indefinitely by shifts of $\ell$ rows. If $\ell=1$, the first propagation alone suffices. Thus, with

$$
L=2\ell^2+s+2,
$$

we may ensure that every count in rows $L-s,\ldots,L-1$ lies between $1$ and $p-1$.

Let $B_0$ be the chosen sum in the first $L$ rows, and let $v_i^0$ be the corresponding parameters. Keep all counts fixed and vary only the last $s$ rows. The total sum changes by

$$
gp^{L-s}z,\qquad
z=\sum_{i=L-s}^{L-1}p^{i-(L-s)}(v_i-v_i^0).
$$

Each difference $v_i-v_i^0$ covers all residues modulo $p$. Choosing successively therefore makes $z$ cover all residues modulo $p^s$.

Since

$$
p^L\mid x-B_0,\qquad d_0\mid p^s,\qquad
\gcd(g/d_0,p)=1,
$$

we can choose $z$ satisfying

$$
\frac g{d_0}z
\equiv\frac{x-B_0}{d_0p^{L-s}}\pmod{p^s}.
$$

The right-hand side is an integer. The adjusted sum is then congruent to $x$ modulo $d_0p^L$. The intermediate choices need not preserve every lower congruence: this final congruence corrects them all at once.

Changing the signed terms back to positive terms preserves coverage of all residue classes. We may therefore take

$$
F_0=\{p^a q^b:0\le a<L,\ 0\le b<p\}.
$$

### Completing the residues modulo $d_1$

In either case, choose another $d_1-1$ distinct terms sufficiently far out in the column $b=r\in U$. Arrange that all are divisible by $d_0p^L$ and lie outside $F_0$.

These terms are units modulo $d_1$, so their subset sums cover every residue class modulo $d_1$. Adjoin them to $F_0$ to obtain $F$. The Chinese remainder theorem then gives a complete residue system modulo $dp^L$ in $\operatorname{FS}_0(F)$.

The set $F$ uses no term with $a\ge L$ and $b\in E$. This proves the second fact.

## 5. A gap bound independent of the deleted block

Fix a finite set $F\subset Y$. For

$$
S_n=Y\setminus\bigl(F\cup\{p^a q^b:a<n,\ b\in E\}\bigr),
$$

we seek an approximation error $M$ independent of $n$.

We first use an elementary fact about subset sums. If a list of positive integers satisfies

$$
s_j\le M+\sum_{i<j}s_i,
$$

then every integer $0\le x\le\sum_j s_j$ has a subset sum $y$ satisfying

$$
0\le x-y<M.
$$

For the induction, let $T$ be the sum of the preceding terms. If $x\le T$, use those terms. If $T<x<s_j$, take $y=T$. If $x>T$ and $x\ge s_j$, apply the induction hypothesis to $x-s_j$ and then add $s_j$. For an infinite list, let the truncation length tend to infinity.

Choose $a_*$ larger than every exponent of $p$ occurring in $F$. Given sufficiently large $x$, write the largest term $p^a q^b<x$ with $a\ge a_*$ in column $b\in U$ as $xv_b/p$. Then

$$
1\le v_b<p,
$$

and

$$
\sum_{\substack{a\ge a_*,\ b\in U\\p^a q^b<x}}p^a q^b
=\frac{x\sum_{b\in U}v_b-\sum_{b\in U}p^{a_*}q^b}{p-1}.
$$

If

$$
\sum_{b\in U}v_b\ge p-1
$$

for every sufficiently large $x$, the terms in these columns satisfy the subset sum condition above with a fixed $M$. Enlarge $M$ if necessary to cover the finitely many initial terms. Since all these terms belong to every $S_n$, the required bound follows.

It remains to consider the other case, in which we can choose such an $x$ with

$$
\sum_{b\in U}(v_b-1)<r.
$$

At most $p/8$ indices satisfy $v_b>1+8r/p$, so at least $7p/8-r$ indices satisfy the reverse inequality. For each $1\le j\le\lfloor p/2\rfloor$, two of these indices differ by $j$. Otherwise, this set of indices and its translate by $j$ would be disjoint, giving size at most $(p+j)/2\le3p/4$, contrary to $r=o(p)$. Hence

$$
\|j\log_pq\|\le\log_p(1+8r/p)=:\epsilon.
$$

Here $\|x\|$ denotes the distance from $x$ to the nearest integer. Let $m$ be the nearest integer to $\log_pq$. Since $3\epsilon<1$, induction on $j$ gives

$$
|j(\log_pq-m)|\le\epsilon
\qquad(1\le j\le\lfloor p/2\rfloor).
$$

Consequently,

$$
q=p^m\lambda,\qquad m\ge1,\qquad \lambda\ne1,
\qquad p|\log\lambda|\le24r/p.
$$

The case $m=0$ would contradict $q\ge2$, and $\lambda=1$ would contradict coprimality.

Put

$$
\mu=\frac1p\sum_{b=0}^{p-1}\lambda^b,
\qquad \beta_b=\frac{\lambda^b}{\mu}.
$$

Then

$$
p^a q^b=\mu p^{a+mb}\beta_b,
\qquad \sum_{b=0}^{p-1}\beta_b=p,
\qquad \beta_b=1+O(r/p).
$$

These weights are strictly monotone. In increasing order, their successive differences all lie in $[\delta,2\delta]$, where

$$
0<\delta=O(r/p^2).
$$

We use the following fact about real expansions, proved in the last section.

**Expansion fact.** Let $w_1<\cdots<w_p$ be positive real numbers satisfying

$$
\sum_{i=1}^p w_i=p,\qquad
\delta\le w_{i+1}-w_i\le2\delta,\qquad
0<p\delta\le10^{-3}.
$$

Let $\ell$ be the least positive integer such that $p^\ell\delta\ge10^{-2}$. Prescribe two distinct terms, one to be included and the other to be omitted. Starting from any $x\in[1/p,1]$, we can repeatedly choose

$$
x'=px-\sum_{i\in T}w_i\in[0,p/(p-1)]
$$

so that every step after the first $2\ell^2$ obeys both prescriptions.

Since $r=o(p)$, the weights $\beta_b$ satisfy these hypotheses.

### Replacing the reserved columns by differences

Fix

$$
k_0>a_*+mp.
$$

For $k\ge k_0$, every $\mu p^k\beta_b$ is an original integer term outside $F$.

Let $\ell$ be as above. Since

$$
10^{-2}\le p^\ell\delta<p/100,
$$

we can choose the least $b>r$ for which

$$
z=p^\ell|\beta_b-\beta_r|\ge3r.
$$

Such a $b$ exists because

$$
p^\ell|\beta_{p-1}-\beta_r|
\ge\frac{p-1-r}{100}>3r.
$$

The upper bound on successive differences also gives

$$
3r\le z<3r+p/50<p/3.
$$

Write $J=\{r,b\}$, and denote the smaller of these two weights by $\beta_-$.

For $T>k_0$, form a finite list as follows. At each $k_0\le k<T$, include the ordinary terms

$$
\mu p^k\beta_j\qquad(j\in U\setminus J),
$$

followed by

$$
\mu p^kz.
$$

The latter is the difference of two original integer terms at position $k+\ell$.

Put

$$
\gamma=\frac{z+\sum_{j\in U\setminus J}\beta_j}{p-1},
\qquad v=\min_{j\in U\setminus J}\beta_j.
$$

Since $\beta_j=1+o(1)$,

$$
(p-1)\gamma
=p+z-\sum_{j\in E\cup J}\beta_j>p,
$$

and

$$
(p-1)\gamma\ge(p-r-2)v+3r\ge(p-1)v.
$$

Order the list by increasing $k$, with the ordinary terms in each group also increasing. The preceding groups have total sum

$$
\mu\gamma(p^k-p^{k_0}).
$$

We have $\gamma\ge v$, every ordinary weight is at most $2v$, and

$$
z<\sum_{j\in U\setminus J}\beta_j.
$$

Thus this list satisfies

$$
s_j\le M+\sum_{i<j}s_i,
\qquad M=\lceil\mu\gamma p^{k_0}\rceil.
$$

This $M$ is now fixed, independently of $n$ and $T$. The subset sums of the list therefore approximate every integer in

$$
\left[0,\mu\gamma(p^T-p^{k_0})\right]
$$

from below with error less than $M$.

### Realizing each difference by exchanging original terms

Now fix $n$. Choose $T$ sufficiently large that

$$
T>k_0+n+\ell,
\qquad
\gamma(1-p^{k_0-T})>\frac p{p-1}.
$$

At each position $k_0\le k<T$, first select the smaller term from $J$. Their sum is

$$
R=\mu\beta_-\frac{p^T-p^{k_0}}{p-1}.
$$

For a sufficiently large integer $x$, choose $N$ so that

$$
\frac{x-R}{\mu p^N}\in[1/p,1],
\qquad N-T\ge2\ell^2+\ell.
$$

Apply the expansion fact to this normalized number, continuing down to position $T$. This gives a subset sum $H_x$ of original terms such that

$$
0\le x-R-H_x
\le\mu p^T\frac p{p-1}
<\mu\gamma(p^T-p^{k_0}).
$$

All original terms at these positions belong to $S_n$. Moreover, in the last $\ell$ positions

$$
T,T+1,\ldots,T+\ell-1,
$$

the smaller term from $J$ is selected and the larger is omitted.

Use the finite list above to approximate the integer $x-R-H_x$. Its ordinary terms have not yet been used. Whenever a difference $\mu p^kz$ is selected, replace the smaller term at position $k+\ell$ by the larger one.

If $k+\ell<T$, the smaller term belongs to $R$; otherwise, it belongs to the last $\ell$ positions of $H_x$. Distinct differences use distinct positions, and the ordinary terms avoid $J$. No original term is therefore used twice.

The resulting sum $u\in\operatorname{FS}_0(S_n)$ satisfies

$$
0\le x-u<M.
$$

This proves the third fact. Together with the argument in Section 2, it gives $K(p,q)\le p-1$.

## 6. Proof of the expansion fact

We now prove the fact used in the preceding section. The parameters introduced here are local to this proof. Put

$$
W=\frac p{p-1},\qquad c=10^{-6}.
$$

The definition of $\ell$ and the inequality $p\delta\le10^{-3}$ give

$$
\ell\ge2,\qquad
p^{\ell-1}\delta<10^{-2}\le p^\ell\delta.
$$

Let the prescribed indices be $b_1,b_2$, with $b_1$ to be included and $b_2$ omitted.

### The choices at a single step

For $1\le k<p$, the sums of $k$ distinct weights have successive gaps at most $2\delta$. This follows by moving the indices one at a time from the first $k$ indices to the last $k$.

These sums have average $k$, and their minimum and maximum both lie at distance at least

$$
\frac{k(p-k)\delta}{2}
$$

from $k$. Indeed, the average of the last $p-k$ weights exceeds that of the first $k$ by at least $p\delta/2$; the upper extreme is handled in the same way.

For any $x\in[0,W]$, take

$$
k=\min\{p,\lfloor px\rfloor\},
$$

and choose the largest sum of $k$ weights not exceeding $k$. This gives a step

$$
x'=px-k-\varepsilon,\qquad |\varepsilon|\le2\delta,
$$

with $x'\in[0,W]$. When $k<p$, we even have $0\le x'<1+2\delta$; when $k=p$, choose all weights. This is the step used without additional restrictions.

If $\|x\|\ge c$, then $c\le x\le1-c$, since $W-1<c$. For any

$$
|a|\le\frac{\|x\|}{20}p^2\delta,
$$

we can instead take a step

$$
x'=px-k-a-\varepsilon,
\qquad |\varepsilon|\le6\delta,
$$

including $b_1$, omitting $b_2$, and keeping $0\le x'<1+6\delta<W$.

To see this, put $k=\lfloor px-a\rfloor$. For sufficiently large $p$,

$$
\frac p2\|x\|\le k\le p-\frac p2\|x\|.
$$

Imposing the two prescriptions changes either extreme sum by at most $2(w_p-w_1)$, while

$$
\frac{k(p-k)\delta}{2}-2(w_p-w_1)
>\frac{\|x\|}{20}p^2\delta.
$$

The restricted sums still lie on both sides of $k+a$. After deleting the two prescribed weights, successive weights have gaps at most $6\delta$, so the restricted sums of $k$ weights also have gaps at most $6\delta$. Choose the largest one not exceeding $k+a$.

### Choosing the first step

Start from $x_0=x\in[1/p,1]$. We first choose a valid $x_1$ such that

$$
\|p^{\ell-1}x_1\|\ge100c.
$$

Put $k=\min\{p-1,\lfloor px_0\rfloor\}$, and let $d$ be the largest sum of $k$ weights not exceeding $k$. This first gives

$$
z=px_0-d.
$$

Both extreme sums of $k$ weights lie at distance greater than $p\delta/4$ from $d$, since

$$
\frac{k(p-k)\delta}{2}-2\delta
\ge\frac{p-5}{2}\delta>\frac{p\delta}{4}.
$$

If $z\ge1/2$, replace $d$ by a larger sum of $k$ weights; if $z<1/2$, replace it by a smaller one. Take the first such sum whose distance from $d$ is at least $10^{-3}p^{1-\ell}$. It exists because

$$
10^{-3}p^{1-\ell}\le p\delta/10.
$$

The resulting alternative $z'$ satisfies

$$
10^{-3}\le p^{\ell-1}|z'-z|
<10^{-3}+2p^{\ell-1}\delta<0.021.
$$

The change is towards $1/2$ and has size less than $1/4$, so $z'$ stays in $[0,W]$.

The numbers $p^{\ell-1}z$ and $p^{\ell-1}z'$ cannot both be within $100c$ of an integer. Choose one of $z,z'$ as $x_1$.

### A fixed rule for the remaining steps

For $i\ge1$, if $\|x_i\|<c$, use the unrestricted step and put $a_i=0$.

If $\|x_i\|\ge c$, choose $a_i$ so that

$$
|a_i|\le100c\|x_i\|p^{2-\ell},
$$

$$
\|p^{\ell-1}x_i-p^{\ell-2}a_i\|
\ge10c\|x_i\|,
$$

$$
p^\ell x_i-p^{\ell-1}a_i\equiv\frac12\pmod1,
$$

and use the step with the prescribed inclusion and omission.

Such an $a_i$ exists. As $a_i$ varies over the allowed interval, the number

$$
p^{\ell-1}x_i-p^{\ell-2}a_i
$$

traverses an interval of length $200c\|x_i\|$. After removing the $10c\|x_i\|$ neighborhoods of the integers, an interval of length at least

$$
90c\|x_i\|\ge90c^2
$$

remains. For sufficiently large $p$, it contains a point of $(\mathbb Z+1/2)/p$, giving both required distance conditions. The adjustment also lies in the permitted range, since

$$
100c\|x_i\|p^{2-\ell}
\le\frac{\|x_i\|}{20}p^2\delta.
$$

Every step is therefore valid and can be written as

$$
x_{i+1}=px_i-k_i-a_i-\varepsilon_i,
$$

where $k_i$ is an integer and

$$
|a_i|\le50cp^{2-\ell},\qquad |\varepsilon_i|\le6\delta.
$$

Iterating for $1\le j\le\ell$ and discarding integer terms gives

$$
\begin{aligned}
\left\|x_{i+j}-(p^jx_i-p^{j-1}a_i)\right\|
&\le\sum_{t=1}^{j-1}p^{j-1-t}|a_{i+t}|
  +\sum_{t=0}^{j-1}p^{j-1-t}|\varepsilon_{i+t}|\\
&\le50cp^{2-\ell}\frac{p^{j-1}-1}{p-1}
  +6\delta\frac{p^j-1}{p-1}\\
&<\frac1{10}p^{j-\ell}.
\end{aligned}
$$

Taking $j=\ell$ and $j=\ell-1$, respectively, yields

$$
\|x_i\|\ge c
\quad\Longrightarrow\quad
\|x_{i+\ell}\|\ge\frac14,
$$

$$
\|x_i\|\ge\frac14
\quad\Longrightarrow\quad
\|x_{i+\ell-1}\|\ge c.
$$

The first implication follows from the prescribed half-integer position and an error smaller than $1/10$. The second follows from

$$
10c\|x_i\|\ge\frac{5c}{2},\qquad
\frac1{10p}<\frac c2.
$$

Apply the same error bound with $i=1$ and $j=\ell-1$. We obtain

$$
\|x_\ell-p^{\ell-1}x_1\|
\le p^{\ell-2}|a_1|+\frac1{10p}<51c.
$$

The first-step choice therefore ensures

$$
\|x_\ell\|>49c,\qquad \|x_{2\ell}\|\ge\frac14.
$$

From any index with $\|x_i\|\ge1/4$, the two implications allow advances of $\ell$ and $2\ell-1$ steps that retain the same lower bound. Consequently,

$$
\|x_{2\ell+a\ell+b(2\ell-1)}\|\ge\frac14
\qquad(a,b\ge0).
$$

As $0\le b<\ell$, the integers $2\ell+b(2\ell-1)$ cover every residue class modulo $\ell$, and all are at most

$$
2\ell+(\ell-1)(2\ell-1)\le2\ell^2.
$$

Thus $\|x_i\|\ge1/4$ for every $i\ge2\ell^2$. Every subsequent step obeys the prescribed inclusion and omission, proving the expansion fact.

This completes the proof of the uniform bound and its sharpness.

## Bounded gaps in the first exponent

Ding, Liu and Xu [7] show that, for an infinite set $A\subseteq\mathbb N_0$, there exists a finite set $B$ such that $\{p^a q^b:a\in A,\ b\in B\}$ is complete if and only if $0\in A$ and $A$ has bounded gaps. This suggests a sharp analogue of the bound proved here: if $A$ contains $0$ and has gaps at most $H$, is

$$
\{p^a q^b:a\in A,\ 0\le b\le p^H-1\}
$$

complete whenever $p^H$ is sufficiently large?

For $A=H\mathbb N_0$, this follows from our theorem by replacing the base $p$ with $p^H$. The cutoff $p^H-1$ could not be lowered uniformly: take $A=H\mathbb N_0$ and $q=p^H+1$, and apply the argument in Section 1 with base $p^H\ge3$. For an arbitrary such $A$, an additional argument is needed, since the expansion step above uses the availability of all sufficiently large $p$-exponents.

## References

1. B. J. Birch, “Note on a problem of Erdős,” *Proceedings of the Cambridge Philosophical Society* **55** (1959), 370–373. [DOI: 10.1017/S0305004100034150](https://doi.org/10.1017/S0305004100034150).

2. N. Hegyvári, “On the completeness of an exponential type sequence,” *Acta Mathematica Hungarica* **86** (2000), 127–135. [DOI: 10.1023/A:1006799619623](https://doi.org/10.1023/A:1006799619623).

3. J.-H. Fang, “A note on the completeness of an exponential type sequence,” *Chinese Annals of Mathematics, Series B* **32** (2011), 527–532. [DOI: 10.1007/s11401-011-0660-5](https://doi.org/10.1007/s11401-011-0660-5).

4. V. Bergelson and D. Simmons, “New examples of complete sets, with connections to a Diophantine theorem of Furstenberg,” *Acta Arithmetica* **177** (2017), 101–131. [DOI: 10.4064/aa8221-10-2016](https://doi.org/10.4064/aa8221-10-2016).

5. J.-H. Fang and Y.-G. Chen, “A quantitative form of the Erdős–Birch theorem,” *Acta Arithmetica* **178** (2017), 301–311. [DOI: 10.4064/aa8434-10-2016](https://doi.org/10.4064/aa8434-10-2016).

6. Z. Song and S. Yue, “A $2p-3$ upper bound for a bounded-exponent refinement of Erdős Problem 246,” preprint (2026). [DOI: 10.2139/ssrn.7406579](https://doi.org/10.2139/ssrn.7406579).

7. Y. Ding, H. Liu and Z. Xu, “On the Birch–Erdős theorem with restricted exponents,” preprint. [ResearchGate](https://www.researchgate.net/publication/417086132_On_the_Birch-Erdos_theorem_with_restricted_exponents).
