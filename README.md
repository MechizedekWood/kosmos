# Kosmos

An interactive visualiser for metric, normed, inner product and measure spaces. Type a formula and see the balls, angles or integrals that it gives.

**[Open Kosmos](https://mechizedekwood.github.io/kosmos/)** · [Read the guide (PDF)](docs/guide.pdf)

![The balls of the formula (|x1|^q + |x2|^q + |x3|^q)^(1/q) on R^3 as q moves between 0.5 and 8](docs/demo.gif)

*Balls of the ℓ<sup>q</sup> family on ℝ³ as q moves between 0.5 and 8. For q < 1 the ball is not convex, and the formula is not a norm.*

## Motivation

When I first studied metric and normed spaces, I struggled to see the difference between two spaces defined over the same set but with different metrics or norms. In my mind the set *was* the space. ℝ² was the plane, and the metric was something we attached to it afterwards, which only mattered for notions such as convergence.

However, a metric space is a pair (*X*, *d*), and the metric is as much a part of the space as the set is. The open ball of radius 1 around the origin of ℝ² is a disc in the Euclidean metric, a diamond in the taxicab metric and a square in the maximum metric. The points of ℝ² are the same in all three cases. What changes is which of them lie within distance 1 of the origin. I made Kosmos so that students can see this for themselves.

Kosmos is not meant to be an exhaustive visualiser. It is a way for students who are learning these topics for the first time to gain some visual intuition from common examples. This is why you cannot see what some obscure pseudometric looks like on ℝ¹¹, but you can see what a metric looks like on ℝ² or on ℤ.

## What you can explore

| Space | You define | On | You can see |
|:--|:--|:--|:--|
| **Metric** | *d*(*x*, *y*) | subsets of ℝ, ℝ², ℝ³ and ℂ, such as ℤ, ℚ or a sphere | open and closed balls, products, quotients and free products |
| **Normed** | ‖*x*‖ | ℝ, ℝ², ℝ³, ℂ and spaces of functions | balls, the triangle inequality, scaling, the parallelogram law and nearest points |
| **Inner product** | ⟨*x*, *y*⟩ | ℝ, ℝ², ℂ and spaces of functions | balls and the parallelogram law, and for functions also angles, projections and orthogonal complements |
| **Measure** | *μ* | subsets of ℝ, ℝ² and ℝ³ | the measure of a set, integrals, limits of integrals, and the Hahn and Jordan decompositions |

You can draw several metrics, norms or inner products on the same axes to compare them.

<table>
  <tr>
    <td width="50%" valign="top"><img src="docs/space.png" alt="Two balls around the north pole of a sphere"><br><b>Metric.</b> Two balls of the same radius on a sphere, with distance measured in a straight line and along the surface.</td>
    <td width="50%" valign="top"><img src="docs/functions.png" alt="The graphs of two functions and three distances between them"><br><b>Norm.</b> Three norms give three different distances between the same two functions.</td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="docs/integral.png" alt="One function integrated with two measures"><br><b>Measure.</b> The same function integrated with length and with a counting measure.</td>
    <td width="50%" valign="top"><img src="docs/hahn.png" alt="A rectangle split into a green set P and a pink set N"><br><b>Signed measure.</b> A Hahn decomposition of a rectangle into a positive set <i>P</i> and a negative set <i>N</i>.</td>
  </tr>
</table>

## Using Kosmos

Kosmos runs in the browser, and there is nothing to install. Type your own formula or choose one from **Examples**, then move the points and sliders and watch the picture change. **Share** copies a link to your work, and **Export** saves the picture.

You can also download `index.html` and open it directly. It needs an internet connection when it starts, because it loads three libraries.

## Limitations

- **A picture is not a proof.** For norms and inner products, Kosmos searches for a counterexample to the axioms. One counterexample settles the matter, but finding none proves nothing. For metrics it does not test symmetry or the triangle inequality.
- **Values are approximate.** Most pictures and integrals are computed numerically, so very thin features can be missed.
- **Browsers.** This version was tested in Chromium. It has not been tested systematically in Safari, Firefox or on phones.

## Suggestions

If you have any suggestions, or if you find a mistake, please message me privately on [LinkedIn](https://www.linkedin.com/in/MelchizedekWood).

## Code and credits

The code is in `index.html`, with no build step. Add `?selftest` to the address to run the built-in tests.

I had the idea, set the requirements and decided what the pictures should show. Claude, an AI model made by Anthropic, wrote the code and the guide.

Kosmos uses [Math.js](https://mathjs.org) 15.3.0 (Apache 2.0) to read formulas, [Plotly.js](https://github.com/plotly/plotly.js) 4.3.1 (MIT) to draw plots and [MathJax](https://www.mathjax.org) 4.1.3 (Apache 2.0) to typeset mathematics. The interface is modelled on the [Desmos Graphing Calculator](https://www.desmos.com/calculator), and the colours are from the colour-blind safe palette of Masataka Okabe and Kei Ito. This project is not connected with Desmos, or with other software called Kosmos.

Thank you to my friends who tried Kosmos and shared their feedback (especially Kate, for suggesting visualising operations on metric spaces).

## Related work

The projects closest to this one are [Mathematical Spaces Explorer](https://github.com/hossbh/Mathematical-Spaces-Explorer) by hossbh and [Metric Lab](https://github.com/Bradwave/metric-lab) by Bradwave.

<details>
<summary><b>All 28 related projects</b></summary>

<br>

The closest projects come first. The descriptions follow each project's own page, as of December 2026. No code, text or images were taken from any of them.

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

If your work belongs in this list, or is described wrongly, please let me know.

</details>

<details>
<summary><b>Further reading</b></summary>

<br>

- W. Rudin, *Principles of Mathematical Analysis*
- J. R. Munkres, *Topology*
- M. Ó Searcóid, *Metric Spaces*
- M. M. Deza and E. Deza, *Encyclopedia of Distances*
- D. L. Cohn, *Measure Theory*
- G. B. Folland, *Real Analysis*
- G. Bell and A. Dranishnikov, *On asymptotic dimension of groups* (2001), for the free product

</details>

## Licence

[MIT](LICENSE), by [MechizedekWood](https://github.com/MechizedekWood). The three libraries keep their own licences.
