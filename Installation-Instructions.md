The following installation instructions assume a Linux or WSL operating system.
The options below include the installation of a custom setup for Firedrake and PETSc from either a shell script or a Docker image.
If Firedrake is already installed, please see the section on [installing individual packages](#installing-individual-packages).

## Shell script

Firedrake, along with PETSc, is required by Animate, Goalie, and Movement. It is available for installation via one of two shell scripts.

### Default approach

The first uses the default MPI packages found in the path:
```
curl -O https://raw.githubusercontent.com/mesh-adaptation/mesh-adaptation-docs/main/install/install_firedrake.sh
curl -O https://raw.githubusercontent.com/mesh-adaptation/mesh-adaptation-docs/main/install/petsc_options.txt
source install_firedrake.sh
```

### Approach with custom MPI

The second allows customisation of the MPI packages by editing the associated shell script:
```
curl -O https://raw.githubusercontent.com/mesh-adaptation/mesh-adaptation-docs/main/install/install_firedrake_custom_mpi.sh
vim install_firedrake_custom_mpi.sh # make the desired edits
curl -O https://raw.githubusercontent.com/mesh-adaptation/mesh-adaptation-docs/main/install/petsc_options.txt
source install_firedrake_custom_mpi.sh
```

## Installing individual packages

Suppose we want to install just one of Animate, Goalie, or Movement. Denoting the package of interest by `<PACKAGE>`, there are two options.

### Cloning via HTTPS

```
git clone https://github.com/mesh-adaptation/<PACKAGE>.git
cd <PACKAGE>
make install
```

### Cloning via SSH

```
git@github.com:mesh-adaptation/<PACKAGE>.git
cd <PACKAGE>
make install
```