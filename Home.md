# "Bezier utils in Java" on GitHub
## What's in
Various algorithms dealing with the cubic and quadratic Bézier curves - (if you want to know how and why they work, make sure you visit http://caffeineowl.com/graphics/2d/vectorial/index.html). Notable algorithms implemented:
* splitting a cubic/quad Bézier curve in two at a custom value of <i>t</i> (the curve parameter value) and at <i>t = 1/2</t>
* computing the position of the infection points of a cubic Bézier curve
* adaptive piecewise cubic Bézier degree reduction - that is: approximating a cubic Bézier by a sequence of quad ones, with a specified precision
* some flatness tests for adaptive Bézier curve linearisation - when drawing Bézier curves using straight segments within a specified precision (e.g. 0.5 of the raster resolution), one needs to know when a straight segment is a good enough approximation for a Bézier curve - this is called a "flatness test".

Some other algos are in work (actually, they were implemented but not yet published).
 
