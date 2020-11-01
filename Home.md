![alt text](https://github.com/AlejandroPenacho/FEM/raw/main/docs/programStructure.png "Logo Title Text 1")


* **mainbeam.m**:   main  program  where  input  data  is  given.  This  module  calls  for *assemble.m*, *bending.m* and *buckle.m*.

* **assemble.m**:   assembles  structural  stiffness  matrices  and  load  vectors.  This  module  in  turn calls for *elk.m*, *elksigma.m* and *elq.m*.

* **elk.m**:        calculates the element stiffness matrix, *Ke*(6×6).

* **elksigma.m**:   calculates  the  initial  stiffness  matrix, *Keσ*(6×6),  including  torsion  buckling components.

* **elq.m**: calculates the element load vector (6×1).

* **bending.m**: calculates  the  displacements  of  the  beam  and  prints/plots  the  results.  Also calculates the reactions forces at the boundary.

* **buckle.m**: calculates the buckling load(s) and the corresponding buckling mode(s) for the beam and prints/plots the results.