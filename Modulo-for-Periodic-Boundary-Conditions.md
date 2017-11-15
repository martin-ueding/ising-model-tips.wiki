Another thing that I would like to suggest is the use of the modulo operator for the periodic boundary conditions. This is much easier than using `if` statements to check whether one has reached the boundary.

The modulo operation gives the [remainder](https://en.wikipedia.org/wiki/Remainder) from integer division. So you can say that “25 = 3 * 8 + 1”. When doing “25 mod 8”, we get 1. Having a lattice extent “L = 8” in a concrete example, we can wrap around the boundary with this by just doing “(x + 1) mod L“.

There are 0-indexed and 1-indexed languages, the former is C, C++ and Python, the latter is R and FORTRAN. Therefore one has to be a bit careful.

# C++

C and C++ are 0-indexed, so the prescription `(x + 1) % L` directly gives the correct result. When we are at the right boundary we have `x == L - 1`, so `x + 1 == L` and `L % L == 0` wraps around to the left side.

With negative numbers, however, it is a slight pain. See the following program:

```cpp
#include <iostream>

int main(int argc, char **argv) {
  std::cout << (8 % 8) << std::endl;
  std::cout << (-1 % 8) << std::endl;
}
```

It outputs:

    1
    -1

We would much rather have 7 in the last example. This can be solved by doing `(x - 1 + L) % L` in these cases.

Alternatively one can write a simple function that does this wrapping:

```cpp
inline int wrap(int const x, int const size) {
  if (0 <= x && x < size) {
    return x;
  }
  if (x < 0) {
    return x + size;
  } else {
    return x - size;
  }
}
```

# R

R is 1-indexed, so one has to do some extra shifting in order to get it right. Basically we can use the modulo operator `%%` to wrap around for us. On a lattice with L = 8, we want indices from 1 to 8. The neighbors to either side have index -1 and 9, so we want to wrap those to 8 and 1, respectively. The plain modulo operator `%%` does not suffice:

```R
> dim <- 8
> 0:9 %% dim
[1] 0 1 2 3 4 5 6 7 0 1
```
But when we shift by -1 before the modulo and +1 afterwards, it works out:

```R
> periodic <- function (i) { (i - 1) %% dim + 1 }
> periodic(1:8)
[1] 1 2 3 4 5 6 7 8
> periodic(0:9)
[1] 8 1 2 3 4 5 6 7 8 1
```

This function will make wrapping around much easier.

# Python

Python is a 0-indexed language but the modulo operation always returns a positive number. So when you do the following, you will get `7`:

```python
L = 8
-1 % L
```