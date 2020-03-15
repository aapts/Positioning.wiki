This MATLAB code initializes and solves the problem of positioning one object based on absolute distances to the points with known coordinates. 

File ProblemInit.m offers two different possibilities of the problem: two- or three-dimensional. The quantity of anchors is also available to be set. spaceFineness is responsible for the minimal distance between two anchors. 

ProblemSolve.m realizes 2 methods of solution for a [noised](https://github.com/aapts/Positioning/wiki/random-generator-research) signal.

Method 1: analytic solution of a system of circle equations, searching for the intersection of every pair of circles. Every point is then stored to calculate the mean point