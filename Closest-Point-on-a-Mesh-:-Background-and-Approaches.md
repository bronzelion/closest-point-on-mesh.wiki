## PROBLEM STATEMENT
Given a Mesh, a Query Point and a search radius, retrieve the __closest point *on* the mesh__ if it exists.

***
## Assumptions
* The mesh will be a triangulated mesh
* Input is from PLY ASCII file format

## Approaches to solution

###1. Brute Force
Loop through all primitives, find a point on mesh which is closest to the query point

### 2. My own interpretation
Another way to look at this problem is, if a point is on the mesh, it should either be a Vertex of a triangle, or lie on the edges or on the interior of a triangle. We compute all these distances and the least distance will be the closest point.

* It is faster to compute distance between 2 points (Vertex, QueryPoint)
* It is also fast enough to compute distance point and a line segment. We don't have to compute the distance if the projection from the query point doesn't lie on the line segment, as it might be a part of another edge or not of interest.
* A similar approach can be used to compute distance to an internal point on the face of a triangle 

