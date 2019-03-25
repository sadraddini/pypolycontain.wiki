Welcome to the **pypolycontain** wiki!

# H-Polytopes
A H-polytope is defined as:

<img src="http://www.sciweavers.org/tex2img.php?eq=%5Cmathbb%7BP%7D%3D%5C%7B%20x%20%5Cin%20%5Cmathbb%7BR%7D%5En%20%7C%20Hx%20%5Cle%20h%5C%7D%0A&bc=White&fc=Black&im=jpg&fs=12&ff=modern&edit=0" align="center" border="0" alt="\mathbb{P}=\{ x \in \mathbb{R}^n | Hx \le h\}" width="164" height="19" />

where **H** and **h** define the hyperplanes of the polytope.

```
import numpy as np
from pypolycontain.lib.polytope import polytope 
H=np.vstack((np.eye(2),-np.eye(2))
h=np.array([1,1,1,1]).reshape(4,1)
P=polytope(H,h)
``` 

# AH-Polytopes
A AH-polytope is an affine map of an H-polytope:
 
<img src="http://www.sciweavers.org/tex2img.php?eq=%5Cmathbb%7BX%7D%3Dt%2BT%5Cmathbb%7BP%7D%0A&bc=White&fc=Black&im=jpg&fs=12&ff=modern&edit=0" align="center" border="0" alt="\mathbb{X}=t+T\mathbb{P}" width="86" height="15" />

```
from pypolycontain.lib.AH_polytope import AH_polytope 
T=np.array([[2,1],[0,1]]).reshape(2,2)
t=np.array([1,1]).reshape(2,1)
X=AH_polytope(T,t,P)
``` 
