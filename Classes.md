This command will import classes into code:

```python
from src.classes import *
```

Classes includes all essential objects to work with three dimensions. This would be: Matrix, Vector, Point, VectorSpace, CoordinateSystem.

# Matrix

Initialisation:

```python
m = Matrix([[1, 2], [3, 4]])
```

Example of usage:
```python
from src.classes import *

m1 = Matrix([[1, 2], [3, 4]])
m2 = Matrix([[4, 5], [1, 2]])

m3 = (m1+m2).transpose()
m3_transposed = m3.transpose()
m3_determinant = m3.determinant()

m4 = ((m1 * m2)/m3)*2

elem = m4[0][0]

m1[0][0] = elem

print(m1.inverse())
```

Methods of Matrix are inherited in Vector. 

All methods are called like that:
```python
<class_name>.<method_name>(<parameters>)
```

Explanation for methods description:
`<method_name>(<parameter>: <input_type>) -> <output_type>`

Methods:
* `zero_matrix(rows: int, columns: int) -> Matrix`



# Vector

`bbububuubaaaa`
