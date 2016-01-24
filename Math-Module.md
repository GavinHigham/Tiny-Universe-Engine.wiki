The math module consists of custom types for a 3-vector, a 3 by 3 matrix, and a "4 by 4" affine matrix. Each type has most of the expected math functions, with usage information in the appropriate header file.

### vector3.h
This type has some of the usual vector-3 functions, plus some union abuse to allow you to access its members creatively.

Access as an array of 3 floats with .A

Access as direct components with .x/.y/.z and .r/.g/.b

### matrix3.h
This type has some of the usual 3 by 3 matrix functions, and it's pretty much just a struct wrapper around an array of 9 floats.

Access as an array of 9 floats with .A

### affine_matrix4.h
This type has some of the usual 4 by 4 matrix functions, plus some union abuse to allow you to access its members creatively. It's pretty much just a struct wrapper around an array of 12 floats. The first 9 floats represent the inner top-left 3 by 3 matrix in row-major order, then the last 3 floats represent the first three components of the rightmost column, top-to-bottom. Since it is meant to represent an affine matrix, the last row is not explicitly stored, but is implied to be <0, 0, 0, 1>.

Access the upper-left inner matrix3 with .a

Access the upper-left inner matrix3 as an array of 9 floats with .A, or .a.A (but why would you?)

Access the first three elements of the final column as an array of 3 floats with .T

Access the first three elements of the final column as a vector3 with .t

Access the first three elements of the last column with .x/.y/.z