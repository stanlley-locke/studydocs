# Solutions: SIT 192 Calculus for Information Technology (April 2023)

## Question One (Compulsory) (30 Marks)

### a) Composite Functions (4 marks)
Given $f(x) = x^2 + 3x + 1$ and $g(x) = x + 1$.
1. **$f(g(x))$**:
   $f(x+1) = (x+1)^2 + 3(x+1) + 1$
   $= (x^2 + 2x + 1) + 3x + 3 + 1$
   $= x^2 + 5x + 5$
2. **$g(f(x))$**:
   $g(x^2 + 3x + 1) = (x^2 + 3x + 1) + 1$
   $= x^2 + 3x + 2$

### b) Derivative from First Principles (5 marks)
Given $y = \frac{3}{\sqrt{2x+1}}$.
Using $f'(x) = \lim_{h \to 0} \frac{f(x+h) - f(x)}{h}$:
1. $f(x+h) = \frac{3}{\sqrt{2(x+h)+1}}$
2. Rationalize the numerator and simplify:
   Result: $\frac{dy}{dx} = -3(2x+1)^{-3/2}$

### c) Limits (6 marks)
i. $\lim_{x \to \infty} \frac{2x^2 + 3x + 1}{3x^2 - 5x + 2} = \frac{2}{3}$ (Divide by highest power $x^2$)
ii. $\lim_{x \to 1} \frac{x^2 - 1}{x^2 - 3x + 2} = \lim_{x \to 1} \frac{(x-1)(x+1)}{(x-1)(x-2)} = \lim_{x \to 1} \frac{x+1}{x-2} = \frac{1+1}{1-2} = -2$

### d) Implicit Differentiation and Tangent (4 marks)
$x + xy + y = 2$
1. Differentiate: $1 + (y + x\frac{dy}{dx}) + \frac{dy}{dx} = 0$
2. Solve for $\frac{dy}{dx} = \frac{-1-y}{1+x}$
3. At $P(1, 2)$: $\frac{dy}{dx} = \frac{-1-2}{1+1} = -1.5$ (Slope $m$)
4. Equation: $y - 2 = -1.5(x - 1) \Rightarrow y = -1.5x + 3.5$

### e) Video Game Sales (4 marks)
$s(t) = \frac{250t^2}{t^2 + 100}$
1. $s'(t) = \frac{(t^2+100)(500t) - (250t^2)(2t)}{(t^2+100)^2}$
2. $s'(0) = 0$.
3. **Interpretation**: At the moment of introduction ($t=0$), the rate of change of sales is zero.

### f) Chain and Quotient Rule (4 marks)
$f(x) = \left[ \frac{x^2}{x+1} \right]^5$
Let $u = \frac{x^2}{x+1}$. Then $f(x) = u^5$.
$f'(x) = 5u^4 \cdot \frac{du}{dx} = 5\left[ \frac{x^2}{x+1} \right]^4 \cdot \frac{(x+1)(2x) - x^2(1)}{(x+1)^2}$
$= 5\left[ \frac{x^2}{x+1} \right]^4 \cdot \frac{x^2+2x}{(x+1)^2}$

---

## Question Two (20 Marks)

### a) Medical Treatment Model (5 marks)
$X = 500e^{-2t}$
i. $\frac{dX}{dt} = -1000e^{-2t}$
ii. At $t=5$: $X = 500e^{-10} \approx 0.0227$ mg.
Rate of change: $\frac{dX}{dt} = -1000e^{-10} \approx -0.0454$ mg/hr.
Estimation for $t=6$: $X(6) \approx X(5) + \frac{dX}{dt} \approx 0.0227 - 0.0454 = -0.0227$ (Note: Concentration cannot be negative; this linear approximation fails over a large interval).

### b) Continuity (5 marks)
For $f(x)$ to be continuous at $x=1$:
$\lim_{x \to 1^-} (ax+5) = \lim_{x \to 1^+} (x^2-3x+4)$
$a(1) + 5 = 1^2 - 3(1) + 4$
$a + 5 = 2 \Rightarrow a = -3$

---

## Question Four (20 Marks)

### a) Optimization (10 marks)
$f(x) = -2x^3 + 3x^2 + 12x - 5$
1. $f'(x) = -6x^2 + 6x + 12 = 0 \Rightarrow x^2 - x - 2 = 0 \Rightarrow (x-2)(x+1) = 0$
   Critical numbers: $x = 2, x = -1$.
2. $f''(x) = -12x + 6$
   - $f''(2) = -18$ (< 0, Maxima)
   - $f''(-1) = 18$ (> 0, Minima)
Relative Max at $x=2$: $f(2) = 15$.
Relative Min at $x=-1$: $f(-1) = -12$.
