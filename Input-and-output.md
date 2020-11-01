### Inputs

Variable   | Type         | Definition                               | Units
-----------|--------------|------------------------------------------|--------------------
*le*       | float        | element length                           | m
*EI*       | float        | element bending stiffness                | N * m<sup>2</sup>
*GJ*       | float        | element torsion stiffness (St.Venant)    | N * m<sup>2</sup>
*S*        | float        | point load                               | N
*T*        | float        | torque                                   | N * m
*P*        | float        | in-plane load (let P=-1)                 | N
*I0*       | float        | polar moment of inertia                  | m<sup>4</sup>
*A*        | float        | cross-section area                       | m<sup>2</sup>
*q*        | float        | pressure load (line load)                | N/m
*qt*       | float        | distributed torque                       | N
*nelem*    | integer      | number of elements                       | -

___

### Outputs

Variable   | Type                      | Definition                                         | Units
-----------|---------------------------|----------------------------------------------------|--------------------
*ndof*     | integer                   | number of degrees of freedom                       | -
*Ke*       | float (6x6)               | element stiffness matrix                           | ?
*Kesigma*  | float (6x6)               | element initial stiffness matrix                   | ?
*Qe*       | float                     | element load vector                                | ?
*K*        | float (ndof x ndof)       | structural stiffness matrix                        | ?
*Ksigma*   | float (ndof x ndof)       | structural initial stiffness matrix                | ?
*Q*        | float (ndof x 1)          | structural load vector                             | ?
*Ks*       | float (ndof-3 x ndof-3)   | reduced structural stiffness matrix                | ?
*Ksigmas*  | float (ndof-3 x ndof-3)   | reduced structural initial stiffness matrix        | ?
*Qs*       | float (ndof-3×1)          | reduced structural load vector                     | ?
*defl*     | float (ndof × 1)          | displacement vector                                | ?
*teta*     | float (ndof × 1)          | rotation vector                                    | ?
*fi*       | float (ndof × 1)          | twist vector                                       | ?
*pb*       | float (ndof × ndof)       | diagonal matrix with load factors                  | ?
*ub*       | float (ndof × ndof)       | matrix of eigenvectors                             | ?