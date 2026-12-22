# How to Solve Limit Exercises (Step-by-Step Process)

> **Core Rule:** Always start with **Direct Substitution** (plug $x = a$ straight into the function). Only do extra algebra if you hit a red flag.

---

## Decision Flowchart


```mermaid

flowchart TD
    A[Start: Plug x = a into f(x)] --> B{What do you get?}
    B -->|Clean Number| C[Done! That number is the limit]
    B -->|0 / 0 Indeterminate| D[Use Algebra: Factor or Combine Fractions]
    D --> E[Cancel the common factor causing 0/0]
    E --> F[Plug x = a in again]
    B -->|Non-zero / 0| G[Limit Does Not Exist / Undefined]
    B -->|Piecewise Jump Point| H[Find LHL and RHL separately]
    H --> I{Does LHL = RHL?}
    I -->|Yes| J[Limit Exists = that common value]
    I -->|No| K[Limit Does Not Exist]