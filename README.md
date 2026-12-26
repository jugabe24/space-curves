# Space curves from curvature and torsion

Curvature and torsion determine a curve in space, up to a rigid motion. This notebook rebuilds 20 curves from those two functions by integrating the Frenet-Serret equations, a system of 12 differential equations, with an 8th-order Runge-Kutta method.

![Three of the curves](images/curves.webp)

The solver is checked against the exact circular helix: the largest distance over 30 units of length is below 3e-10.

```sh
pip install -r requirements.txt
jupyter lab space-curves.ipynb
```

Rotate the curves in 3D at [jugabe.dev](https://jugabe.dev/projects/space-curves/).
