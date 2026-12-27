# Kosmos

**One set, many spaces. See how a metric, a norm, an inner product or a measure shapes the space it is defined on.**

**Open the app: https://mechizedekwood.github.io/kosmos/**

![The balls of the norm (|x1|^q + |x2|^q + |x3|^q)^(1/q) on R^3 as q moves from 0.5 to 8](docs/demo.gif)

## Why I made Kosmos

When I first studied metric and normed spaces, I struggled to conceptualise the difference between two spaces that are defined over the same set but have different metrics or norms. In my mind the set *was* the space. ℝ² was the plane, and the plane looked the way it always had. The metric or norm was something extra that we attached to it afterwards, and it pertained only to notions such as convergence.

However, this is not how the definition reads. A metric space is a pair (*X*, *d*), and the metric is as much a part of the space as the set is. On its own, ℝ² is only a collection of points. It does not tell us which points are close to one another, how long a vector is, or what a ball looks like. All of this comes from the metric, and so if we change the metric then we change the space, even though not a single point has moved.

I could repeat this definition long before I could picture it. Kosmos is the picture I was missing. It is mainly aimed at those who are trying to build intuition while studying these spaces, and it allows you to hold the set fixed, change the structure on top of it, and see the space change in front of you.

## The same set, but not the same space

Consider ℝ² with three different metrics. With the usual distance, the points within distance 1 of the origin form a disc. If we instead add up the horizontal and vertical distances, then they form a diamond, and if we keep only the larger of the two, they form a square. The set is ℝ² in all three cases, but the answer to "which points are near the origin?" is different each time.

One might ask whether this difference matters, or whether it is only a matter of how we draw things. There are really two questions here, and it helped me to keep them apart.

**Do the two metrics agree on what it means to converge?** The disc, the diamond and the square do. Inside each of them we can fit a smaller copy of the others, and so a sequence that converges in one of these spaces also converges in the other two. In the language of topology, the three metrics have the same open sets.

**Do the two spaces have the same geometry?** Here the three metrics do not agree, since their distances, their balls and their shortest paths are different. Therefore the metric is about more than convergence: two spaces can agree on every limit and still look nothing alike.

For other metrics even the first answer changes. In the discrete metric, every point is at distance 1 from every other point. The open ball of radius 1 is then a single point, and the only sequences that converge are those that eventually stop moving. It is still the same set ℝ², yet hardly anything we associate with the plane is left.

## What changes when the structure changes

The four parts of Kosmos all tell this story, each with a different kind of structure.

### The metric decides what is near

A metric assigns a distance to every pair of points, and with it we obtain balls, open sets and convergence. In Kosmos you write the metric yourself, on subsets of ℝ, ℝ², ℝ³ or ℂ, and several metrics can be drawn on the same set at once.

The set still matters, of course, since a ball contains only points of the space. In ℤ with the usual distance, every open ball of radius 1 is a single point. On a sphere, we get one space if we measure in a straight line and another if we measure along the surface, although both have exactly the same points.

![Balls around the north pole of a sphere, measured in a straight line and along the surface](docs/space.png)

We can also build new spaces from old ones, as products, quotients and free products. In a quotient we glue points together, so that a flat sheet becomes a cylinder, a torus or a Klein bottle.

### The norm decides what is long

In a vector space we can add and scale, and a norm is a length that respects both. Its unit ball determines the whole geometry, because every other ball is simply a scaled and shifted copy of it. Thus to see the unit ball is, in a sense, to see the space.

On ℝ² and ℝ³ all norms agree on convergence, which is perhaps why the difference between them is so easy to overlook. This is no longer true once the vectors are functions. On C[0, 1], for example, the functions *xⁿ* tend to 0 if we measure the area under the graph, but not if we measure the greatest value, which is always 1. The set of functions is the same, and yet the two norms disagree on whether the sequence converges at all.

![Three norms of the difference of the same two functions](docs/functions.png)

### The inner product decides what is perpendicular

An inner product gives us length and, in addition, angle. It is tempting to think of a right angle as a property of the two vectors, but it depends on the inner product as well. The vectors (1, 1) and (1, −1) are orthogonal in the usual inner product, but not in ⟨*x*, *y*⟩ = *x*₁*y*₁ + 3*x*₂*y*₂. The same idea carries over to functions, where Kosmos shows angles, projections and orthogonal complements.

### The measure decides what is large

A measure assigns a size to the sets in a space, and here too the set on its own does not tell us the answer. The interval [0, 2] has length 2, but it contains infinitely many points if we count them, and its size may be 0 if all of the mass sits somewhere else. Consequently, the integral of a function depends on the measure as much as it does on the function, and Kosmos draws the two side by side.

![One function integrated with length and with a counting measure](docs/integral.png)

This part also covers σ-algebras, limits of integrals, and signed measures, which can take mass away as well as add it. For these, the Hahn decomposition splits the set into a positive and a negative part, and the Jordan decomposition splits the measure itself.

![A signed measure on the plane, split into the green set P and the pink set N, with a small set E that tests N](docs/hahn.png)

## Intuition, not proof

Kosmos is meant to help you see what a definition says, and it does not replace the proof. When it finds vectors that break an axiom of a norm or an inner product, it shows them, and one counterexample is enough to settle the matter. When it finds none, however, nothing has been proved, since the axioms are statements about all vectors and a computer can only ever check finitely many.

The value of a picture is rather that it suggests what is true, and often why. The proof is then easier to find, because you know what you are trying to show.

## Using Kosmos

Kosmos runs in the browser, at the link above. You can also download `index.html` and open it. There is nothing to install, but the page loads three libraries from the internet when it starts. The [guide (PDF)](docs/guide.pdf) explains every picture, how to type formulas, and the limits of the numerical methods.

The code is in `index.html` in readable form, and there is no build step. Add `?selftest` to the address to run the built-in tests. This version was tested with scripts in Chromium. Safari, Firefox and physical phones have not been tested yet.

## Related work

These projects cover similar ground. They are ordered by how closely they relate to this one, the closest first. The descriptions follow each project's own page, as of December 2026. No code, text or images were taken from any of them.

1. **[Mathematical Spaces Explorer](https://github.com/hossbh/Mathematical-Spaces-Explorer)** by hossbh ([live](https://hossbh.github.io/Mathematical-Spaces-Explorer)). An interactive explorer of many mathematical spaces, from finite topologies through metric, normed, Banach and Hilbert spaces to measure spaces, Sobolev spaces and manifolds. It draws balls for several metrics and checks axioms on the user's own numbers.
2. **[Metric Lab](https://github.com/Bradwave/metric-lab)** by Bradwave. Compares definitions of distance on the plane: balls, shortest paths, bisectors, conics and Voronoi diagrams, with a sample-based search for counterexamples to the metric axioms.
3. **[Distance Functions](https://demonstrations.wolfram.com/DistanceFunctions/)**, Wolfram Demonstrations Project. Shows the points within a given distance of a movable point, for the distance functions built into Mathematica.
4. **[Unit Balls for Different p-Norms in 2D and 3D](https://demonstrations.wolfram.com/UnitBallsForDifferentPNormsIn2DAnd3D/)**, Wolfram Demonstrations Project, 2020. Unit balls of the *p*-norms in two and three dimensions.
5. **[Three Distance Functions in 3D](https://demonstrations.wolfram.com/ThreeDistanceFunctionsIn3D/)** by Erik Mahieu, Wolfram Demonstrations Project, 2016. Contour surfaces of the distance to a movable point in space.
6. **[Riemann versus Lebesgue](https://demonstrations.wolfram.com/RiemannVersusLebesgue/)** by Francisco J. Freniche, Wolfram Demonstrations Project, 2011. Cuts the interval for one integral and the range of the function for the other, and compares the two.
7. **[Lebesgue Integration](https://demonstrations.wolfram.com/LebesgueIntegration/)** by Anton Antonov, Wolfram Demonstrations Project, 2007. Builds the integral from pieces of the range and the measure of the points that belong to them.
8. **[Riemann integral and Lebesgue integral](https://iwant2study.org/lookangejss/math/Calculus/ejss_model_e_Lebesgue_integral/e_Lebesgue_integral_Simulation.xhtml)** by Dieter Roess, Fremont Teng and Loo Kang Wee, Open Source Physics @ Singapore. An applet that shows upper and lower sums next to horizontal stripes.
9. **[Graphing the p-Norm Unit Ball in 3 Dimensions](https://mimmackk.github.io/unitball/)** by Kayden Mimmack ([code](https://github.com/mimmackk/unitball)). Works out how to draw the unit ball of any *p*-norm in space, in Python.
10. **[Triangle Inequality for Functions](https://demonstrations.wolfram.com/TriangleInequalityForFunctions/)** by Crista Arangala, Wolfram Demonstrations Project, 2014. The triangle inequality for square integrable functions, on their graphs.
11. **[Inner Product of Functions](https://live.ocw.mit.edu/ans7870/18/18.06/javademo/InnerProduct/)**, MIT OpenCourseWare, course 18.06. An applet that computes the inner product of two typed functions as an area.
12. **[Metric space closed ball (p-norm on ℝ²)](https://www.geogebra.org/m/TxyaSmaB)** by Andrew Kepert, GeoGebra.
13. **[Metric Spaces: ℝ² with the Jungle River Metric](https://www.geogebra.org/m/FddDg7Ew)** by CalvinKhor, GeoGebra. An open ball with a movable centre and a slider for the radius.
14. **[Three metrics on the square](https://mat.geogebra.org/material/show/id/TRYdjCHs)** by Prof. Caine, GeoGebra. The Euclidean, maximum and taxicab metrics.
15. **[p-norm](https://jsxgraph.uni-bayreuth.de/share/show/p-norm)**, JSXGraph examples, University of Bayreuth. The unit circle of the *p*-norm around a point, with a slider for *p*.
16. **[Norms in the real plane](https://edwardmpearce.github.io/teaching/norms2d)** by Edward Pearce. Draws the unit circle of the *p*-norm for a typed value of *p*.
17. **[Norm Comparison Visualizer](https://dmccreary.github.io/linear-algebra/sims/norm-comparison-visualizer)** by dmccreary. Compares ways to measure the length of a vector, as part of a linear algebra course.
18. **[Metric Spaces](https://binaryvisual.com/mathematics/topology/metric-spaces)**, Binary Visual. A lesson with interactive pictures of distances, open balls and Cauchy sequences.
19. **[Torus Games](https://www.geometrygames.org/TorusGames/)** by Jeff Weeks. Familiar games on a torus and a Klein bottle, the spaces that arise when the edges of a square are glued.
20. **[Understanding Metric Spaces Through Distance Functions](https://github.com/Harshil1-0/Understanding-Metric-Spaces-Through-Distance-Functions)** by Harshil1-0. A course project that compares three metrics on ℝ² with proofs and unit ball plots.
21. **[Functional Analysis, interactive](https://hengzhe-science-classroom.github.io/HZ-functional-analysis)** by hengzhe-science-classroom. A course with interactive pictures, from metric and normed spaces to spectral theory.
22. **[Funk Geo Visualizer](https://github.com/nithin1527/funk-geo-visualizer)** by H. Banerjee, C. I. Day, A. H. Gezalyan, O. Golovatskaia and others ([paper](https://doi.org/10.4230/LIPIcs.SoCG.2025.82), SoCG 2025). Balls of the Hilbert, Funk and Thompson metrics in convex polygons.
23. **[Intrinsic Norm Visualizer](https://tkaminsky.github.io/projects/1_project)** by Thomas Kaminsky. The unit balls of the norms that a convex function defines at each point, used in optimisation.
24. **[searchspace](https://github.com/JosuaKrause/searchspace)** by JosuaKrause. Distances and nearest-neighbour regions for several similarity functions in the plane.
25. **[Lp-Voronoi-Visualization](https://github.com/ryand626/Lp-Voronoi-Visualization)** by ryand626. Voronoi diagrams for the *p*-norms, drawn with growing unit circles.
26. **[Probability Playground](https://www.acsu.buffalo.edu/~adamcunn/probability/about.html)** by Adam Cunningham ([paper](https://zenodo.org/record/8410951), 2023). Shapes of 29 probability distributions and how they are related.
27. **[ProbApp](https://github.com/ismayc/ProbApp)** by Chester Ismay and Logan Soich ([live](https://ismayc.github.io/ProbApp/)). A calculator for probabilities under 21 distributions and one of your own.
28. **[Cantor Function](https://demonstrations.wolfram.com/CantorFunction/)**, Wolfram Demonstrations Project. The first steps towards the devil's staircase, with a zoom near 0.

If your work belongs in this list, or is described wrongly, please open an issue.

## Credits

- **Interface.** The rows, sliders and live picture are modelled on the [Desmos Graphing Calculator](https://www.desmos.com/calculator). This project is not connected with Desmos.
- **Name.** This project is not connected with other software called Kosmos, such as the AI scientist by Edison Scientific.
- **[Math.js](https://mathjs.org)** 15.3.0 by Jos de Jong and contributors reads and evaluates the formulas. Apache License 2.0.
- **[Plotly.js](https://github.com/plotly/plotly.js)** 4.3.1 by Plotly, Inc. draws the plots. MIT License.
- **[MathJax](https://www.mathjax.org)** 4.1.3 by the MathJax Consortium typesets the formulas. Apache License 2.0.
- **Colours.** The rows use the colour-blind safe palette of Masataka Okabe and Kei Ito.
- **Mathematics.** Textbooks and papers that cover it: W. Rudin, *Principles of Mathematical Analysis*; J. R. Munkres, *Topology*; M. Ó Searcóid, *Metric Spaces*; M. M. Deza and E. Deza, *Encyclopedia of Distances*; D. L. Cohn, *Measure Theory*; G. B. Folland, *Real Analysis*. The free product follows G. Bell and A. Dranishnikov, *On asymptotic dimension of groups* (2001).

## Thanks

Thank you to my friends who tried Kosmos and shared their feedback and suggestions. It is better because of them. The operations on metric spaces were Kate's idea.

## How it was made

I had the idea, set the requirements, and decided what the pictures should show. The code and the guide were written by Claude, an AI model made by Anthropic, to those instructions.

[MechizedekWood](https://github.com/MechizedekWood)

## Licence

[MIT](LICENSE). The three libraries are loaded from a public server and keep their own licences.
