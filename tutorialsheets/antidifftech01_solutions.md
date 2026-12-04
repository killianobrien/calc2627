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
<hr>
*Solution notes:*
Use the substitution $u=x+3$, so $du = dx$ and we can rewrite the integrand as
$$\frac{x}{\sqrt{x+3}} = \frac{u-3}{u^{1/2}} = u^{1/2} - 3 u^{-1/2}
,$$
and then integrate using the result for integrating powers and resubstitute at the end with $u=x+3$.
<hr>
2. $$\int \frac{x^3 + 9}{x+1} \, dx.$$
<hr>
*Solution notes:* Begin by dividing $x^3 + 9$ by $x+1$ to get 
$$x^3 + 9 = (x^2 -x + 1)(x+1) + 8,$$
so the integral can be expressed as 
$$\int \frac{x^3 + 9}{x+1} \, dx = \int \left ( x^2 - x +1 + \frac{8}{x+1} \right ) \, dx$$
and then integrate using results for integrating powers and reciprocals. The answer will be 
$$\int \frac{x^3 + 9}{x+1} \, dx
= \frac{1}{3} \, x^{3} - \frac{1}{2} \, x^{2} + x + 8 \, \log\left(x + 1\right) + C.$$
<hr>
3. $$\int \frac{x^3}{x^2 + 49} \, dx.$$
<hr>
*Solution notes:* Use similar approach to question 2, and using a substitution to deal with the integral of the resulting rational function. The answer will be 
$$\int \frac{x^3}{x^2 + 49} \, dx 
= \frac{1}{2} \, x^{2} - \frac{49}{2} \, \log\left(x^{2} + 49\right) + C.$$
<hr>

### Integration using partial fraction expansions

4. $$\int \frac{x+11}{(x+5)^2} \, dx.$$
<hr>
*Solution notes:*
The partial fraction expansion we need is 
$$\frac{x+1}{(x+5)^2} = \frac{1}{x+5} - \frac{4}{(x+5)^2},$$
which means the integral is 
$$\int \left ( \frac{1}{x+5} + \frac{6}{(x+5)^2} \right ) \, dx = \log\left(x + 5\right) - \frac{6}{x + 5} + C.$$
<hr>

5. $$\int_0^1 \frac{x}{(x+1)(x^2+2x+1)} \, dx.$$
<hr>
*Solution notes:* 
The required partial fraction expansion is 
$$\frac{x}{(x+1)(x^2+2x+1)} = \frac{x}{(x+1)^3} 
=\frac{1}{\left(x + 1\right)^2} - \frac{1}{{\left(x + 1\right)^3}}.$$
So the integral will be 
$$\int_0^1 \frac{x}{(x+1)(x^2+2x+1)}
= \left [ -\frac{1}{x + 1} + \frac{1}{2 \, {\left(x + 1\right)}^{2}} \right ]_0^1 = \frac{1}{8}. $$
<hr>

For more exercises see the various end of section exercises in APEX at [Section 6.1 Substitution](https://killianobrien.github.io/apex/output/html/sec_substitution.html){target="_blank"} and [Section 6.5 Partial Fraction Decomposition](https://killianobrien.github.io/apex/output/html/sec_partial_fraction.html){target="_blank"}

### The FTC part 1. 

6. Consider the function $F(x)$ defined by the following definite integral
$$F(x) = \int_0^x t^2 + 3 \, dt , \quad (x>0).$$
Use the FTC part 1 to determine the derivative $F'(x)$.
Now consider the $G(x)$ defined by 
$$G(x) = \int_0^{x^2} t^2 + 3 \, dt , \quad (x>0).$$
Use the result for $F'(x)$ in combination with the chain rule to determine $G'(x)$.
Validate your answers to both parts by evaluating the definite integrals directly using the anti-differentiation principle from FTC part 2, and then differentiate the resulting expressions for $F(x)$ and $G(x)$.
<hr>
*Solution notes:*
A straightforward application of the FTC part 1. gives us the derivative of $F$ as 
$$F'(x) = x^2 + 3.$$
The function $G$ can be expressed as a composition as follows
$$G(x) = F(u(x)), $$
where $u(x) = x^2$. Applying the chain rule gives us 
$$G'(x) = F'(u(x))u'(x) = \left ( (x^2)^2 + 3 \right )\cdot 2x
=2x^5 + 6x.$$
<hr>