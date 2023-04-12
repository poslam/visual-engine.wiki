This command will import classes into code:

```python
from src.classes import *
```

Classes includes all essential objects to work with three dimensions. This would be: Matrix, Vector, Point, VectorSpace, CoordinateSystem.

# Matrix

Initialization example:

```python
m = Matrix([[1, 2], [3, 4]])
```

Initialization can be provided, using list[list[float]] and Vector. 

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
`<class_name>.<method_name>(<parameters>)`

Explanation for methods description:
`<method_name>(<parameter>: <input_type>) -> <output_type>`

Methods:
* `zero_matrix(rows: int, columns: int) -> Matrix` - create a matrix, filled with zeros and size, according to input parameters.
* `identity_matrix(size: int) -> Matrix` - create an identity matrix (it should be quadratic, so there is only one parameter of size).
* `matrix.copy() -> Matrix` - create a copy of matrix, given before '.'.
* `transpose() -> Matrix` - create a transposed version of given matrix.
* `determinant() -> float` - find a determinant of given matrix.
* `inverse() -> Matrix` - create an inverted of given matrix.
* `gram() -> Matrix` - create a gram matrix, bases in given matrix.
* `rotate(axes_indecies: list[int], angle: float) -> Matrix` - create a rotated by two given axes and on version of given matrix.


Also this class supports usual arithmetic operations, that are allowed with matrices. So are they:
* `matrix1 + matrix2 -> Matrix`
* `matrix1 - matrix2 -> Matrix`
* `matrix1 * matrix2 -> Matrix` (matrices should be of correct size, like: nxm * mxr, where n, m, r are of real type)
* `matrix1 == matrix2 -> Boolean`
* `matrix * {float, int} == {float, int} * matrix -> Matrix`
* 

There are several functions, providing more comfort while working with that code. For example:
* `matrix[i][j]` - return an element, placed on row i and column j.
* `matrix[i][j] = {float, int}` - place an int or float element in row i and column j.

# Vector

`bbububuubaaaa`
