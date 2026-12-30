Graph Theory
============

Graphs in the context of discrete mathematics do not mean plots of functions. Instead, they are the mathematical modelling of networks, i.e. dots connected together with curves (often straight lines). Such structures are ubiquitous in computer science, as for example it can model a network of routers, a social network of friendships, a dependency network between tasks, a map consising of cities and roads, and so on and so forth. A large portion of computer science works on data in the form of graphs, manipulating them into useful outputs.

As much as graphs can be easily visualized by drawings, aligining to the usual expectations of CS1231S, it will be the most rewarding to reason as rigorously and precisely as possible when studying graph theory. We remind the readers once again that we shall try our best not to infer results just because "we can see it". Every step of the proof should be justified with an existing definition or theorem.

This page serves as an introduction to graph theory by providing all the definitions of the basic terminologies in the field. Do note that graph-theoretic terminologies vary from texts to texts, and some definitions are commonly stated in more than one equivalent way.

Undirected Graph
________________

.. admonition:: Definition: Undirected Graph

    An undirected graph $G$ is defined to be a pair $(V, E)$ where $V$ is a finite nonempty set known as the vertex (plural vertices) set of $G$, and $E$ is a finite multi-subset of the set of $1$- and $2$-combinations of $V$ known as the edge set of $G$.

    For any vertices $u, v\in V$, if $e = \{u, v\}$, we say that $u$ and $v$ are endpoints of $e$, and $e$ is said to connect $u$ and $v$.

For example, let $G = (V, E)$ be an undirected graph, where

.. math::
    V &:= \{v_1, v_2, v_3, v_4, v_5, v_6, v_7\} \\
    E &:= \{e_1, e_2, e_3, e_4, e_5, e_6\} \\
    e_1 &:= \{v_1, v_4\} \\
    e_2 := e_3 &:= \{v_2, v_3\}, \{v_2, v_3\} \\
    e_4 &:= \{v_3, v_4\} \\
    e_5 &:= \{v_4\} \\
    e_6 &:= \{v_6, v_7\}

When one draws an undirected graph to visualize it, one typically draws dots connected together with curves. Every dot represents a vertex, and there is a curve connecting two dots $u$ and $v$ each time $\{u, v\}$ appears to be an edge. As such, the following is one possible drawing of $G$ as defined above, replicated from CS1231S slides.

.. figure:: images/undirected.png
   :width: 300

In the drawing above, you will also find dots and curves labelled by the vertices and edges they are representing, respectively. Moreover, three new terminologies are introduced as follows. In an undirected graph, edges appearing more than once are known as parallel edges. A loop is an edge with exactly one endpoint. An isolated vertex is a vertex that is not an endpoint of any edge.

It is important to realize that drawing an undirected graph is not the same as defining it. While drawing often helps with visualization, to define an undirected graph, one only has to specify the vertex and edge sets. Moreover, in graph theory, one cares about adjacency more than geometry. As such, it does not matter on a drawing the precise location of the dots, the length of the curves etc. It only matters which dot is adjacent to which other dots via the curves. The same graph can be drawn in infinitely many ways.

To slightly simplify notations, for any vertices $u$ and $v$ we may write $uv$ or $vu$ instead of $\{u, v\}$. We may also use $V(G)$ and $E(G)$ to denote the vertex and edge set of $G$, respectively.

.. admonition:: Definition: Adjacency and Incidence

    In an undirected graph $G$, we make the following definitions.

    * Two vertices $u$ and $v$ are said to be adjacent if and only if $uv\in E(G)$.
    * Two edges $e$ and $f$ are said to be adjacent if and only if $e\cap f\neq\emptyset$.
    * An edge $e$ is said to be incident on a vertex $v$, if and only if $v\in e$.

In the example undirected graph above, note that $e_1$, $e_4$ and $e_5$ are incident on $v_4$. The vertices $v_1$, $v_3$ and $v_4$ are adjacent to $v_4$. The edges $e_3$ and $e_4$ are adjacent to $e_2$.

Unless specified otherwise, whenever we speak of an undirected graph, we will also always assume that it is simple.

.. admonition:: Definition: Simple Undirected Graph

    An undirected graph $G = (V, E)$ is simple if and only if it does not have any parallel edges or loop. In other words, the edge set $E$ is not a multiset and does not contain singletons. For any vertices $u$ and $v$, the edge $uv$ appears at most once in $E$.

    Denoting $\binom{S}{2}$ as the set of all $2$-combinations of a set $S$, we can also say that $E\subseteq\binom{V}{2}$.

Based on this definition, the example undirected graph above is non-simple.

Special Undirected Graphs
^^^^^^^^^^^^^^^^^^^^^^^^^

.. admonition:: Definition: Complete Graph

    A complete graph on $n$ vertices, which we will denote $K_n$, is an undirected graph of the form $(V, \binom{V}{2})$ where $| V | = n$. In other words, any vertices $u$ and $v$ with $u\neq v$ are adjacent in $K_n$.
 
Intuitively, in complete graphs, every possible edge that could appear (among simple undirected graphs) appears. For example, figure below is a drawing of $K_7$, with the dots labelled by the vertices they are representing.

.. figure:: images/complete.png
   :width: 300

.. admonition:: Definition: Bipartite Graph

    A bipartite graph is an undirected graph $G = (V, E)$ where there exists a partition $\{L, R\}$ of $V$ such that every edge has one endpoint in $L$ and another in $R$, i.e.
    
    .. math::
        E\subseteq\{uv : u\in L\wedge v\in R\}
    
    Such a partition is known as a bipartition of $G$, the sets $L$ and $R$ are known as partite sets of $G$, and we may also abuse notation by writing $V := L\sqcup R$.

Intuitively, bipartite graphs are graphs whose vertices can be split into two teams such that there are no "friendly fire", i.e. no edge connects two vertices from the same team.

.. figure:: images/bipartite.png
    :width: 300

The letters $L$ and $R$ stand for left and right, respectively. Indeed, as shown in the figure above, a common way to draw a bipartite graph is to draw the two sets of a bipartition in opposite sides.

.. admonition:: Definition: Complete Bipartite Graph

    A complete bipartite graph with $m$ vertices in one partite set and $n$ vertices in the other, which we will denote as $K_{m, n}$, is a bipartite graph of the form $(L\sqcup R, E)$ where $| L | = m$ and $| R | = n$ such that

    .. math::
        E := \{uv : u\in L\wedge v\in R\}

    In other words, any vertex $u$ and $v$ with $u\in L$ and $v\in R$ are adjacent in $K_{m, n}$.

Intuitively, complete bipartite graphs are "the complete graphs for bipartite graphs". Every edge that could possibly appear (among bipartite graphs with $m$ vertices in one partite set and $n$ vertices in the other) appears. Figure below is a drawing of $K_{3, 3}$.

.. figure:: images/complete_bipartite.png
    :width: 300

Neighborhood and Degree
^^^^^^^^^^^^^^^^^^^^^^^

.. admonition:: Definition: Neighborhood and Degree

    Let $G = (V, E)$ be an (simple) undirected graph. The neighborhood of a vertex $v\in V$ is defined as

    .. math::
        N_G (v) := \{u\in V : uv\in E\}

    The degree $d_G (v)$ of a vertex $v\in V$ is defined as the number of edges incident to $v$. Equivalently, we have

    .. math::
        d_G (v) := | N_G (v) |

    If $G$ is non-simple, we dictate that every self-loop $vv$ contributes $2$ to $d_G (v)$.

    The total degree of $G$ is defined to be $\sum_{v\in V} d_G (v)$.

    When the underlying undirected graph is clear from context, we may instead write $N(v)$ and $d(v)$.

Suppose that we have $n$ people in a room and we observe that every person shakes hands with some (possibly zero) other people in the room. After the handshaking session, ask every person individually for the number of handshakings they have performed. The sum of the $n$ numbers obtained this way is always twice the number of handshakes we have observed, illustrating the handshaking lemma as we will state below.

.. admonition:: Theorem: Handshaking Lemma

    The total degree of any undirected graph $G$ is exactly $2\cdot | E(G) | $.

This can be proven via a contribution-to-sum argument, which is a form of combinatorial argument. Consider the problem of counting the number of edge-vertex incidencies in an undirected graph. The definition of the total degree serves as one way of solving the counting problem via grouping the incidencies based on which vertex is involved in the incidence, followed by an application of the addition principle.

Another way to solve the same counting problem is to instead group the incidencies based on which edge is involved in the incidence. Now, we see that every edge is involved in exactly two incidences. It then follows that $2\cdot | E(G) | $ precisely the number of edge-vertex incidencies, finishing the proof.

.. figure:: images/handshaking.png
    :width: 150

Figure above replicated from `a video by Zach's Math Zone <https://www.youtube.com/watch?v=ktVQrErFws8>`_ illustrates a drawing of an undirected graph in which every vertex is labelled with its degree. We can verify that the handshaking lemma holds by noting that there are $5$ edges, and indeed the total degree is $1 + 2 + 3 + 3 + 1 = 10$.

One immediate corollary from the handshaking lemma is that the total degree of any undirected graph is even. In the figure above, indeed $10$ is even.

Another not-so-obvious corollary is that in any undirected graph $G = (V, E)$, there will always be an even number of vertices with an odd degree. Indeed, the total degree can be written As

.. math::
    \sum_{v\in V} d(v) = \sum_{v\in V : d(v)\text{ is odd}} d(v) + \sum_{v\in V : d(v)\text{ is even}} d(v)

The second term of the right hand side is even, since it is a sum of even addends. By the handshaking lemma, we know that the left hand side is even. It then follows that the first term of the right hand side is even. For a sum of odd addends to be even, there must be an even number of odd addends, i.e. an even number of odd-degree vertices.

Subgraph
^^^^^^^^

.. note::

    As of AY25/26 S1, the CS1231S syllabus only covers subgraphs. I find it incomplete to leave out the notion of induced subgraphs and hence they are included here.

Just like sets have subsets, one can define a natural notion of hierarchy between graphs.

.. admonition:: Definition: Subgraph

    An undirected graph $G = (V, E)$ contains an undirected graph $H = (V', E')$ as a subgraph, denoted $H\subseteq G$, if and only if we have $V'\subseteq V$ and $E'\subseteq E\cap\binom{V'}{2}$. We also say that $H$ is a subgraph of $G$.

    If $H\neq G$, then $H$ is known as a proper subgraph of $G$, denoted $H\subset G$.

For example, any $3$-vertex undirected graph is a (proper) subgraph of $K_3$ (on the same $3$ vertices).

.. admonition:: Definition: Induced Subgraph

    The induced subgraph $G[S]$ of an undirected graph $G = (V, E)$ with respect to some vertex set $S\subseteq V$ is the undirected graph $H = (V', E')$ with $V' := S$ and $E' := \{uv\in E(G) : u, v\in S\}$.

It follows as a corollary that for any undirected graph $G$ and any $S\subseteq V(G)$, we have $G[S]\subseteq G$. In other words, every induced subgraph is a subgraph, thus justifying its name. However, the converse is not true, as illustrated by the figure below. In fact, any $3$-vertex graph with $2$ edges is a subgraph, but not an induced subgraph, of $K_3$ (on the same $3$ vertices), for if it were to be an induced subgraph, since it has $3$ vertices, it must be with respect to $V(K_3)$, which would imply that it has $3$ edges.

.. figure:: images/subgraph.png
    :width: 600

In contrast, the complete graph $K_2$ with vertex set $\{1, 2\}$ is both a subgraph and an induced subgraph of $K_3$ with vertex set $\{1, 2, 3\}$. In particular, we have $K_2 = K_3[\{1, 2\}]$.

A useful viewpoint is that subgraphs of $G$ are obtained by deleting from $G$ a set of vertices (as well as all edges incident to them) followed by a set of possibly zero edges. On the other hand, induced subgraphs are obtained by only deleting from $G$ a set of vertices.

Connectedness
^^^^^^^^^^^^^

.. admonition:: Definition: Walk

    Let $G = (V, E)$ be an undirected graph, and $u, v\in V$. A walk between $u$ and $v$ in $G$ is a finite alternating sequence of vertices and edges $(v_0, e_1, v_1, v_2, e_2, \cdots, v_{n - 1}, e_n, v_n)$ where for every $i > 0$ we have $v_i\in V$ and $e_i = v_{i - 1}v_i\in E$. Moreover, we have $v_0 = u$ and $v_n = v$. The length of a walk is the number of edges in the walk, i.e. $n$. To simplify notations, we may instead write $v_0v_1\cdots v_n$ to denote the same walk.

    The trivial walk on $v$ in $G$ is the walk $(v)$ between $v$ and itself in $G$.

.. admonition:: Definition: Trail

    Let $G = (V, E)$ be an undirected graph, and $u, v\in V$. A trail between $u$ and $v$ in $G$ is a walk between $u$ and $v$ in $G$ such that no edge appears more than once.

.. admonition:: Definition: Path

    Let $G = (V, E)$ be an undirected graph, and $u, v\in V$. A path between $u$ and $v$ in $G$ is a walk between $u$ and $v$ in $G$ such that no vertex appears more than once.

Observe as a corollary that if $P$ is a path between $u$ and $v$ in $G$, then necessarily $P$ is also a trail between $u$ and $v$ in $G$, i.e. every path is a trail. This can be proven by contraposition, by noting that every time an edge appears in a walk, both endpoints of the edge also appears in the walk. However, the converse is not true, i.e. intuitively it is possible to revisit a vertex without reusing any edge.

.. admonition:: Lemma: Walk Exists If and Only If Path Exists

    Let $G = (V, E)$ be an undirected graph, and $u, v\in V$. There exists a walk between $u$ and $v$ in $G$ if and only if there exists a path between $u$ and $v$ in $G$.

One direction is easy to see: If there exists a path between $u$ and $v$ in $G$, then indeed that path is, by definition, a walk. On the other hand, if there exists a walk between $u$ and $v$ in $G$, as shown in the figure below, we can perform a "shortcutting" trick on the walk to eventually derive a path.

.. figure:: images/shortcutting.png
    :width: 600

On the left, the walk $uawbcwdv$ is depicted. Since $w$ appears more than once in the walk, we can intuitively avoid the detour upon reaching $w$ for the first time, and hence derive the path $uawdv$ as depicted on the right.

More generally, whenever $v_i$ and $v_j$ in the walk are equal, we can replace everything in the walk between $v_i$ and $v_j$ with simply $v_i$. Applying this recursively ensures that no vertex appears more than once, allowing us to derive a path from a walk. We leave it as an exercise for the readers to make this argument precise using induction.

.. admonition:: Definition: Connectedness

    Let $G = (V, E)$ be an undirected graph, and $u, v\in V$. We say that $u$ and $v$ are connected in $G$ if and only if there exists a path between $u$ and $v$ in $G$, or equivalently, there exists a walk between $u$ and $v$ in $G$.

    We say that $G$ is connected if and only if any two vertices are connected in $G$. If there exists $u, v\in V$ such that $u$ and $v$ are not connected in $G$, then $G$ is said to be disconnected.

.. admonition:: Definition: Connected Component

    An undirected graph $H$ is a connected component of an undirected graph $G$ if and only if the following are satisfied.

    * We have $H\subseteq G$.
    * The undirected graph $H$ is connected.
    * For every $H'$ such that $H\subset H'$, the undirected graph $H'$ is disconnected.

Cyclicity
^^^^^^^^^

Here is where the terminologies get funny, but unfortunately they are conventional, so we are kind of stuck with them for now.

.. admonition:: Definition: Closed Walk

    A closed walk in $G$ is a walk between some vertex and itself in $G$.

.. admonition:: Definition: Circuit / Cycle

    A circuit, or a cycle, in $G$ is a closed walk in $G$ of length at least $3$ such that no edge appears more than once.

.. admonition:: Definition: Simple Circuit / Simple Cycle

Directed Graph
______________

One of the main differences between undirected and directed graphs lies on how an edge is symbolically represented. To take directions into account, one uses ordered pairs rather than sets.

.. admonition:: Definition: Directed Graph

    A directed graph, otherwise known as a digraph, $G$, is defined to be a pair $(V, E)$ where $V$ is a finite nonempty set known as the vertex set of $G$, and $E$ is a finite multi-subset of $V\times V$ known as the edge set of $G$.

    For any vertices $u$ and $v$, if $e = (u, v)$, we say that $e$ is an edge (outgoing) from $u$ (and incoming) to $v$.

For example, let $G = (V, E)$ be a directed graph, where

.. math::
    V &:= \{0, 1, 2, 3, 4\} \\
    E &:= \{(0, 2), (0, 3), (1, 0), (2, 1), (3, 4), (4, 0)\}

Just like undirected graphs, one draws directed graphs using dots and curves. The only difference is that the curves have arrowheads indicating edge directions. The following is one possible drawing of $G$, taken from `GeeksforGeeks <https://www.geeksforgeeks.org/dsa/what-is-directed-graph-directed-graph-meaning/>`_.

.. figure:: images/digraph.png
   :width: 300

This time, every dot became a circle labelled by the vertex it is representing, and there is no labelling on the edges.

For any vertices $u$ and $v$ we may write $u\rightarrow v$ instead of $(u, v)$. Moreover, just like undirected graphs, we may also use $V(G)$ and $E(G)$ to denote the vertex and edge set of $G$, respectively.

Neighborhood and Degree
^^^^^^^^^^^^^^^^^^^^^^^

Intuitively, in contrast to undirected graphs, every vertex now has edges coming "in" and "out" of it. We therefore need to distinguish between two types of neighbors of and incidencies to a vertex as follows.

.. admonition:: Definition: Neighborhood and Degree

    Let $G = (V, E)$ be a digraph. The in- and out-neighborhood of a vertex $v\in V$ are defined respectively as

    .. math::
        N_G^- (v) &:= \{u\in V : u\rightarrow v\in E\} \\
        N_G^+ (v) &:= \{u\in V : v\rightarrow u\in E\}

    The in- and out-degree of a vertex $v\in V$, denoted $d_G^- (v)$ and $d_G^+ (v)$, are defined as the number of edges incoming to and outgoing from $v$, respectively. Equivalently, we have

    .. math::
        d_G^- (v) &:= | N_G^- (v) | \\
        d_G^+ (v) &:= | N_G^+ (v) |

    When the underlying digraph is clear from context, we may instead write $N(v)$ and $d(v)$.

The following corresponds to the handshaking lemma for undirected graphs.

.. admonition:: Theorem: Handshaking Lemma for Digraphs

    For any digraph $G = (V, E)$ we have

    .. math::
        \sum_{v\in V} d^- (v) = \sum_{v\in V} d^+ (v) = | E |

Similar to the handshaking lemma for undirected graphs, this can be proven by considering the problem of counting the number of edges in $G$, and attempt to solve it in two different ways, i.e. by grouping the edges based on the vertex the edge is incoming to, and by grouping the edges based on the vertex the edge is outgoing from.

Subgraph
^^^^^^^^

The notion of subgraphs and induced subgraphs for digraphs is essentially identical to that for undirected graphs. We include the definitions below for completeness.

.. admonition:: Definition: Subgraph

    A subgraph of a digraph $G = (V, E)$ is a digraph $H = (V', E')$ such that $V'\subseteq V$ and $E'\subseteq E\cap (V'\times V')$. Notationally, we may write $H\subseteq G$ and also say that $G$ contains $H$ as a subgraph.

.. admonition:: Definition: Induced Subgraph

    The induced subgraph $G[S]$ of a digraph $G = (V, E)$ with respect to some vertex set $S\subseteq V$ is the digraph $H = (V', E')$ with $V' := S$ and $E' := \{u\rightarrow v\in E(G) : u, v\in S\}$.
