For your 2D lattice, it is best to have a data structure that supports you with the operations that you want to perform. We will present a new examples in commonly used programming languages.

# R

This is easy. Just use `matrix`:

```R
L <- 8
lattice <- matrix(-1, nrow = L, ncol = L)
```

Now you can write `lattice[i, j]` to get a particular element in your lattice. Beware that R is 1-indexed, so indices have to be in the interval “[1, L]”.

# C++

You can use `std::vector<std::vector<int>> lattice` for your lattice. Then you can also do `lattice[i][j]`, but you first have to resize all the inner vectors:

```cpp
int const L = 8;
std::vector<std::vector<int>> lattice(8);
for (auto &row : lattice) {
  row.resize(L);
}
```

One can write a small class in C++ that allows you to directly generate a square lattice:

```cpp
/**
  Data structure that holds a spin lattice.
  */
class Lattice {
public:
  using Spin = int8_t;

  Lattice(int const size) : size_(size), data_(size * size) {}

  /**
    Retrieve a single spin without periodic boundary conditions.
    */
  Spin &operator()(int const x, int const y) {
    return data_[y * size_ + x];
  }

  // Same, just for `Lattice const` types. You can probably do without this
  // additional overload.
  Spin const &operator()(int const x, int const y) const {
    return data_[y * size_ + x];
  }

  int size() const { return size_; }

private:
  int size_;
  std::vector<Spin> data_;
};
```

Unfortunately the `operator[]` does not allow multiple arguments, therefore we needed to use the `operator()` for indexing. Use this class as follows:

```cpp
int const L = 8;
Lattice lattice(L);
```

Then you access the elements with `lattice(i, j)`.

To incorporate periodic boundary conditions you can use the following access functions:

```cpp
/**
  Fast modulo function that just wraps once.
  */
int fastmod(int const x, int const n) {
  if (x > 0) {
    if (x < n) {
      return x;
    } else {
      return x - n;
    }
  } else {
    return x + n;
  }
}

/**
  Access function with periodic boundary conditions.

  This is _outside_ of the `Lattice` class because we can achieve what we want
  with the public API of the `Lattice` class. No need to make this a member
  function. This will keep the class small and lean.
  */
Lattice::Spin &
get_wrap(Lattice &lattice, int const x, int const y) {
  auto const size = lattice.size();
  return lattice(fastmod(x, size), fastmod(y, size));
}

// Same, just for `Lattice const` types. You can probably do without this
// additional overload.
Lattice::Spin const &
get_wrap(Lattice const &lattice, int const x, int const y) {
  auto const size = lattice.size();
  return lattice(fastmod(x, size), fastmod(y, size));
}
```

A nice side-effect is that all your data is linear in memory. This will aid the hardware (the prefetcher in particular) and improve performance a little bit. Also it is easier for you to manage within your code.

# C

If you have chosen C, you cannot use the class with its nice constructor and compiler generated constructor. But one can do the same thing in spirit using the following code:

```c
#include <stdint.h>
#include <stdlib.h>

typedef int8_t Spin;

typedef struct {
  Spin *data;
  int height;
  int width;
} Lattice;

/**
  Creates a new lattice with given size.
  */
Lattice make_lattice(int const height, int const width) {
  Lattice l = {malloc(sizeof(Spin) * height * width), height, width};
  return l;
}

/**
  Frees the memory associated with a lattice.

  Calling it on a free'd lattice has no effect.
  */
void free_lattice(Lattice *const lattice) {
  free(lattice->data);
  lattice->data = NULL;
}

/**
  Retrieve a spin value from the lattice.
  */
Spin lattice_get(Lattice const *const lattice, int const i, int const j) {
  return lattice->data[j * lattice->width + i];
}

/**
  Set a spin value in the lattice.
  */
void lattice_set(Lattice *const lattice, int const i, int const j, Spin const val) {
  lattice->data[j * lattice->width + i] = val;
}
```

You can use this in your program like this:

```c
int const L = 8;
Lattice lattice = make_lattice(L, L);

// Code that does something with `lattice.

free_lattice(&lattice);
```

In order to get the value of an element, you write `lattice_get(&lattice, i, j)` and in order to update a value to `-1` you write `lattice_set(&lattice, i, j, -1)`.

This can be embellished with a `lattice_get_wrap` function that applies the periodic boundary conditions before calling `lattice_get`.

Another word of warning:

The stack space is limited, therefore you will get a segmentation fault with large static arrays. So the following will likely *not* work:

```cpp
#define LEN 128

int lattice[LEN][LEN];
```

Therefore one should rather use `malloc`, even though this comes with a lot of additional trouble in C.

# Python

Use a NumPy array, these are easier to work with than nested `list` instances.