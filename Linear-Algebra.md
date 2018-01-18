## Matrix Multiplication

```javascript
LinearAlgebra.mat_multiply(a, b);
```
- `a` is matrix representing using 2d array
- `b` is matrix representing using 2d array

#### Examples
```javascript
LinearAlgebra.mat_multiply([ [1, 2], [3, 4] ], [ [4,  5], [6, 7] ]);
// [ [16, 19], [36, 43] ]
```

## Matrix Inverse
Find inverse of a matrix using Gaussian Elimination
```javascript
LinearAlgebra.mat_multiply(a);
```
- `a` is matrix representing using 2d array

#### Examples
```javascript
LinearAlgebra.mat_inverse([
  [3, 0,  2], 
  [2, 0, -2], 
  [0, 1,  1]
]);
// [ [ 0.2,  0.2,  0.0],
//   [-0.2,  0.3,  1.0], 
//   [ 0.2, -0.3,  0.0] ]
```

## Matrix Transpose
```javascript
LinearAlgebra.mat_transpose(a);
```
- `a` is matrix representing using 2d array

#### Examples

```javascript
LinearAlgebra.mat_transpose([ [1, 2], [3, 4] ]);
// [[1, 3], [2, 4]]
```