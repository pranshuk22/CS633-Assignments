# Assignment 1

## Description

MPI program implementing distance-based data exchange using `MPI_Send` and `MPI_Recv`.
Processes communicate with ranks at distances D1 and D2 over T iterations.

## Compilation

```bash
mpicc src.c -lm -o src
```

## Execution

```bash
mpirun -np P ./src M D1 D2 T seed
```

## Output

```plaintext
<maximumD1> <maximumD2> <time>
```

## Notes

* Blocking communication only
* Experiments performed for multiple process counts and data sizes
* Results analyzed using boxplots
