NOTE that the version with `cg` stands for both CPU and GPU.
If using GPU, an only a single node can be used, do not specify --ntasks-per-node, #node
Slurm script to run gromacs on GPU:

```
#!/bin/bash
#SBATCH -J NVT_6
#SBATCH --time=72:00:00
#SBATCH -A plgribo3gpu
#SBATCH --gres=gpu
#SBATCH -p plgrid-gpu
#SBATCH --output=output.out
#SBATCH --error=error.err

cd $SLURM_SUBMIT_DIR
srun /bin/hostname
module load plgrid/apps/gromacs/2018

mpiexec gmx_mpi mdrun -deffnm nvt

```


Script to run on CPU:
```
#!/bin/bash -l
#SBATCH -J NVT_6
#SBATCH -N 2
#SBATCH --ntasks-per-node=24
#SBATCH --mem-per-cpu=5GB
#SBATCH --time=72:00:00
#SBATCH -A plgribo3
#SBATCH -p plgrid
#SBATCH --output=output.out
#SBATCH --error=error.err
cd $SLURM_SUBMIT_DIR
srun /bin/hostname
module load plgrid/apps/gromacs/2018.8
mpiexec gmx_mpi mdrun -deffnm nvt
```