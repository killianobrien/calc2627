---
title: "The FTC and Techniques of Anti-differentiation"
author:
---

<head>
		<!-- <script id="MathJax-script" async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script> -->
		<link rel="preconnect" href="https://fonts.googleapis.com">
		<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
		<link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Sans:ital@0;1&display=swap" rel="stylesheet">
		<link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Serif&display=swap" rel="stylesheet">
        <style>
            body {
			 /* font-family: 'IBM Plex Sans', sans-serif; */
			 font-family: 'IBM Plex Serif', serif;
             font-size: 0.8em;
             }
             a {
  color: blue;
}
a:visited {
  color: green;
}
a:hover {
  color: hotpink;
}

</style>
</head>

These are some selected exercises from [Chapter 6 of the APEX Calculus textbook](https://killianobrien.github.io/apex/output/html/chapter_anti_tech.html){target="_blank"}. Be prepared to make use of standard integrals/anti-derivatives, such as those on the table in [section 5.3 of our lecture notes](https://killianobrien.github.io/mycalc/sec-diff-derivative.html){target="_blank"}.

### Integration by substitution

Evaluate the following integrals using a suitable substitution. One way to find a suitable substitution is to choose one that will simplify the denominator in some way. 

1. $$\int \frac{x}{\sqrt{x+3}} \, dx.$$
2. $$\int \frac{x^3 + 9}{x+1} \, dx.$$
3. $$\int \frac{x^3}{x^2 + 49} \, dx.$$

### Integration using partial fraction expansions

4. $$\int \frac{x+11}{(x+5)^2} \, dx.$$
5. $$\int_0^1 \frac{x}{(x+1)(x^2+2x+1)} \, dx.$$

For more exercises see the various end of section exercises in APEX at [Section 6.1 Substitution](https://killianobrien.github.io/apex/output/html/sec_substitution.html){target="_blank"} and [Section 6.5 Partial Fraction Decomposition](https://killianobrien.github.io/apex/output/html/sec_partial_fraction.html){target="_blank"}

### The FTC part 1. 

6. Consider the function $F(x)$ defined by the following definite integral
$$F(x) = \int_0^x t^2 + 3 \, dt , \quad (x>0).$$
Use the FTC part 1 to determine the derivative $F'(x)$.
Now consider the $G(x)$ defined by 
$$G(x) = \int_0^{x^2} t^2 + 3 \, dt , \quad (x>0).$$
Use the result for $F'(x)$ in combination with the chain rule to determine $G'(x)$.
Validate your answers to both parts by evaluating the definite integrals directly using the anti-differentiation principle from FTC part 2, and then differentiate the resulting expressions for $F(x)$ and $G(x)$.
