---
permalink: /blog/finite-group-irreps-characters-orthogonality/
title: "Finite Groups: Irreps, Characters, and Orthogonality Cheat Sheet"
excerpt: "The main identities for complex finite-group representations: dimensions, character tables, orthogonality, multiplicities, basis functions, projectors, and tensor products."
author_profile: true
---

# Finite Groups: Irreps, Characters, and Orthogonality Cheat Sheet

This is a working sheet for the equations one repeatedly needs when decomposing a representation or checking a character table. **Convention:** $G$ is finite, all representations are finite-dimensional over $\mathbb C$, and one representative of each inequivalent irreducible representation (irrep) is labeled by $\alpha$. Over $\mathbb C$, averaging an inner product makes every representation unitary, and every representation decomposes into irreps.

Let $n$ be the number of elements of $G$. Write $D^{(\alpha)}(g)$ for the $d_\alpha\times d_\alpha$ matrix of irrep $\alpha$, and $\chi_\alpha(g)=\operatorname{tr}D^{(\alpha)}(g)$. Let $C_j$ be a conjugacy class with representative $g_j$ and size $c_j$. Every sum over $\alpha$ below includes each inequivalent irrep once.

## 1. Character identities

Traces do not change under similarity, so characters are constant on conjugacy classes. Unitarity and the rules for traces give

<div class="math-display">
$$
\begin{aligned}
\chi_\alpha(e)&=d_\alpha,
&\chi_\alpha(hgh^{-1})&=\chi_\alpha(g),
&\chi_\alpha(g^{-1})&=\overline{\chi_\alpha(g)},\\
\chi_{V\oplus W}(g)&=\chi_V(g)+\chi_W(g),
&\chi_{V\otimes W}(g)&=\chi_V(g)\chi_W(g),
&\chi_{V^*}(g)&=\overline{\chi_V(g)}.
\end{aligned}
$$
</div>

In particular, $\lvert\chi_\alpha(g)\rvert\leq d_\alpha$: the eigenvalues of a finite-order unitary matrix lie on the unit circle. The last identity says that the character of the dual representation $V^*$ is the complex conjugate of the original character.

## 2. The source of orthogonality: Schur's lemma

For irreps $\alpha,\beta$ and a linear map $X:V_\beta\to V_\alpha$, average it over the group:

<div class="math-display">
$$
\mathcal A(X)=\frac1n\sum_{g\in G}
D^{(\alpha)}(g)X D^{(\beta)}(g)^{-1}
=\begin{cases}
(\operatorname{tr}X/d_\alpha)I_{d_\alpha},&\alpha=\beta,\\
0,&\alpha\ne\beta.
\end{cases}
$$
</div>

The average intertwines the two group actions. Schur's lemma therefore makes it zero between inequivalent irreps and a scalar identity within one irrep; taking its trace fixes that scalar. Choosing $X$ to have just one nonzero entry yields **matrix-element orthogonality** in unitary bases:

<div class="math-display">
$$
\frac1n\sum_{g\in G}
D^{(\alpha)}(g)_{ij}
\overline{D^{(\beta)}(g)_{k\ell}}
=\frac{\delta_{\alpha\beta}\delta_{ik}\delta_{j\ell}}{d_\alpha}.
$$
</div>

Summing the diagonal entries gives the character identities below. Matrix-element orthogonality is stronger: it resolves individual rows and columns of the representation matrices, not only their traces.

## 3. Row and column orthogonality of the character table

A class function has the same value on every element of a conjugacy class. For two such functions, define $\langle f,h\rangle_G=n^{-1}\sum_{g\in G}\overline{f(g)}h(g)$. Taking traces in the preceding identity gives **row orthogonality**:

<div class="math-display">
$$
\langle\chi_\alpha,\chi_\beta\rangle_G
=\frac1n\sum_{g\in G}\overline{\chi_\alpha(g)}\chi_\beta(g)
=\frac1n\sum_j c_j\overline{\chi_\alpha(g_j)}\chi_\beta(g_j)
=\delta_{\alpha\beta}.
$$
</div>

The class-size factor $c_j$ matters: a character table has one column per *class*, but the inner product sums over *elements*. Since $\overline{\chi_\alpha(g)}=\chi_\alpha(g^{-1})$, the inverse-character version of this formula is identical. Row orthogonality makes the irreducible characters independent. They also span all class functions (the character completeness theorem). A class function has one freely chosen value per conjugacy class, so the number of irreps equals the number of classes.

Thus the weighted character table $U_{\alpha j}=\sqrt{c_j/n}\,\chi_\alpha(g_j)$ is square and unitary. Its column orthogonality is

<div class="math-display">
$$
\sum_\alpha\overline{\chi_\alpha(g_j)}\chi_\alpha(g_k)
=\frac{n}{c_j}\,\delta_{jk}
=|C_G(g_j)|\,\delta_{jk},
$$
</div>

where $C_G(g_j)=\{x\in G:xg_j=g_jx\}$ is the centralizer. Equivalently, the sum is zero for elements in different conjugacy classes and equals the centralizer size for elements in the same class. Rows distinguish irreps; columns distinguish conjugacy classes.

## 4. Dimensions, the regular representation, and multiplicities

The regular representation acts on basis vectors labeled by group elements. A nonidentity element permutes that basis with no fixed *basis vector*, whereas the identity fixes all $n$ basis vectors. Hence $\chi_{\rm reg}(e)=n$ and $\chi_{\rm reg}(g)=0$ for $g\ne e$. Row orthogonality then gives the multiplicity of irrep $\alpha$ in the regular representation as $d_\alpha$:

<div class="math-display">
$$
\mathbb C[G]\cong\bigoplus_\alpha d_\alpha V_\alpha,
\qquad
\sum_\alpha d_\alpha^2=n,
\qquad
\sum_\alpha d_\alpha\chi_\alpha(g)=n\delta_{g,e}.
$$
</div>

For any representation $V\cong\bigoplus_\alpha m_\alpha V_\alpha$, characters add, and row orthogonality extracts each nonnegative integer multiplicity:

<div class="math-display">
$$
m_\alpha=\langle\chi_\alpha,\chi_V\rangle_G
=\frac1n\sum_j c_j\overline{\chi_\alpha(g_j)}\chi_V(g_j),
\qquad
\dim V=\sum_\alpha m_\alpha d_\alpha.
$$
</div>

Useful checks follow immediately: $V$ is irreducible exactly when $\langle\chi_V,\chi_V\rangle_G=1$, and two complex representations are isomorphic exactly when their characters agree. If $V$ and $W$ contain $m_\alpha(V)$ and $m_\alpha(W)$ copies of irrep $\alpha$, respectively, their character inner product counts the shared irreps:

<div class="math-display">
$$
\langle\chi_V,\chi_W\rangle_G
=\sum_\alpha m_\alpha(V)m_\alpha(W).
$$
</div>

## 5. Projectors that extract symmetry sectors

If $D(g)$ is the representation acting on your space, group averaging projects onto the invariant (trivial-irrep) subspace:

<div class="math-display">
$$
P_{\rm inv}=\frac1n\sum_{g\in G}D(g),
\qquad
\dim V^G=\operatorname{tr}P_{\rm inv}
=\frac1n\sum_{g\in G}\chi_V(g).
$$
</div>

For an irrep, the character sum is therefore $\sum_g\chi_\alpha(g)=n$ for the trivial irrep and $0$ for every other irrep.

To keep **all copies** of a chosen irrep $\alpha$, use its character projector:

<div class="math-display">
$$
P_\alpha=\frac{d_\alpha}{n}
\sum_{g\in G}\overline{\chi_\alpha(g)}D(g),
\qquad
P_\alpha P_\beta=\delta_{\alpha\beta}P_\alpha,
\qquad
\sum_\alpha P_\alpha=I.
$$
</div>

Why does the coefficient work? On an irreducible block $V_\beta$, the sum commutes with every $D^{(\beta)}(h)$, so it is a scalar by Schur's lemma. Its trace is $d_\alpha\langle\chi_\alpha,\chi_\beta\rangle_G=d_\alpha\delta_{\alpha\beta}$, making the scalar $1$ for $\beta=\alpha$ and $0$ otherwise. Thus $\operatorname{rank}P_\alpha=m_\alpha d_\alpha$. It selects an entire *isotypic sector*, not one particular copy when $m_\alpha>1$.

## 6. Basis functions and symmetry-adapted combinations

Suppose $G$ acts on functions by $(D(g)f)(x)=f(g^{-1}x)$. Functions $f_1,\ldots,f_{d_\alpha}$ form a **basis for irrep $\alpha$** when their span is preserved by every group operation and, in a suitable basis,

<div class="math-display">
$$
D(g)f_j=\sum_{i=1}^{d_\alpha}f_iD^{(\alpha)}(g)_{ij}.
$$
</div>

For $d_\alpha=1$, the rule is $D(g)f=\chi_\alpha(g)f$: the function keeps its form and can acquire a sign or phase. For $d_\alpha>1$, a group operation generally sends each $f_i$ into a linear combination of the other basis functions. For example, the character-table entry $(x,y)$ labels the two-dimensional space spanned by $x$ and $y$: rotations mix these two functions. Different bases for that space give equivalent matrices.

**Obtaining basis vectors from $P_\alpha$.** Start with a finite basis $b_1,\ldots,b_N$ closed under $G$, such as orbitals on symmetry-related sites or coordinate polynomials. Represent each $D(g)$ on this basis, compute its character, and use Section 4 to find $m_\alpha$. Form the matrix $P_\alpha$ from Section 5. To find a function in the $\alpha$ sector, write its unknown coefficients and the action of the projector on the original basis:

<div class="math-display">
$$
\phi(x)=\sum_{j=1}^{N}c_j b_j(x),\qquad
\hat P_\alpha b_j(x)=\sum_{i=1}^{N}(P_\alpha)_{ij}b_i(x).
$$
</div>

The projector leaves exactly the functions in its image unchanged. Substitute these expansions into $\hat P_\alpha\phi=\phi$ and match the coefficients of the linearly independent $b_i$:

<div class="math-display">
$$
\begin{aligned}
\hat P_\alpha\phi(x)
&=\sum_{i=1}^{N}\left[\sum_{j=1}^{N}(P_\alpha)_{ij}c_j\right]b_i(x),\\
\hat P_\alpha\phi=\phi
&\Longleftrightarrow \sum_{j=1}^{N}(P_\alpha)_{ij}c_j=c_i\\
&\Longleftrightarrow P_\alpha\mathbf c=\mathbf c.
\end{aligned}
$$
</div>

Thus the coefficients we seek are precisely the eigenvectors of $P_\alpha$ with eigenvalue $1$. In a basis orthonormal for a $G$-invariant inner product, $P_\alpha^\dagger=P_\alpha$ and $P_\alpha^2=P_\alpha$. Diagonalize it in the convention

<div class="math-display">
$$
P_\alpha=U\Lambda U^\dagger,\qquad
U=(u_1,\ldots,u_N),\qquad
\Lambda=\operatorname{diag}(\lambda_1,\ldots,\lambda_N),
\quad \lambda_a\in\{0,1\}.
$$
</div>

Select the columns $u_a$ of $U$ for which $\lambda_a=1$. Every column of a unitary $U$ is nonzero; the eigenvalues decide which to keep. There are $r=\operatorname{rank}P_\alpha=m_\alpha d_\alpha$ selected columns, and substituting each one for $\mathbf c$ gives

<div class="math-display">
$$
\phi_a(x)=\sum_{j=1}^{N}(u_a)_j b_j(x).
$$
</div>

If a numerical diagonalization is used, select eigenvalues close to $1$.

For the orthonormal three-function permutation basis $(f_1,f_2,f_3)$ in Section 8, $P_{\rm std}=I-P_{\rm triv}$ has matrix

<div class="math-display">
$$
P_{\rm std}=I-P_{\rm triv}=\frac13\begin{pmatrix}
2&-1&-1\\-1&2&-1\\-1&-1&2
\end{pmatrix}.
$$
</div>

Its eigenvectors $(2,-1,-1)^{\mathsf T}/\sqrt6$ and $(0,1,-1)^{\mathsf T}/\sqrt2$ have eigenvalue $1$, while $(1,1,1)^{\mathsf T}/\sqrt3$ has eigenvalue $0$. Keep the first two: they give the basis functions $(2f_1-f_2-f_3)/\sqrt6$ and $(f_2-f_3)/\sqrt2$ for the standard sector. For $d_\alpha>1$, the eigenvectors need not realize a particular convention for the irrep matrices; the operators below can select it.

If the matrices $D^{(\alpha)}(g)$ are known, **matrix-unit operators** construct individual basis functions:

<div class="math-display">
$$
\begin{aligned}
E_{ij}^{(\alpha)}
&=\frac{d_\alpha}{n}\sum_{g\in G}
\overline{D^{(\alpha)}(g)_{ij}}D(g),\\
E_{ij}^{(\alpha)}E_{k\ell}^{(\beta)}
&=\delta_{\alpha\beta}\delta_{jk}E_{i\ell}^{(\alpha)}.
\end{aligned}
$$
</div>

Matrix-element orthogonality makes $E_{ij}^{(\alpha)}f_k=\delta_{jk}f_i$ on each copy of irrep $\alpha$, and $\sum_i E_{ii}^{(\alpha)}=P_\alpha$. The diagonal $E_{ii}$ are projectors; an off-diagonal $E_{ij}$ maps basis function $f_j$ to $f_i$ within each copy. Apply these to trial functions, discard zero or dependent results, and orthogonalize independent copies with a $G$-invariant inner product to obtain a symmetry-adapted basis.

For the two-element group $G=\{e,s\}$ acting by reflection, $D(s)f(x)=f(-x)$, the construction is simply

<div class="math-display">
$$
\begin{aligned}
P_\pm&=\tfrac12(I\pm D(s)),\\
f_\pm(x)&=(P_\pm f)(x)=\tfrac12\bigl[f(x)\pm f(-x)\bigr].
\end{aligned}
$$
</div>

These are the even and odd parts of $f$. With a reflection-invariant inner product they are orthogonal, since $P_+P_-=0$ and $P_\pm^\dagger=P_\pm$.

For a physical character-table example, take the point group $C_{3v}$ with the threefold axis along $z$ and one mirror plane the $xz$ plane. Its six operations form the classes $e,2C_3,3\sigma_v$. It is abstractly the same group as $S_3$ in Section 8, now acting on spatial functions. Coordinate and rotation components transform as follows:

| Irrep | Characters on $(e,2C_3,3\sigma_v)$ | Example basis functions |
|:--|:--:|:--|
| $A_1$ | $(1,1,1)$ | $z$, $x^2+y^2$, $z^2$ |
| $A_2$ | $(1,1,-1)$ | $R_z$ |
| $E$ | $(2,-1,0)$ | $(x,y)$, $(xz,yz)$, $(x^2-y^2,2xy)$ |

For example, the vector space spanned by $(x,y,z)$ has character $(3,0,1)$: a $C_3$ rotation has trace $-1$ in the $xy$ plane and $+1$ along $z$, while a vertical mirror has eigenvalues $(1,-1,1)$. The class-weighted formula in Section 4 gives

<div class="math-display">
$$
m_{A_1}=\frac{3+3}{6}=1,\qquad
m_{A_2}=\frac{3-3}{6}=0,\qquad
m_E=\frac{2(3)}{6}=1.
$$
</div>

Thus $(x,y,z)$ splits into $z$ of type $A_1$ and the two-dimensional $E$ basis $(x,y)$. The rotation $R_z$ changes sign under a mirror because it is an axial vector component, giving $A_2$.

The coordinate entries also classify electric-dipole operators, while the quadratic entries classify components of a symmetric polarizability tensor. A matrix element between states in irreps $\alpha$ and $\beta$ can be nonzero only when the operator's irrep $\gamma$ satisfies

<div class="math-display">
$$
\mathbf 1\subset V_\beta^*\otimes V_\gamma\otimes V_\alpha.
$$
</div>

This follows by averaging the integrand over $G$: only its invariant component survives. If an operator $H$ respects the symmetry, $[H,D(g)]=0$ for every $g$, then $P_\alpha H P_\beta=0$ for $\alpha\ne\beta$. In a symmetry-adapted basis, $H$ splits into blocks $\bigoplus_\alpha(h_\alpha\otimes I_{d_\alpha})$; $h_\alpha$ can still mix different copies of the same irrep.

## 7. Combining representations

A product state pairs one state from $V_\alpha$ with one from $V_\beta$, written $v\otimes w$. Each group element acts on both states, so the product's character is the product of their characters. To count how many copies of irrep $\gamma$ occur, use the class-weighted inner product from Section 4:

<div class="math-display">
$$
\begin{aligned}
\chi_{\alpha\otimes\beta}(g)
&=\chi_\alpha(g)\chi_\beta(g),\\
m_\gamma(V_\alpha\otimes V_\beta)
&=\langle\chi_\gamma,\chi_{\alpha\otimes\beta}\rangle_G.
\end{aligned}
$$
</div>

For two copies of the **same** space, exchanging the factors sends $v\otimes w$ to $w\otimes v$. Taking half the sum or difference gives its symmetric or antisymmetric part. Their characters obey

<div class="math-display">
$$
\begin{aligned}
\chi_{\rm sym}(g)&=\tfrac12[\chi_V(g)^2+\chi_V(g^2)],\\
\chi_{\rm anti}(g)&=\tfrac12[\chi_V(g)^2-\chi_V(g^2)].
\end{aligned}
$$
</div>

Why does $g^2$ appear? If $D(g)$ has eigenvalues $\lambda_i$, the action on all pairs has trace $(\sum_i\lambda_i)^2=\chi_V(g)^2$. After exchanging the pair, only equal-index pairs contribute to the trace, giving $\sum_i\lambda_i^2=\chi_V(g^2)$. Taking half the sum or difference gives the two formulas.

## 8. Worked check: $S_3$

The six permutations of three objects form three conjugacy classes. The trivial, sign, and standard representations give this character table:

| Class representative | $e$ | $(12)$ | $(123)$ |
|:--|--:|--:|--:|
| Class size $c_j$ | $1$ | $3$ | $2$ |
| Trivial, $d=1$ | $1$ | $1$ | $1$ |
| Sign, $d=1$ | $1$ | $-1$ | $1$ |
| Standard, $d=2$ | $2$ | $0$ | $-1$ |

The three-dimensional permutation representation has character $(3,1,0)$: its trace counts fixed objects. Subtracting the constant invariant vector gives the standard character $(2,0,-1)$. If $f_1,f_2,f_3$ are basis functions permuted by $S_3$, the character projectors make this decomposition concrete:

<div class="math-display">
$$
P_{\rm triv}f_1=\frac{f_1+f_2+f_3}{3},\qquad
P_{\rm std}f_1=\frac{2f_1-f_2-f_3}{3},\qquad
P_{\rm sign}f_1=0.
$$
</div>

The first function is symmetric; the second lies in the two-dimensional sum-zero standard sector, where $f_2-f_3$ supplies another independent basis function. The character-table checks are then quick:

<div class="math-display">
$$
1^2+1^2+2^2=6,
\qquad
\frac{1(2)^2+3(0)^2+2(-1)^2}{6}=1,
\qquad
\frac{1(2)+3(0)+2(-1)}{6}=0.
$$
</div>

These are the dimension sum, the standard row's norm, and its inner product with the trivial row. Column orthogonality gives $1^2+(-1)^2+0^2=2=6/3$ for the transposition column. Finally, the pointwise square $(2,0,-1)^2=(4,0,1)$ equals the sum of the three rows, so $V_{\rm std}\otimes V_{\rm std}\cong V_{\rm triv}\oplus V_{\rm sign}\oplus V_{\rm std}$.

For an abelian group every irrep is one-dimensional. For $G=\mathbb Z_m$, the characters $\chi_k(\ell)=e^{2\pi i k\ell/m}$ turn row orthogonality into the discrete Fourier identity $m^{-1}\sum_{\ell=0}^{m-1}e^{2\pi i(k-k')\ell/m}=\delta_{kk'}$.

## References

- [Pavel Etingof, *Introduction to Representation Theory*, Chapter 3, MIT OpenCourseWare](https://ocw.mit.edu/courses/18-712-introduction-to-representation-theory-fall-2010/resources/mit18_712f10_ch3/).
- [MIT 6.734J, *Applications of Group Theory to the Physics of Solids*, Chapter 4: Basis Functions](https://web.mit.edu/course/6/6.734j/www/group-full02.pdf).
- [MIT 5.03, *Character Tables*, including $C_{3v}$ basis functions](https://web.mit.edu/5.03/www/readings/character_tables/out.pdf).
- [Katherine Christianson, *Representation Theory Notes*, Columbia University](https://www.math.columbia.edu/~khovanov/finite2016/RepTheoryFinite2.pdf).
