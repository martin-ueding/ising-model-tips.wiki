R has vectors and matrices as first-class data types. Incidentally, there is no scalar (single number) data type in R, these are just length 1 vectors. The whole language is tailored for these operations, freeing you from writing `for` loops all the time.

Especially if you come from a language like C, where there are only scalar data types and arrays have to be managed manually, this is a big change.

Say you want to initialize a matrix with all `-1` in order to have a “cold start” in your simulation. You might write the following:

```R
init.cold <- function (mat) {
  for (i in 1:dim_N) {
    for (j in 1:dim_N) {
      mat[i, j] = -1
    }
  }
  return(mat)
}
```

This can be written more compact like so:

```R
init.cold <- function () {
  matrix(-1, ncol = dim_N, nrow = dim_N)
}
```

Just use the `matrix` function to create a matrix of all ones. The return value is implicitly the last evaluated thing in a function, so one does not even need the `return` there.

Another example is the creation of a “hot start” matrix

```R
init.hot <- function (mat) {
  for (i in 1:dim_N){
    for( j in 1:dim_N){
      if (runif(n = 1, min = -1, max = 1) >= 0) {
        mat[i, j] <- 1
      } else{
        mat[i, j] <- -1
      }
    }
  }
  return(mat)
}
```

Instead you can use the `sample` function with `replace = TRUE` in order to get a sufficient numbers of random samples. Then with the `matrix` function this is *reshaped* as a matrix.

```R
init.hot <- function () {
  matrix(sample(c(-1, 1), dim_N^2, replace = TRUE), ncol = 10)
}
```

The `sample` function also has a parameter `prob` such that you can created lattices that are “mostly spin up” or the like.

Over time you will get a good feeling of these data structures and start to think about the algorithms more and more in terms of whole matrices and not just in terms of indices. Then R will become even more powerful 😄.