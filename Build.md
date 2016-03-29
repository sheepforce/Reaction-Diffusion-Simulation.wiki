# Prerequireties

For building this project you will need the following

* gfortran (tested with 4.8)
* OpenMP 
* make
* git
* OpenMPI (tested with 1.6 and 1.10)

For Debian systems this can be installed by

    aptitude install gfortran openmpi-bin libopenmpi-dev libgomp1 git make

# Code Structure

The fortran code is written in Fortran 90. `.f90` is the source file, `.fh` is a header file, that should be used by calling programs to include type declarations.

* **pipe_3devolve** numeric part, solving the differential equations for time evolution of concentrations in the pipe
    * **pipe_3devolve.f90** main subroutine, that is called to solve the system
    * **rks_solv.f90** subroutine, that solves only the reaction kinetics for estimating necessary integration time
    * **reform_conc.f90** converters for the binary array output to ASCII formats
    * **Makefile** GnuMakefile

# Building

For building go to pipe_3devolve and edit the `Makefile` to fit your needs.

    # Fortran Compiler, possible options:
    FC		= mpif90
    #FC		= gfortran

Uncomment `gfortran` and comment `mpif90` if you do not want to build with MPI parallelization.

If MPI parallelization shall be used also uncomment

    #FPPOPTIONS	= -DopenMPI		# use MPI parallelization

After done editing the `Makefile` save and type `make all`