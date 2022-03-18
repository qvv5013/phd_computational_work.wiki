software required:
*  anaconda
*  OpenMM: conda install -c conda-forge openmm
* Parmed: conda install -c conda-forge parmed

download Yang's code into $HOME/programs/:
* cg_simtk_protein_folding 
* software_for_cg_modeling

Give permission to all files in these folders: `chmod -R +x FOLDER`.
Then, add the following to .bashrc:

```
# software for CG modelling
# /home/qvuvan/programs/software_for_cg_modeling/
export CG_MODEL_HOME=~/programs/software_for_cg_modeling
export c35b5_dhdwp="$CG_MODEL_HOME/charmm/executables/c35b5_deby_doubang_pull/charmm";
alias c35b5_dhdwp='$c35b5_dhdwp'

export shared_files="$CG_MODEL_HOME/shared_files";
export mmtsbdir="$CG_MODEL_HOME/mmtsb2.0"
export PATH=${PATH}:$CG_MODEL_HOME/perl/rex_simulations/:$CG_MODEL_HOME/perl:$CG_MODEL_HOME/perl/cg_model/:$CG_MODEL_HOME/perl/swarm/:$CG_MODEL_HOME/perl/wham_code/:$CG_MODEL_HOME/fortran/:$CG_MODEL_HOME/stride:$mmtsbdir/bin:$mmtsbdir/perl
# codes for entanglement project
export PATH=${PATH}:~/programs/cg_simtk_protein_folding/CG_protein_parameterization/
export PATH=${PATH}:~/programs/cg_simtk_protein_folding/Analysis_protocol/

```

# Procedure to perform CG simulation:
1. scan for nscal value: opt_nscal.pl ([more here](https://github.com/obrien-lab/cg_simtk_protein_folding/wiki/opt_nscal.pl))
* input: native structure of the protein. Note that Histidine must name HIS, O and OXT are the name of Oxygen atoms of the C-terminal (not OT1, OT2 or something else)
* domain.dat: domain definition from CATH database
* command: `opt_nscal.pl -i 2ww4_native.pdb -d domain.dat -n 2`

This will run 10 trajectories, each trajectory use 2 cores

2. Create the CG model:
* Generate .psf, .top, .cor and .prm file that can be used for MD simulations.