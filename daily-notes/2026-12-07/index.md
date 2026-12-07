
Recall the idea from algebraic geometry to view a ring as functions on space.

Points on the space can be thought as maps to algebraically closed fields. In other words algebraically closed fields are modeled as points.

Thus, elements of the ring are global functions, and points/map to alg closed fields are evaluation.


Now for ring of functions that arise in analysis, are natually endowed with a submultiplicative norm. (which induces a topology on the space of functions, that is compatible with ring structure)

ex) Endomorphism ring of banach space has operator norm. space of  l^2/l^inf sequences has l^2/l^inf norm. Holomorphic functions on closed disc (both complex number or p-adic complex number) has sup norm.

And these topological data is what allows one to do functional analysis.

Naturally, models for analytic geometry (seminormed rings and Huber rings) contains these rings.

points on the space are now some alg closed banach fields. For fields, not every submultiplicative norm defines a top field; the inverse map may not be continous. Thus for fields it is mor natural to talk about multiplicative norms, or valuation.

This is why points of a normed ring (valuation in case of Huber's theory) require multiplicativeness.

Summary : ring = space of global functions. seminorm on the ring globally measures size of a function.

valuation on a ring = locally measures size of a function (at a point)

continous valuation : ensures compatibility between the too. it is natural to require f_n(x)->f(x) when f_n->f.



Interlude on C vs C_p

for complex numbers, functions on the open unit disc : polynomials<global power series/analytic=locally analytic=C^1<continous

The middle 3 are holomorphic functions, and because local=global in this case, sheaf of functions on open disc behaves well

However, for C_p, due to the disconnected nature of p adic numbers, functions on the clopen unit disc looks like

polynomials < global an < locally analytic < C_inf < continous all are different.

an example of one between 2,3 is locally constant functions. Thus the usual presheaf of analytic functions on top space O_Cp is not a sheaf. (However loc an functions and smooth functions do form a sheaf. This is an area of interest when studying p adic lie groups, smooth/la reps etc.

If we choose to study global analytic functions where the ring has nice algebraic properties, and has nice analogies with algebraic geometry, we should massage the topology a bit. (G-top by Tate, adic spectrum by Huber, and Berkobich spectrum)


