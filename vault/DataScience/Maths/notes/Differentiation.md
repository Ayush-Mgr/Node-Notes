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

## 3. Finding Flat Spots (dy/dx = 0)

* **Setting dy/dx = 0:** Finds input values x where the slope of the curve is zero (horizontal tangent line).
* **Setting dy/dx = 1:** Finds input values x where the slope of the tangent line equals 1.

---

## 4. The Second Derivative Test (f''(x))

Solving f'(x) = 0 gives candidate points. Evaluating f''(x) at those points determines the curvature:

* **If f''(x) < 0 (Negative):** The rate of change of slope is negative. The slope decreases as it passes through zero (transitioning from positive to negative). This indicates a **Local Maximum**.
* **If f''(x) > 0 (Positive):** The rate of change of slope is positive. The slope increases as it passes through zero (transitioning from negative to positive). This indicates a **Local Minimum**.
* **If f''(x) = 0 (Zero):** The slope is flat without bending into a peak or a dip. This indicates an **Inflection Point / Flat Ledge**.

---

## 5. Summary: 3-Step Verification Process

1. **Step 1:** Solve dy/dx = 0 for x to find all candidate flat points.
2. **Step 2:** Plug those x-values into f''(x) to classify each point as a Maximum (f'' < 0), Minimum (f'' > 0), or Inflection Point (f'' = 0).
3. **Step 3:** Plug confirmed x-values into the original function f(x) to calculate the actual height (value).

---
Tags: #math #Calculus_and_Analysis #optimization #maxima_minima