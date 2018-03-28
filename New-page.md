====== Compiling GOTM-GETM NWES setup using gcc ======


----


=== Directories for standalone GETM for the NWES setup ===

<code>
/gpfs/home/dtc13fpu/
~/GETM_ERSEM_SOURCES/standalone_getm/gotm-4.1.0.Piet.uncouple
~/GETM_ERSEM_SOURCES/standalone_getm/getm-2.2.2.uncouple
~/GETM_ERSEM_SETUPS/north_west_european_shelf_hpc
~/GETM_ERSEM_SETUPS/Rules.make
</code>

See transposed setup here:

<code>
/gpfs/home/uck09rvu/GETM_ERSEM_SETUPS/north_west_european_shelf_hpc/
</code>

Also needed:

Up to date version of GOTM/gui.py/ because older versions use deprecated matplotlib.numerix (matlotlib <0.98).

GOTM schemas. Either uptodate GOTM/schema or older version below

  /gpfs/home/dtc13fpu/GETM_SOURCES/getm-git/schemas
  
  git clone https://github.com/BoldingBruggeman/editscenario.git
  
  rsync -a ~/../dtc13fpu/GETM_SOURCES/getm-git/schemas ~/GETM_ERSEM_SOURCES/
  

=== Modules used ===

<code>
. /etc/profile.d/modules.sh
module purge

module load gcc/4.9.3
module load netcdf/4.4.1/gcc
module load netcdf-fortran/4.4.4/gcc
module load mpi/openmpi/2.1.0/gcc/mellanox

module load python/anaconda/2.4.0/2.7
</code>

=== Modifications required in GOTM ===

Modify Rules_make as folows

<code>  
ifdef HDF5_DIR
INCDIRS         += -I$(HDF5_DIR)/include
LINKDIRS        += -L$(HDF5_DIR)/lib
HDF5LIB         = -L$(HDF5_DIR)/lib -lhdf5_hl -lhdf5
else
HDF5LIB         = -lhdf5_hl -lhdf5 -lz
endif
</code>

=== Compile GOTM ===

This will generate the static libraries (.a) in $GOTDMDIR/lib/ and a binary for running GORM standalone in $GOTDMDIR/bin/.

<code>
cd ~/GOTM/gotm-git/src
source /gpfs/home/uck09rvu/GETM_ERSEM_SETUPS/north_west_european_shelf_hpc/setup_env.sh
make distclean
make
</code>


The setup_env.sh file modifies the environment both for GOTM and GETM compilation and running:

<code>
#!/bin/sh

. /etc/profile.d/modules.sh
module purge

#for gcc
module load gcc/4.9.3
module load netcdf/4.4.1/gcc
module load netcdf-fortran/4.4.4/gcc
module load mpi/openmpi/2.1.0/gcc/mellanox

# For compilation of GOTM and GETM
export FORTRAN_COMPILER="GFORTRAN"
export GETM_PARALLEL=true
export NETCDF_VERSION="NETCDF4"

#for gfortran
export NETCDFHOME="/gpfs/software/netcdf-fortran/4.4.4/gcc/"
export NETCDFINC="/gpfs/software/netcdf-fortran/4.4.4/gcc/include/"
export HDF5_DIR="/gpfs/software/hdf5/1.8.17/gcc/"

export NETCDFLIBNAME=$NETCDFHOME/lib/libnetcdf.a

export GOTMDIR="$HOME/GETM_ERSEM_SOURCES/standalone_getm/gotm-4.1.0.Piet.uncouple"
export GETMDIR="$HOME/GETM_ERSEM_SOURCES/standalone_getm/getm-2.2.2.uncouple"
export GOTMGUIDIR="$HOME/GOTM/gotm-git/gui.py"

unset FC # this is necessary otherwise Rules.make cant modify
unset LDFLAGS # if set in netcdf and hdf modules cant be modi
export COMPILATION_MODE="production"
export MPI="OPENMPI"

export configurations="20x20"
set -- $configurations
export conf=$1  # use first configuration as the one to run

export compression=False

</code>

=== Modifications required in GETM ===

<code>
  $GETMDIR/src/ncdf/init_grid_ncdf.F90
  use ncdf_common, only: set_attributes
</code>
  
In Rules.make   replace

<code>
TESTLIB        = -L/gpfs/grace/netcdf-4.1.1/intel/lib -lnetcdf -L/gpfs/grace/hdf5-1.8.5-p1//lib -lhdf5_hl -lhdf5 -lz
</code>

with

<code>
TESTLIB       = $(shell nf-config --flibs)
</code>  


=== NOTE ===
Couldn't use ifort as the only netcdf-fortran module is broken:

<code>
module show netcdf-fortran/4.4.2/intel
-------------------------------------------------------------------
/gpfs/software/modules/env/netcdf-fortran/4.4.2/intel:

module-whatis    NetCDF 4.3.3.1 Intel build
prepend-path     PATH /gpfs/software/netcdf/intel/4.3.3.1/bin
prepend-path     LD_LIBRARY_PATH /gpfs/software/netcdf/intel/4.3.3.1/lib
prepend-path     MANPATH /gpfs/software/netcdf/intel/4.3.3.1/share/man
prepend-path     PKG_CONFIG_PATH /gpfs/software/netcdf/intel/4.3.3.1/lib/pkgconfig
module           add netcdf/4.3.3.1/intel
-------------------------------------------------------------------
</code>


=== Configuration 100x100 n=15 ===

I have compiled and run this configuration for a cold start by setting BASE_1=1 in run_all.bsub and manually linking the 2d boundary file:

  $ ln -s boundary/tides.1973-01-01_1981-01-010.4.nc bdy_2d.nc
  
Processes crashed here:

<code>
==> /gpfs/scratchenv/uck09rvu/active_runs/out_nwes_getm/north_west_european_shelf_hpc/100x100/log/base_1/north_west_european_shelf_hpc.013.stderr <==
    WARNING NaN sweeping not OK with this compiler and/or compile settings
            calc_mean_fields(): initialising variables
    16:20:07.327 n=         100
 ------------------------------------------------------------------------
 Cleaning up....
 ------------------------------------------------------------------------
        Calculating residual currents
        Saving hotstart file #            1  as /gpfs/scratchenv/uck09rvu/active_runs/out_nwes_getm/north_west_european_shelf_hpc/100x100/base_1/restart.013.out
            : saving mean fields ....
 FATAL ERROR: save_2d_ncdf: NetCDF: Index exceeds dimension bound

</code>

=== Configuration 20x20 n=260 ===



----


====== Compiling GOTM-GETM NWES setup using ifort ======