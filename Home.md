Welcome to the bezier-scribble wiki!

# key bindings

To be able to draw as fast as possible, the UI has simple key bindings for the most used operations:

* esc or q to quit
* cursor, page up/down for scrolling
* b for "black mode" (next segment is black)
* w for "white mode" (next segment is transparent)
* \+ and - for zoom in and out
* n for mark current path as open, start new one
* c for mark current path as closed, start new one
* a to adjust selected point to closest point of max intensity
* 1,2,3 and 4 for auto scroll to NW, NE, SE and SW corners

Also present are the following combinations:

* ctrl+o for file open
* ctrl+s to save paths (as gz text file) and create pdf file
* ctrl+q to quit
* alt+p to toggle the select path
* alt+s to toggle the "auto scroll" feature (always center on latest point entered)

# About paths and Bezier curves

A single Bezier curve is a third degree polynomial curve that starts at a point P0, goes in the direction of C1, then lands at P1 from the direction of C2. 

C1 and C2 are so-called _control points_. The further C1 is from P0, the longer the curve goes in the direction of C1 before turning towards P1 (and similarly, the further C2 is from P1, the longer the curve goes in the direction of C2 when going backwards from P1).

The idea of a "nice looking" path going through a sequence of points [P0,P1,...] is to choose the control points for each interval in such a way that the direction of the path arriving at P1 from P0 is the same as that of the path leaving P1 for P2 (_first derivative_ condition), and so on.

Requiring only that direction agree would not specify the curve in an unique way, so we also require that the curvature of the path arriving at P1 is the same as that of the path leaving P1 (_second derivative_ condition), and so on.

If the path is closed, this specifies the curve in an unique way. If the path is open, there are two additional degrees of freedom that come from the curvature at both ends of the path. We choose to set these to 0.
