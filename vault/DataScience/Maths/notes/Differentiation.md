 https://www.youtube.com/watch?v=HNDIS_mZb0E
the Differentiation gives you equation derived from original equation ,which will tell you the slop of the original equation at given point 

differentiation process:

1. **Split into Outer ($y$) and Inner ($t$):** Spot the expression trapped inside the function, label it as $t$, and rewrite the main equation $y$ using $t$.
2. **Differentiate the Outer part ($\frac{dy}{dt}$):** Find the derivative of $y$ with respect to $t$ (treating $t$ like a simple variable).
3. **Differentiate the Inner part ($\frac{dt}{dx}$):** Find the derivative of $t$ with respect to $x$.
4. **Apply the Chain Rule Formula (Multiply):** Multiply both derivatives together:

$$\frac{dy}{dx} = \frac{dy}{dt} \cdot \frac{dt}{dx}$$

5. **Swap $t$ back and Simplify:** Replace $t$ with its original $x$-expression and combine any constants or powers.

example of differentiation:

![[Unknown.jpeg|418]]

---
# maxima and minima 
### use of derivatives 
if function has local maxima and minima 
derivatives could help use find its location 


# Maxima, Minima, and the Second Derivative Test

Setting f'(x) = 0 finds flat points on a curve. Evaluating those points in f''(x) determines whether a point is a maximum, a minimum, or an inflection point.

---

## 1. Derivatives as Rates of Change

* **First Derivative (f'(x) or dy/dx):** Measures the rate of change of f(x) with respect to x. This represents the slope of the tangent line.
* **Second Derivative (f''(x) or d^2y/dx^2):** Measures the rate of change of f'(x) with respect to x. This represents how fast the slope itself is changing.

---

## 2. Definitions: Local vs. Global

* **Local Maxima:** Relative peaks (multiple high points across a graph).
* **Local Minima:** Relative valleys (multiple low points across a graph).
* **Global Maximum:** The absolute highest point among all local maxima.
* **Global Minimum:** The absolute lowest point among all local minima.
![[Pasted image 20270102153650.png]]
---
## 3. Finding Specific Slope Values (dy/dx = C)
* **Setting dy/dx = 0:** Gives the x-values where the slope is 0 (flat, horizontal tangent line).
* **Setting dy/dx = 1:** Gives the x-values where the slope equals 1 (and so on for any target steepness).

---

## 4. Why We Need the Second Derivative f''(x)
The first derivative $f'(x) = 0$ identifies where the curve is flat (candidate points). However, $f'(x)$ alone cannot tell whether a flat point is a peak or a dip. We need $f''(x)$ to verify the actual shape of the point.
![[Pasted image 20270102154630.png|364]]
flat point no peak or dip 

![[Pasted image 20270102161555.png|457]]
flat with dip

---

## 5. Intuition Behind the Second Derivative Test

### A. Maxima (f''(x) is Negative / -)
* Before the peak, the tangent slope is positive (+).
* At the peak, the slope flattens to zero (0).
* Past the peak, the slope becomes negative (-).
* Because the slope decreases as it passes through the peak (going from positive to zero to negative), the **rate of change of slope** is **negative (-)**.
* Therefore: If $f''(x) < 0$, the point is a **Maxima**.

### B. Minima (f''(x) is Positive / +)
* Before the dip, the tangent slope is negative (-).
* At the dip, the slope flattens to zero (0).
* Past the dip, the slope becomes positive (+).
* Because the negative slope increases up to zero and then turns positive, the **rate of change of slope** is **positive (+)**.
* Therefore: If $f''(x) > 0$, the point is a **Minima**.

### C. Flat Ledge / Inflection Point (f''(x) = 0)
* If $f''(x) = 0$, the point is neither a peak nor a dip; it is a flat stair-step / flat line.

---

## 6. Worked Example 1 (Quadratic - Single Minima)

**Given Function:**
$$y = 4x^2 + 2x + 1$$

1. **First Derivative (Find Flat Spot):**
   $$\frac{dy}{dx} = 8x + 2$$
   Set $\frac{dy}{dx} = 0$:
   $$8x + 2 = 0 \implies 2(4x + 1) = 0 \implies x = -\frac{1}{4}$$

2. **Second Derivative Test (Verify Shape):**
   $$\frac{d^2y}{dx^2} = 8$$
   Since $8 > 0$ (positive), this confirms there is a **single minima**.

3. **Find Height (Plug x back into original function):**
   $$f\left(-\frac{1}{4}\right) = 4\left(-\frac{1}{4}\right)^2 + 2\left(-\frac{1}{4}\right) + 1$$
   $$= 4\left(\frac{1}{16}\right) - \frac{2}{4} + 1 = \frac{1}{4} - \frac{2}{4} + \frac{4}{4} = \frac{3}{4}$$

* **Point of Minima:** $\left(-\frac{1}{4}, \frac{3}{4}\right)$

---

## 7. Worked Example 2 (Cubic - Multiple Local Extrema)

**Given Function:**
$$f(x) = x^3 - 3x^2 - 9x + 5$$

1. **First Derivative (Find Flat Spots):**
   $$f'(x) = 3x^2 - 6x - 9 = 0$$
   $$3(x^2 - 2x - 3) = 0 \implies (x + 1)(x - 3) = 0$$
   Candidate points: $x = -1$ and $x = 3$.

2. **Second Derivative Test:**
   $$f''(x) = 6x - 6$$
   * At $x = 3$: $f''(3) = 6(3) - 6 = 12 > 0$ $\longrightarrow$ **Local Minimum**
   * At $x = -1$: $f''(-1) = 6(-1) - 6 = -12 < 0$ $\longrightarrow$ **Local Maximum**

3. **Calculate Heights in f(x):**
   * $f(-1) = (-1)^3 - 3(-1)^2 - 9(-1) + 5 = 10$ $\longrightarrow$ **Local Max at (-1, 10)**
   * $f(3) = (3)^3 - 3(3)^2 - 9(3) + 5 = -22$ $\longrightarrow$ **Local Min at (3, -22)**

---
