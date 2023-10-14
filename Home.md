## Overview
The library **short range ballistic trajectories** provides a module with different methods to compute different properties of the ballistic trajectory of a free rigid body in motion.

- Air resistance will be taken into account if mass, drag coefficient and reference area are provided. NTP conditions will be assumed. By default, air resistance is neglected. 
- Gravity (9.8 m/s²) is always taken into account. A homogeneous gravitational field is assumed.
- All other effects (wind, the Coriolis force, the centrifugal force, etc.) are neglected.

All problems are solved in two dimensions with Cartesian coordinates (x, y). Input has to be in SI-units and/or degrees.

## Methods
### \_\_init__(_obj_)
Initialize a body as an object with properties at time t=0.

#### _obj_.init_pos
Set initial position of object as a vector [x, y]
#### _obj_.init_vel
Set initial velocity of object as a vector [v<sub>x</sub>, v<sub>y</sub>]
#### _obj_.area
Set reference area of object as an integer
#### _obj_.mass
Set mass of object as an integer
#### _obj_.c
Set drag coefficient of object

### pos(_obj_, t, air=False)
Return position of this body at time **t** as a list/vector [x, y]. Set **air**=True to apply air resistance.

### v(_obj_, t, air=False)
Return velocity of this body at time **t** as a list/vector [vx, vy]. Set **air**=True to apply air resistance.

### speed(_obj_, t, air=False)
Return speed of this body at time **t** as a scalar. Set **air**=True to apply air resistance.

### i_vel(_obj_, x, a, air=False, tol=0.001)
Return necessary initial speed at angle **a** in degrees for this body to land at a distance **x** as a scalar. Set **air**=True to apply air resistance. Set a lower tolerance **tol** to get a more precise answer. RuntimeError is raised if no solution is found.

### set_vel_trig(_obj_, speed, angle)
Change the initial velocity vector of this body by providing **speed** and **angle** (in °) as two scalars. Return None.

### max_alt(_obj_, air=False)
Return position and time of this body at it's highest altitude as a list [x, y, t]. Set **air**=True to apply air resistance.

### landing_point(_obj_, air=False, v0=None)
Return landing point and moment of impact for this body as a list [x, y, t]. Set **air**=True to apply air resistance. Override initial velocity of this body by providing a vector **v0**=[v<sub>x</sub>, v<sub>y</sub>]. RuntimeError is raised if no solution is found.

### time_x(_obj_, x, air=False)
Return time for this body to reach a distance **x** as a scalar. Set **air**=True to apply air resistance. Return None if no solution is found.

### tot_time(_obj_, air=False)
Return total time of flight of this body. Set **air**=True to apply air resistance.

### add_plot(_obj_, t, air=False, c="red", res=100)
Add a plot of the trajectory of this body from time t=0 to **t**. Set **air**=True to apply air resistance. Set line color with argument **c** as a string. Set a higher resolution **res** to get a more precise result. Call _show_plot()_ to show the plot. Return None.

### show_plot(_obj_)
Show plots added with add_plot. Return None.