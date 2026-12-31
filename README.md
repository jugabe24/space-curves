# Space curves from curvature and torsion

How much information do you need to describe a curve in space? Two functions are enough: the curvature, which says how fast it bends, and the torsion, which says how fast it leaves its plane. This notebook takes 20 pairs of functions, rebuilds each curve and draws it in 3D.

![Three of the curves](images/curves.webp)

## How it works

A curve carries a moving frame: the tangent $T$, the normal $N$ and the binormal $B$. The Frenet-Serret equations say how the frame turns, and the position $r$ follows the tangent:

$$T' = \kappa N, \qquad N' = -\kappa T + \tau B, \qquad B' = -\tau N, \qquad r' = T$$

That is a system of 12 differential equations, solved with an 8th-order Runge-Kutta method (`DOP853` in SciPy).

## Is it right?

Constant curvature and torsion give a circular helix, which has an exact formula to compare with. Over 30 units of length:

| Check | Largest error |
|---|---|
| Distance to the exact helix | 2.8e-10 |
| Loss of orthonormality of the frame | 5.7e-10 |

## What the curves show

- **Without torsion the curve stays in a plane.** If the curvature is also constant, it is a circle.
- **When torsion and curvature are proportional**, the tangent keeps a fixed angle with one direction, even if both change all the time.
- **Growing curvature winds the curve up**, and decaying curvature lets it straighten out.
- **Simple functions can give complicated curves.** With frequencies in an irrational ratio, the pattern never repeats.

## Run it

```sh
pip install -r requirements.txt
jupyter lab space-curves.ipynb
```

To try your own curve, add its curvature, torsion, length and number of points to the list of examples in the notebook.

You can rotate the curves in 3D, without installing anything, at [jugabe.dev](https://jugabe.dev/projects/space-curves/).
