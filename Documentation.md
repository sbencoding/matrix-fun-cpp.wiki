# Matrix
include: `matrix.hpp`

Defines the basic matrix data structure and simple matrix operations.

## `Matrix<T>(const int m, const int n)`
Create a new matrix with *m* rows and *n* columns.

Exceptions:
* `std::invalid_argument` - in case when *m* and/or *n* is non-positive.

## `Matrix<T>(vector<vector<T>> input)`
Create a new matrix with with entries from *input*.
The size of the matrix is inferred from the size of the 2D vector.

## `int get_rows()`
Get the number of rows of the matrix.

## `int get_columns()`
Get the number of columns of the matrix.

## `void init_from_flat(const vector<T>& flat)`
Initialize the matrix entries from the given *flat* vector.
The entries of the matrix are inserted from top left to bottom right, taking the next element from the flat list each time.

Exceptions:
* `std::invalid_argument` - in case number of elements in the flat list doesn't match number of entries of the matrix.

## `vector<Matrix<T>> get_column_vectors()`
Retrieve the columns of the matrix as column vectors. The columns vectors are represented as matrices having a single column.

## `vector<Matrix<T>> get_non_pivot_columns()`
Retrieve the columns of the matrix that are non-pivot columns.

The column vectors are represented as matrices with a single column.

**Note:** The method assumes the matrix is already in RREF, otherwise incorrect results may be returned.

## `vector<T> get_diagonal_elements()`
Return a list of the diagonal entries of the matrix.

Exceptions:
* `std::runtime_error` - in case the matrix is not square

## `vector<T> get_elements_flat()`
Retrieve the entries of the matrix as a flat list. The entries are retrieved from top left to bottom right.


## `init_from_columns(const vector<Matrix<T>>& cols)`
Initialize the entries of the matrix from the given list of columns vectors *cols*.

Each element of the list must have column size 1 and as many rows as the matrix itself.

Exceptions:
* `std::invalid_argument` - in case *cols* doesn't contain the same amount of vectors as the number of columns of the matrix. Or the dimensions of a column vector doesn't meet the above criteria.

## `bool is_square()`
Returns true if the matrix is square (has the same number of rows as columns), otherwise false.

## `bool is_zero()`
Returns true if all the entries of the matrix are zero, otherwise false.

## `bool is_diagonal()`
Returns true if the matrix is square and all off-diagonal entries of the matrix are zero, otherwise false.

## `bool is_identity()`
Returns true if the matrix is square, all off-diagonal entries are zero and the diagonal entries are all 1, otherwise false.

## `bool is_lower_triangular()`
Returns true if the matrix is square and all entries above the main diagonal are zero, otherwise false.

## `bool is_upper_triangular()`
Returns true if the matrix is square and all entries below the main diagonal are zero, otherwise false.

## `Matrix<T> get_inverse()`
Returns the inverse of the matrix.

Exceptions:
* `std::runtime_error` - in case the matrix is non-square

## `T get_determinant()`
Returns the determinant of the matrix.

Exceptions:
* `std::runtime_error` - in case the matrix is non-square

## `Matrix<T> transpose()`
Returns the transpose of the matrix (rows and columns get interchanged).

## `void rref()`
Brings the matrix to row reduced echelon form.

**Note:** This method will alter the matrix it is called on.

## `Matrix<T> pow(int exponent)`
Returns the matrix raised to the power of *exponent*.

## `static Matrix get_identity(const int dim)`
Return a new identity matrix, having *dim* rows and *dim* columns.

## `Matrix& operator+=(const Matrix& right)`
Increments the matrix on the left hand side with the matrix on the right hand side.

Exceptions:
* `std::runtime_error` - in case the dimensions of the 2 matrices don't match

## `friend Matrix operator+(Matrix left, const Matrix& right)`
Adds two matrices and returns the result

Exceptions:
* `std::runtime_error` - in case the dimensions of the 2 matrices don't match

## `Matrix& operator-=(const Matrix& right)`
Decrements the matrix on the left hand side with the matrix on the right hand side.

Exceptions:
* `std::runtime_error` - in case the dimensions of the 2 matrices don't match

## `friend Matrix operator-(Matrix left, const Matrix& right)`
Subtracts two matrices and returns the result

Exceptions:
* `std::runtime_error` - in case the dimensions of the 2 matrices don't match

## `Matrix& operator*=(const T right)`
Multiplies the current matrix by a scalar value.

## `friend Matrix operator*(Matrix left, const T right)`
Multiply the matrix with the scalar from the right and return the result.

## `friend Matrix operator*(const T left, Matrix right)`
Multiply the matrix with the scalar from the left and return the result.

## `Matrix& operator*=(const Matrix& right)`
Multiply the current matrix with the matrix on the right.

Exceptions:
* `std::runtime_error` - in case the column count of the current matrix doesn't match the row count of the *right* matrix

## `friend Matrix operator*(Matrix left, const Matrix& right)`
Multiply the *left* and the *right* matrix and return the result.

Exceptions:
* `std::runtime_error` - in case the column count of the *left* matrix doesn't match the row count of the *right* matrix

## `friend std::ostream& operator<<(std::ostream& os, const Matrix& obj)`
Print the matrix *obj* to the output stream *os*.

## `friend std::istream& operator>>(std::istream& is, Matrix& obj)`
Populate entries of matrix *obj* from the input stream *is*. The values from the input stream are fed into the matrix from the top left to the bottom right.

## `friend inline bool operator==(const Matrix& left, const Matrix& right)`
Return true if the *left* and *right* matrices are equal, otherwise false.

Equality is defined as having the same number of rows and columns, and matching elements.