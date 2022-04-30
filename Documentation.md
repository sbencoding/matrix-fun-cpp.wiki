# Matrix
include: `matrix.hpp`

Defines the basic matrix data structure and simple matrix operations.

## `Matrix<T>(const int m, const int n)`
Create a new matrix with *m* rows and *n* columns.

Exceptions:
* `std::invalid_argument` - in case when *m* and/or *n* is non-positive.

Example:
```cpp
#include "matrix.hpp"
#include <iostream>
int main() {
    Matrix<double> my_matrix(3,3);
    std::cout << my_matrix << std::endl;
    /* =>
        [
            0, 0, 0
            0, 0, 0
            0, 0, 0
        ]
    */
    return 0;
}
```

## `Matrix<T>(vector<vector<T>> input)`
Create a new matrix with with entries from *input*.
The size of the matrix is inferred from the size of the 2D vector.

Example:
```cpp
#include "matrix.hpp"
#include <iostream>
int main() {
    vector<vector<double>> vec = {
        {1,2,3},
        {4,5,6},
        {7,8,9}
    };
    Matrix<double> my_matrix(vec);
    std::cout << my_matrix << std::endl;
    /* =>
        [
            1, 2, 3
            4, 5, 6
            7, 8, 9
        ]
    */
    return 0;
}
```

## `int get_rows()`
Get the number of rows of the matrix.

Example:
```cpp
#include "matrix.hpp"
#include <iostream>
int main() {
    Matrix<double> my_matrix(3,5);
    std::cout << my_matrix.get_rows() << std::endl;
    // => 3
    return 0;
}
```

## `int get_columns()`
Get the number of columns of the matrix.

Example:
```cpp
#include "matrix.hpp"
#include <iostream>
int main() {
    Matrix<double> my_matrix(3,5);
    std::cout << my_matrix.get_columns() << std::endl;
    // => 5
    return 0;
}
```

## `void init_from_flat(const vector<T>& flat)`
Initialize the matrix entries from the given *flat* vector.
The entries of the matrix are inserted from top left to bottom right, taking the next element from the flat list each time.

Exceptions:
* `std::invalid_argument` - in case number of elements in the flat list doesn't match number of entries of the matrix.

Example:
```cpp
#include "matrix.hpp"
#include <iostream>
int main() {
    Matrix<double> my_matrix(2,3);
    my_matrix.init_from_flat({1,2,3,4,5,6});
    std::cout << my_matrix << std::endl;
    /* =>
        [
            1, 2, 3
            4, 5, 6
        ]
    */
    return 0;
}
```

## `vector<Matrix<T>> get_column_vectors()`
Retrieve the columns of the matrix as column vectors. The columns vectors are represented as matrices having a single column.

Example:
```cpp
#include "matrix.hpp"
#include <iostream>
int main() {
    Matrix<double> my_matrix(2,3);
    my_matrix.init_from_flat({1,2,3,4,5,6});
    for (const auto& vx : my_matrix.get_column_vectors())
        std::cout << vx << std::endl;
    /* =>
        [
            1
            4
        ]
        [
            2
            5
        ]
        [
            3
            6
        ]
    */
    return 0;
}
```

## `vector<Matrix<T>> get_non_pivot_columns()`
Retrieve the columns of the matrix that are non-pivot columns.

The column vectors are represented as matrices with a single column.

**Note:** The method assumes the matrix is already in RREF, otherwise incorrect results may be returned.

Example:
```cpp
#include "matrix.hpp"
#include <iostream>
int main() {
    Matrix<double> my_matrix(2,2);
    my_matrix.init_from_flat({1,2,0,0});
    for (const auto& vx : my_matrix.get_non_pivot_columns())
        std::cout << vx << std::endl;
    /* =>
        [
            2
            0
        ]
    */
    return 0;
}
```

## `vector<T> get_diagonal_elements()`
Return a list of the diagonal entries of the matrix.

Exceptions:
* `std::runtime_error` - in case the matrix is not square

Example:
```cpp
#include "matrix.hpp"
#include <iostream>
int main() {
    Matrix<double> my_matrix(2,2);
    my_matrix.init_from_flat({1,2,3,4});
    for (const auto& el : my_matrix.get_diagonal_elements())
        std::cout << el << ",";
    std::cout << std::endl;
    // => 1,4
    return 0;
}
```

## `vector<T> get_elements_flat()`
Retrieve the entries of the matrix as a flat list. The entries are retrieved from top left to bottom right.

Example:
```cpp
#include "matrix.hpp"
#include <iostream>
int main() {
    Matrix<double> my_matrix(2,2);
    my_matrix.init_from_flat({1,2,3,4});
    for (const auto& el : my_matrix.get_elements_flat())
        std::cout << el << ",";
    std::cout << std::endl;
    // => 1,2,3,4
    return 0;
}
```

## `init_from_columns(const vector<Matrix<T>>& cols)`
Initialize the entries of the matrix from the given list of columns vectors *cols*.

Each element of the list must have column size 1 and as many rows as the matrix itself.

Exceptions:
* `std::invalid_argument` - in case *cols* doesn't contain the same amount of vectors as the number of columns of the matrix. Or the dimensions of a column vector doesn't meet the above criteria.

Example:
```cpp
#include "matrix.hpp"
#include <iostream>
int main() {
    Matrix<double> my_matrix(2,2);
    Matrix<double> col1(2,1), col2(2,1);
    col1.init_from_flat({10, 20});
    col2.init_from_flat({25, 30});
    my_matrix.init_from_columns({col1, col2});
    std::cout << my_matrix << std::endl;
    /* =>
        [
            10, 25
            20, 30
        ]
    */
    return 0;
}
```

## `bool is_square()`
Returns true if the matrix is square (has the same number of rows as columns), otherwise false.

Example:
```cpp
#include "matrix.hpp"
#include <iostream>
int main() {
    Matrix<double> my_matrix(2,2);
    std::cout << my_matrix.is_square() << std::endl;
    // => 1
    return 0;
}
```

## `bool is_zero()`
Returns true if all the entries of the matrix are zero, otherwise false.

Example:
```cpp
#include "matrix.hpp"
#include <iostream>
int main() {
    Matrix<double> my_matrix(2,2);
    my_matrix.init_from_flat({0,0,0,0});
    std::cout << my_matrix.is_zero() << std::endl;
    // => 1
    return 0;
}
```

## `bool is_diagonal()`
Returns true if the matrix is square and all off-diagonal entries of the matrix are zero, otherwise false.

Example:
```cpp
#include "matrix.hpp"
#include <iostream>
int main() {
    Matrix<double> my_matrix(2,2);
    my_matrix.init_from_flat({1,0,0,1});
    std::cout << my_matrix.is_diagonal() << std::endl;
    // => 1
    return 0;
}
```

## `bool is_identity()`
Returns true if the matrix is square, all off-diagonal entries are zero and the diagonal entries are all 1, otherwise false.

Example:
```cpp
#include "matrix.hpp"
#include <iostream>
int main() {
    Matrix<double> my_matrix(2,2);
    my_matrix.init_from_flat({1,0,0,1});
    std::cout << my_matrix.is_identity() << std::endl;
    // => 1
    return 0;
}
```

## `bool is_lower_triangular()`
Returns true if the matrix is square and all entries above the main diagonal are zero, otherwise false.

Example:
```cpp
#include "matrix.hpp"
#include <iostream>
int main() {
    Matrix<double> my_matrix(2,2);
    my_matrix.init_from_flat({1,2,0,1});
    std::cout << my_matrix.is_lower_triangular() << std::endl;
    // => 0
    return 0;
}
```

## `bool is_upper_triangular()`
Returns true if the matrix is square and all entries below the main diagonal are zero, otherwise false.

Example:
```cpp
#include "matrix.hpp"
#include <iostream>
int main() {
    Matrix<double> my_matrix(2,2);
    my_matrix.init_from_flat({1,2,0,1});
    std::cout << my_matrix.is_upper_triangular() << std::endl;
    // => 1
    return 0;
}
```

## `Matrix<T> get_inverse()`
Returns the inverse of the matrix.

Example:
```cpp
#include "matrix.hpp"
#include <iostream>
int main() {
    Matrix<double> my_matrix(2,2);
    my_matrix.init_from_flat({1,2,3,4});
    std::cout << my_matrix.get_inverse() << std::endl;
    /* =>
        [
            -2, 1
            1.5, -0.5
        ]
    */
    return 0;
}
```

Exceptions:
* `std::runtime_error` - in case the matrix is non-square

## `T get_determinant()`
Returns the determinant of the matrix.

Exceptions:
* `std::runtime_error` - in case the matrix is non-square

Example:
```cpp
#include "matrix.hpp"
#include <iostream>
int main() {
    Matrix<double> my_matrix(2,2);
    my_matrix.init_from_flat({1,2,3,4});
    std::cout << my_matrix.get_determinant() << std::endl;
    // => -2
    return 0;
}
```


## `Matrix<T> transpose()`
Returns the transpose of the matrix (rows and columns get interchanged).

Example:
```cpp
#include "matrix.hpp"
#include <iostream>
int main() {
    Matrix<double> my_matrix(2,2);
    my_matrix.init_from_flat({1,2,3,4});
    std::cout << my_matrix.transpose() << std::endl;
    /* =>
        [
            1, 3
            2, 4
        ]
    */
    return 0;
}
```

## `void rref()`
Brings the matrix to row reduced echelon form.

**Note:** This method will alter the matrix it is called on.

Example:
```cpp
#include "matrix.hpp"
#include <iostream>
int main() {
    Matrix<double> my_matrix(4, 4);
    my_matrix.init_from_flat({1,3,5,9,1,3,1,7,4,3,9,7,5,2,0,9});
    std::cout << my_matrix.rref() << std::endl;
    /* =>
        [
            1, 0, 0, 0
            0, 1, -0, -0
            0, 0, 1, -0
            0, 0, 0, 1
        ]
    */
    return 0;
}
```

## `Matrix<T> pow(int exponent)`
Returns the matrix raised to the power of *exponent*.

Example:
```cpp
#include "matrix.hpp"
#include <iostream>
int main() {
    Matrix<double> my_matrix(4, 4);
    my_matrix.init_from_flat({1,3,5,9,1,3,1,7,4,3,9,7,5,2,0,9});
    std::cout << my_matrix.pow(5) << std::endl;
    /* =>
        [
            310881, 226490, 230384, 759077
            178875, 129708, 126590, 438051
            439549, 321022, 335778, 1.07011e+06
            245449, 177855, 173923, 600440
        ]
    */
    return 0;
}
```

## `static Matrix get_identity(const int dim)`
Return a new identity matrix, having *dim* rows and *dim* columns.

Example:
```cpp
#include "matrix.hpp"
#include <iostream>
int main() {
    std::cout << Matrix<double>::get_identity(3) << std::endl;
    /* =>
        [
            1, 0, 0
            0, 1, 0
            0, 0, 1
        ]
    */
    return 0;
}
```

## `Matrix& operator+=(const Matrix& right)`
Increments the matrix on the left hand side with the matrix on the right hand side.

Exceptions:
* `std::runtime_error` - in case the dimensions of the 2 matrices don't match

Example:
```cpp
#include "matrix.hpp"
#include <iostream>
int main() {
    Matrix<double> a = Matrix<double>::get_identity(3);
    a += a;
    std::cout << a << std::endl;
    /* =>
        [
            2, 0, 0
            0, 2, 0
            0, 0, 2
        ]
    */
    return 0;
}
```

## `friend Matrix operator+(Matrix left, const Matrix& right)`
Adds two matrices and returns the result

Exceptions:
* `std::runtime_error` - in case the dimensions of the 2 matrices don't match

Example:
```cpp
#include "matrix.hpp"
#include <iostream>
int main() {
    Matrix<double> a = Matrix<double>::get_identity(3);
    Matrix<double> b = Matrix<double>::get_identity(3);
    std::cout << a + b << std::endl;
    /* =>
        [
            2, 0, 0
            0, 2, 0
            0, 0, 2
        ]
    */
    return 0;
}
```

## `Matrix& operator-=(const Matrix& right)`
Decrements the matrix on the left hand side with the matrix on the right hand side.

Exceptions:
* `std::runtime_error` - in case the dimensions of the 2 matrices don't match

Example:
```cpp
#include "matrix.hpp"
#include <iostream>
int main() {
    Matrix<double> a = Matrix<double>::get_identity(3);
    a -= a;
    std::cout << a << std::endl;
    /* =>
        [
            0, 0, 0
            0, 0, 0
            0, 0, 0
        ]
    */
    return 0;
}
```


## `friend Matrix operator-(Matrix left, const Matrix& right)`
Subtracts two matrices and returns the result

Exceptions:
* `std::runtime_error` - in case the dimensions of the 2 matrices don't match

Example:
```cpp
#include "matrix.hpp"
#include <iostream>
int main() {
    Matrix<double> a = Matrix<double>::get_identity(3);
    Matrix<double> b = Matrix<double>::get_identity(3);
    std::cout << a - b << std::endl;
    /* =>
        [
            0, 0, 0
            0, 0, 0
            0, 0, 0
        ]
    */
    return 0;
}
```

## `Matrix& operator*=(const T right)`
Multiplies the current matrix by a scalar value.

Example:
```cpp
#include "matrix.hpp"
#include <iostream>
int main() {
    Matrix<double> a = Matrix<double>::get_identity(3);
    a *= 5;
    std::cout << a << std::endl;
    /* =>
        [
            5, 0, 0
            0, 5, 0
            0, 0, 5
        ]
    */
    return 0;
}
```

## `friend Matrix operator*(Matrix left, const T right)`
Multiply the matrix with the scalar from the right and return the result.

Example:
```cpp
#include "matrix.hpp"
#include <iostream>
int main() {
    Matrix<double> a = Matrix<double>::get_identity(3);
    std::cout << a * 5 << std::endl;
    /* =>
        [
            5, 0, 0
            0, 5, 0
            0, 0, 5
        ]
    */
    return 0;
}
```

## `friend Matrix operator*(const T left, Matrix right)`
Multiply the matrix with the scalar from the left and return the result.

Example:
```cpp
#include "matrix.hpp"
#include <iostream>
int main() {
    Matrix<double> a = Matrix<double>::get_identity(3);
    std::cout << 5 * a << std::endl;
    /* =>
        [
            5, 0, 0
            0, 5, 0
            0, 0, 5
        ]
    */
    return 0;
}
```

## `Matrix& operator*=(const Matrix& right)`
Multiply the current matrix with the matrix on the right.

Exceptions:
* `std::runtime_error` - in case the column count of the current matrix doesn't match the row count of the *right* matrix

Example:
```cpp
#include "matrix.hpp"
#include <iostream>
int main() {
    Matrix<double> a = Matrix<double>::get_identity(2);
    Matrix<double> b(2,2);
    b.init_from_flat({1,2,3,4});
    a *= b;
    std::cout << a << std::endl;
    /* =>
        [
            1, 2
            3, 4
        ]
    */
    return 0;
}
```

## `friend Matrix operator*(Matrix left, const Matrix& right)`
Multiply the *left* and the *right* matrix and return the result.

Exceptions:
* `std::runtime_error` - in case the column count of the *left* matrix doesn't match the row count of the *right* matrix

Example:
```cpp
#include "matrix.hpp"
#include <iostream>
int main() {
    Matrix<double> a = Matrix<double>::get_identity(2);
    Matrix<double> b(2,2);
    b.init_from_flat({1,2,3,4});
    std::cout << a * b << std::endl;
    /* =>
        [
            1, 2
            3, 4
        ]
    */
    return 0;
}
```

## `friend std::ostream& operator<<(std::ostream& os, const Matrix& obj)`
Print the matrix *obj* to the output stream *os*.

Example:
```cpp
#include "matrix.hpp"
#include <iostream>
int main() {
    Matrix<double> a(2,2);
    a.init_from_flat({1,2,3,4});
    std::cout << a << std::endl;
    /* =>
        [
            1, 2
            3, 4
        ]
    */
    return 0;
}
```

## `friend std::istream& operator>>(std::istream& is, Matrix& obj)`
Populate entries of matrix *obj* from the input stream *is*. The values from the input stream are fed into the matrix from the top left to the bottom right.

Example:
```cpp
#include "matrix.hpp"
#include <iostream>
int main() {
    Matrix<double> a(2,2);
    std::cin >> a;
    // <= 1 2 3 4

    std::cout << a << std::endl;
    /* =>
        [
            1, 2
            3, 4
        ]
    */
    return 0;
}
```

## `friend inline bool operator==(const Matrix& left, const Matrix& right)`
Return true if the *left* and *right* matrices are equal, otherwise false.

Equality is defined as having the same number of rows and columns, and matching elements.

Example:
```cpp
#include "matrix.hpp"
#include <iostream>
int main() {
    Matrix<double> a(2,2), b(2,2);
    a.init_from_flat({1,2,3,4});
    b.init_from_flat({1,2,3,4});

    std::cout << a == b << std::endl;
    // => 1
    return 0;
}
```