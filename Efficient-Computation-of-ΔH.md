In some of the codes, the computation of ΔH is not done very efficiently. In most cases the implementation looks as follows:

- A full copy of the lattice is made.
- A spin is flipped in the copy.
- The total energy of the old lattice is computed.
- The total energy of the new lattice is computed.
- If the energy change is accepted (Metropolis), the old lattice is overwritten with the new lattice.

The problem with this is that you are doing unnecessary work. Also your code will scale with O(L^4) instead of O(L^2), which is the complexity of a full Metropolis sweep.

There is a more efficient way to compute ΔH. Let's start with the following lattice:

    … … … … …
    … ↑ ↓ ↑ …
    … ↑ ↓ ↑ …
    … ↓ ↑ ↑ …
    … … … … …

We have only shown a a single spin (center) with its neighbors. We want to see
what happens if we flip this center spin. The energy that is contributed by
this spin are the four bonds to its neighbors. These compute as follows:

    E = - J * ↓ * (↓ + ↑ + ↑ + ↑) .

Writing it with `↑ = 1` and `↓ = -1` gives

    E = - J * (-1) * (-1 + 1 + 1 + 1)
      = 2 J .

When we flip the spin, the sign of the center spin changes. Therefore the change in energy is given by:

    E_old = E
    E_new = - E_old
    ΔH = E_new - E_old = - 2 E .

This way you can compute ΔH by just looking a five elements in your lattice. Also you don't have to make a copy of the lattice, you can just check whether the spin flip will be accepted before actually doing it.