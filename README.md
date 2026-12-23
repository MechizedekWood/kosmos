# Kosmos

Type a metric, a norm, an inner product or a measure, and see what it does.

**Open the app: https://mechizedekwood.github.io/kosmos/**

![The balls of the norm (|x1|^q + |x2|^q + |x3|^q)^(1/q) on R^3 as q moves from 0.5 to 8](docs/demo.gif)

Kosmos is a graphing tool for students of analysis. Every formula is a row, all visible rows share the same axes, and the picture follows while you type or move a slider.

## What it does

- **Metric spaces** on subsets of ℝ, ℝ² and ℂ: the distance from a movable point *p*, drawn over the open or closed ball around it. Several metrics can share the axes.
- **Normed spaces** on ℝ, ℝ², ℝ³ and ℂ, and spaces of functions such as C[a, b] and C¹[a, b]: balls, the triangle inequality, scaling, the parallelogram law and nearest points.
- **Inner product spaces** on ℝ, ℝ², ℂ and spaces of functions: balls and the parallelogram law, and for functions also angles, projections and orthogonal complements.
- **Measure spaces** on ℝ, ℝ², ℂ and finite sets: type a formula for μ(A) and a set *A*, and see the density over *A*, the point masses and the value. On ℝ there are also the distribution function and the integral of a function, cut into levels as in Lebesgue's definition.
- **Real or complex scalars** wherever the space allows both.
- **Counterexamples.** For norms and inner products the app searches for vectors that break an axiom, for measures it searches for sets, and it states them with numbers. If it finds none, that is not a proof, and the app says so.

![Three norms of the difference of the same two functions](docs/functions.png)

![The integral of x² over [0, 2], cut into levels, with the measure of every level next to it](docs/measure.png)

The [guide (PDF)](docs/guide.pdf) explains every picture, how to type formulas, and the limits of the numerical methods.

## Using it

Open the link above, or download `index.html` and open it in a browser. Nothing has to be installed, but the page loads three libraries from the internet when it starts.

The code is in `index.html`, in readable form. There is no build step. Add `?selftest` to the address to run the built-in tests.

Tested with scripts in Chromium, and with the self-test in a WebKit browser. Not yet tested in Firefox or on a physical phone.

## Related work

These projects cover similar ground. They are ordered by how closely they relate to this one, the closest first. The descriptions follow each project's own page, as of December 2026. No code, text or images were taken from any of them.

1. **[Mathematical Spaces Explorer](https://github.com/hossbh/Mathematical-Spaces-Explorer)** by hossbh ([live](https://hossbh.github.io/Mathematical-Spaces-Explorer)). An interactive explorer of many mathematical spaces, from finite topologies through metric, normed, Banach and Hilbert spaces to measure spaces, Sobolev spaces and manifolds. It draws balls for several metrics and checks axioms on the user's own numbers.
2. **[Metric Lab](https://github.com/Bradwave/metric-lab)** by Bradwave. Compares definitions of distance on the plane: balls, shortest paths, bisectors, conics and Voronoi diagrams, with a sample-based search for counterexamples to the metric axioms.
3. **[Distance Functions](https://demonstrations.wolfram.com/DistanceFunctions/)**, Wolfram Demonstrations Project. Shows the points within a given distance of a movable point, for the distance functions built into Mathematica.
4. **[Unit Balls for Different p-Norms in 2D and 3D](https://demonstrations.wolfram.com/UnitBallsForDifferentPNormsIn2DAnd3D/)**, Wolfram Demonstrations Project, 2020. Unit balls of the *p*-norms in two and three dimensions.
5. **[Three Distance Functions in 3D](https://demonstrations.wolfram.com/ThreeDistanceFunctionsIn3D/)** by Erik Mahieu, Wolfram Demonstrations Project, 2016. Contour surfaces of the distance to a movable point in space.
6. **[Lebesgue Integration](https://demonstrations.wolfram.com/LebesgueIntegration/)** by Anton Antonov, Wolfram Demonstrations Project, 2007. Builds the Lebesgue integral by dividing the values of a function and measuring the set that belongs to each.
7. **[Riemann versus Lebesgue](https://demonstrations.wolfram.com/RiemannVersusLebesgue/)** by Francisco J. Freniche, Wolfram Demonstrations Project, 2011. Compares dividing the interval with dividing the range.
8. **[Graphing the p-Norm Unit Ball in 3 Dimensions](https://mimmackk.github.io/unitball/)** by Kayden Mimmack ([code](https://github.com/mimmackk/unitball)). Works out how to draw the unit ball of any *p*-norm in space, in Python.
9. **[Triangle Inequality for Functions](https://demonstrations.wolfram.com/TriangleInequalityForFunctions/)** by Crista Arangala, Wolfram Demonstrations Project, 2014. The triangle inequality for square integrable functions, on their graphs.
10. **[Inner Product of Functions](https://live.ocw.mit.edu/ans7870/18/18.06/javademo/InnerProduct/)**, MIT OpenCourseWare, course 18.06. An applet that computes the inner product of two typed functions as an area.
11. **[Calculator for Probability Distributions](https://github.com/ismayc/ProbApp)** by Chester Ismay and Logan Soich. Densities, probability mass functions and distribution functions of 21 distributions or one of your own, with shaded areas for probabilities.
12. **[Riemann Integral and Lebesgue Integral](https://sg.iwant2study.org/ospsg/index.php/interactive-resources/mathematics/114-pure-mathematics/5-calculus/752-e-lebesgue-integral)** by Dieter Roess, Fremont Teng and Loo Kang Wee, Open Source Physics @ Singapore. The two integrals of *x*² side by side.
13. **[Metric space closed ball (p-norm on ℝ²)](https://www.geogebra.org/m/TxyaSmaB)** by Andrew Kepert, GeoGebra.
14. **[Metric Spaces: ℝ² with the Jungle River Metric](https://www.geogebra.org/m/FddDg7Ew)** by CalvinKhor, GeoGebra. An open ball with a movable centre and a slider for the radius.
15. **[Three metrics on the square](https://mat.geogebra.org/material/show/id/TRYdjCHs)** by Prof. Caine, GeoGebra. The Euclidean, maximum and taxicab metrics.
16. **[p-norm](https://jsxgraph.uni-bayreuth.de/share/show/p-norm)**, JSXGraph examples, University of Bayreuth. The unit circle of the *p*-norm around a point, with a slider for *p*.
17. **[Probability Playground](https://www.acsu.buffalo.edu/~adamcunn/probability/about.html)**, University at Buffalo. The common probability distributions and how they are related.
18. **[Cantor Function](https://demonstrations.wolfram.com/CantorFunction/)**, Wolfram Demonstrations Project. Eight steps in the construction of the Cantor function.
19. **[Norms in the real plane](https://edwardmpearce.github.io/teaching/norms2d)** by Edward Pearce. Draws the unit circle of the *p*-norm for a typed value of *p*.
20. **[Norm Comparison Visualizer](https://dmccreary.github.io/linear-algebra/sims/norm-comparison-visualizer)** by dmccreary. Compares ways to measure the length of a vector, as part of a linear algebra course.
21. **[Metric Spaces](https://binaryvisual.com/mathematics/topology/metric-spaces)**, Binary Visual. A lesson with interactive pictures of distances, open balls and Cauchy sequences.
22. **[Understanding Metric Spaces Through Distance Functions](https://github.com/Harshil1-0/Understanding-Metric-Spaces-Through-Distance-Functions)** by Harshil1-0. A course project that compares three metrics on ℝ² with proofs and unit ball plots.
23. **[Functional Analysis, interactive](https://hengzhe-science-classroom.github.io/HZ-functional-analysis)** by hengzhe-science-classroom. A course with interactive pictures, from metric and normed spaces to spectral theory.
24. **[Funk Geo Visualizer](https://github.com/nithin1527/funk-geo-visualizer)** by H. Banerjee, C. I. Day, A. H. Gezalyan, O. Golovatskaia and others ([paper](https://doi.org/10.4230/LIPIcs.SoCG.2025.82), SoCG 2025). Balls of the Hilbert, Funk and Thompson metrics in convex polygons.
25. **[Intrinsic Norm Visualizer](https://tkaminsky.github.io/projects/1_project)** by Thomas Kaminsky. The unit balls of the norms that a convex function defines at each point, used in optimisation.
26. **[searchspace](https://github.com/JosuaKrause/searchspace)** by JosuaKrause. Distances and nearest-neighbour regions for several similarity functions in the plane.
27. **[Lp-Voronoi-Visualization](https://github.com/ryand626/Lp-Voronoi-Visualization)** by ryand626. Voronoi diagrams for the *p*-norms, drawn with growing unit circles.

If your work belongs in this list, or is described wrongly, please open an issue.

## Credits

- **Interface.** The rows, sliders and live picture are modelled on the [Desmos Graphing Calculator](https://www.desmos.com/calculator). This project is not connected with Desmos.
- **Name.** This project is not connected with other software called Kosmos, such as the AI scientist by Edison Scientific.
- **[Math.js](https://mathjs.org)** 15.3.0 by Jos de Jong and contributors reads and evaluates the formulas. Apache License 2.0.
- **[Plotly.js](https://github.com/plotly/plotly.js)** 4.3.1 by Plotly, Inc. draws the plots. MIT License.
- **[MathJax](https://www.mathjax.org)** 4.1.3 by the MathJax Consortium typesets the formulas. Apache License 2.0.
- **Colours.** The rows use the colour-blind safe palette of Masataka Okabe and Kei Ito.
- **Mathematics.** W. Rudin, *Principles of Mathematical Analysis*; J. R. Munkres, *Topology*; M. Ó Searcóid, *Metric Spaces*; W. Rudin, *Real and Complex Analysis*; M. M. Deza and E. Deza, *Encyclopedia of Distances*.

## How it was made

[MechizedekWood](https://github.com/MechizedekWood) had the idea, set the requirements, and decided what the pictures should show. The code and the guide were written by Claude, an AI model made by Anthropic, to those instructions.

## Licence

[MIT](LICENSE). The three libraries are loaded from a public server and keep their own licences.
