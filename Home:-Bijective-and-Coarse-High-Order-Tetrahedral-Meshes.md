## TL;DR
- 📐 Input: Manifold and watertight triangle mesh, without self intersections.
	- Optional: Constraint Points and Feature Tagging.
- ➰ Output: High Order (Bezier) Tetrahedral Mesh
	- Coarsened.
	- Valid (non-flip) Elements.
	- No Intersection.
	- Distance Bound.
	- Feature Preserving.
	- Bijective High-order Surface to the input. 
## News
- 📰 06/17/2021: First version of Bichon code is released!
## Tips
- 📌 
## Dataset
:confetti_ball: We provide generated high order tetrahedral meshes and their surface for 
further research and development.
- [Quartic Tetrahedral Meshes (.msh)](https://drive.google.com/file/d/1Gw3vza0GkY0pMf4kLcrOzQeCIlbEp4Cs/view?usp=sharing)

## License
The source code in this repository is released under MIT License. However, be aware that several dependencies (notably, CGAL with GPLv3) have differing licenses.

## Nerd Corner
- If you are interested in our algorithm,
please refer to the papers [Bijective and Coarse High-Order Tetrahedral Meshes](https://cs.nyu.edu/~zhongshi/files/bichon_preview.pdf), and its successor [Bijective Projection in a Shell](https://dl.acm.org/doi/abs/10.1145/3414685.3417769).