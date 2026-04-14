# Assignment 2

## Description

MPI-based 3D stencil computation with halo exchange over a px × py × pz process grid.
Includes isovalue counting across T iterations.

## Compilation

```bash
mpicc src.c -o src
```

## Execution

```bash
mpirun -np P ./src d ppn px py pz nx ny nz T seed F isovalue
```

## Output

* T lines of isovalue counts per field
* Final line: execution time

## Notes

* Uses non-blocking communication
* Experiments conducted for multiple grid sizes and process counts
* Performance evaluated using boxplots
