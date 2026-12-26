--0![Find Sin, Cos, Tan from Lengths of Triangle Sides — Expii](https://d20khd7ddkh5ls.cloudfront.net/webp/trig02.png.webp)
## 1. What Are $\sin$, $\cos$, and $\tan$?

Imagine a **right-angled triangle** with an angle $x$ in one corner. The three sides have names:

- **Hypotenuse (H):** The longest slanted side.
    
- **Opposite (O):** The side directly across from angle $x$.
    
- **Adjacent (A):** The side sitting right next to angle $x$.
    

$\sin x$, $\cos x$, and $\tan x$ are just **functions (machines)** that take an angle $x$ as input and output the **ratio of two sides**:
  

- **Sine:** $\sin x = \dfrac{\text{Opposite}}{\text{Hypotenuse}}$
    
- **Cosine:** $\cos x = \dfrac{\text{Adjacent}}{\text{Hypotenuse}}$
    
- **Tangent:** $\tan x = \dfrac{\text{Opposite}}{\text{Adjacent}} = \mathbf{\dfrac{\sin x}{\cos x}}$
    

_(The other 3 trig names you'll see in Exercise 12.1 are just the **upside-down flips** of these three: $\csc x = \frac{1}{\sin x}$, $\sec x = \frac{1}{\cos x}$, and $\cot x = \frac{\cos x}{\sin x}$.)_
  

#### 2. Radians: Why Do You See $\pi$ Instead of Degrees?

In calculus, we measure angles in **radians** instead of degrees ($^\circ$). You only need to know three conversions:
  

|**Degrees**|**Radians**|
|---|---|
|$0^\circ$|**$0$**|
|$90^\circ$|**$\frac{\pi}{2}$**|
|$180^\circ$|**$\pi$**|

#### 3. The Only Values You Need to Know Right Now

For almost all of Exercise 12.1, $x$ approaches **$0$**. Here are the exact outputs at $x = 0$ and $x = \frac{\pi}{2}$:
  

| **Angle x**                      | **sinx** | **cosx** | **tanx=cosxsinx​**        |
| -------------------------------- | -------- | -------- | ------------------------- |
| **$0$**                          | **$0$**  | **$1$**  | **$0$**                   |
| **$\frac{\pi}{2}$ ($90^\circ$)** | **$1$**  | **$0$**  | undefined ($\frac{1}{0}$) |

**The #1 thing to remember for limits:**
  

- At $x = 0$: **$\sin(0) = 0$** (which is why $\frac{\sin x}{x}$ gives the $\frac{0}{0}$ trap!).
    
- At $x = 0$: **$\cos(0) = 1$** (which is **NOT** zero—so $\cos x$ is usually your best friend and works with direct substitution!).
