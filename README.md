# Kosmos

Type a metric, a norm, an inner product or a measure, and see its geometry.

**Open the app: https://mechizedekwood.github.io/kosmos/**

![The balls of the norm (|x1|^q + |x2|^q + |x3|^q)^(1/q) on R^3 as q moves from 0.5 to 8](docs/demo.gif)

Kosmos is a graphing tool for students of analysis. You type a formula, and the picture follows while you type or move a slider. Every space starts with its definition in one sentence and the map that belongs to it, such as *d* : *X* × *X* → ℝ.

## What it does

### Metric spaces

- **Balls** on subsets of ℝ, ℝ², ℝ³ and ℂ, around a point *p* that you can move. Several metrics can share the axes. In ℝ³ the set *X* can be a solid, a surface such as a sphere, a curve or single points.
- **Sets of numbers.** Next to every subset of ℝ a menu offers ℚ, ℝ ∖ ℚ, ℤ, ℕ, even and odd numbers, primes and intervals. You can see, for example, that every open ball with radius 1 in ℤ is a single point. Measure spaces and products have the same menu.
- **Operations:** the product of two metric spaces, a quotient (gluing edges gives a cylinder, a torus, a Klein bottle and more), and the free product.

![Balls around the north pole of a sphere, measured in a straight line and along the surface](docs/space.png)

### Normed spaces

- On ℝ, ℝ², ℝ³ and ℂ, and on spaces of functions such as C[a, b], C¹[a, b], C(ℝ) and L²(a, b).
- Balls, the triangle inequality, scaling, the parallelogram law and nearest points.

![Three norms of the difference of the same two functions](docs/functions.png)

### Inner product spaces

- On ℝ, ℝ² and ℂ, and on the same spaces of functions.
- Balls and the parallelogram law. For functions also angle, projection and scaling in one picture, and the orthogonal complement of *u* with its general form.

### Measure spaces

- **Measure of a set** in ℝ, ℝ² or ℝ³: length, area, volume, densities, point masses, counting measures, the Cantor measure, probability distributions, or a measure you type. You also choose the σ-algebra. Measures can be positive or signed.
- **Integral:** simple functions with *N* values approximate *f*, and their integrals are sums of rectangles. The same function with two measures gives two integrals, side by side.
- **Limits:** the limit of the integrals next to the integral of the limit.
- **Hahn and Jordan decomposition** of a signed measure. Hahn: paint a set and make its measure as large as you can, and you have found *P*. Jordan: watch *μ* come apart into μ⁺ and μ⁻, or fold together to |*μ*|, and drag a set *A* through the picture.

![One function integrated with length and with a counting measure](docs/integral.png)

![A signed measure on the plane, split into the green set P and the pink set N, with a small set E that tests N](docs/hahn.png)

### Everywhere

- **Real or complex scalars** wherever the space allows both.
- **Counterexamples.** For norms and inner products the app searches for vectors that break an axiom and states them with numbers. If it finds none, that is not a proof, and the app says so.
- **Examples** in every tab, a link to share your work, and pictures to save.

The [guide (PDF)](docs/guide.pdf) explains every picture, how to type formulas, and the limits of the numerical methods.

## Using it

Open the link above, or download `index.html` and open it in a browser. Nothing has to be installed, but the page loads three libraries from the internet when it starts.

The code is in `index.html`, in readable form. There is no build step. Add `?selftest` to the address to run the built-in tests.

This version was tested with scripts in Chromium. Safari, Firefox and physical phones have not been tested yet.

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

Thank you to my friends who tried Kosmos and shared their feedback and suggestions. They made it better. The operations on metric spaces were Kate's idea.

## How it was made

[MechizedekWood](https://github.com/MechizedekWood) had the idea, set the requirements, and decided what the pictures should show. The code and the guide were written by Claude, an AI model made by Anthropic, to those instructions.

## Licence

[MIT](LICENSE). The three libraries are loaded from a public server and keep their own licences.
