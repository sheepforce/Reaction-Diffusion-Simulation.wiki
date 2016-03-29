# Math
## Reaction Kinetics
For a arbitrary reaction system in the form

![](http://mathurl.com/hz4e9tq.png)

![](http://mathurl.com/z86nnat.png)

![](http://mathurl.com/jcdkth7.png)

![](http://mathurl.com/hk8v8zf.png)

one can derive the ordinary differential equations of the reaction speeds as

![](http://mathurl.com/jl66okl.png)

where 
* **E**    stochiometric matrix of educts 

![](http://mathurl.com/h9dylm2.png)

* **P**    stochiometric matrix of products

![](http://mathurl.com/jxav9yf.png)

* _k_    vector of the rate constants

![](http://mathurl.com/ztjr7yg.png)

* [&Lambda;]    concentration of the the substance &Lambda;


## Flow in the pipe

The equation describing the speed of flow in the pipe with respect to the x and y coordinate, where the center of the pipe is at x=0 and y=0, is

![](http://mathurl.com/jlcap4q.png)

This assumes laminar flow and vadd would have to be 0 for exact laminar flow. This function is also used to determine if a grid point is inside (positive flow) or outside the pipe (negative flow).

Changes in Concentration for a grid point are calculated by multiplication with finite time steps. Outflow from current point reduces concentration in this cell, inflow from previous cell in z-direction increases concentration.

![](http://mathurl.com/jblekss.png)

The flow speed on the grid is calculated by simple scaling

![](http://mathurl.com/j7xm6ad.png)

## Diffusion

Diffusion is described by the equation

![](http://mathurl.com/hn25gh5.png)

The Laplace (Nabla square) is implemented on grid as

![](http://mathurl.com/z6rzo4k.png)

![](http://mathurl.com/gkuxe8t.png)

![](http://mathurl.com/hxs2g5h.png)

therefore the central grid point gets multiplied with -6 and all direct neighbours with 1. The sum of this tensor gives the numerical value of the laplacian on the concentration.

Diffusion constants are scaled to grid units.


## Integration

Differential equations for reaction kinetics, diffusion and flow are solved by an Euler integrator. For reaction kinetics, where rate constants can spawn over many magnitudes, an Runge-Kutta Integrator in 4th order has also been implemented.