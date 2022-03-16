software required:
*  anaconda
*  OpenMM: conda install -c conda-forge openmm
* Parmed: conda install -c conda-forge parmed

download Yang's code into $HOME/programs/:
* cg_simtk_protein_folding 
* software_for_cg_modeling

Give permission to all files in these folder: `chmod -R +x FOLDER`
Then, add the following to .bashrc:

```
# software for CG modelling
# /home/qvuvan/programs/software_for_cg_modeling/
export CG_MODEL_HOME=~/programs/software_for_cg_modeling
export c35b5_dhdwp="$CG_MODEL_HOME/charmm/executables/c35b5_deby_doubang_pull/charmm";
# cp /home/qvuvan/programs/software_for_cg_modeling/charmm/executables/c35b5_deby_doubang_pull/lib/libgfortran.so.1 /usr/lib/
alias c35b5_dhdwp='$c35b5_dhdwp'

export shared_files="$CG_MODEL_HOME/shared_files";
export mmtsbdir="$CG_MODEL_HOME/mmtsb2.0"
export PATH=${PATH}:$CG_MODEL_HOME/perl/rex_simulations/:$CG_MODEL_HOME/perl:$CG_MODEL_HOME/perl/cg_model/:$CG_MODEL_HOME/perl/swarm/:$CG_MODEL_HOME/perl/wham_code/:$CG_MODEL_HOME/fortran/:$CG_MODEL_HOME/stride:$mmtsbdir/bin:$mmtsbdir/perl
# codes for entanglement project
export PATH=${PATH}:~/programs/cg_simtk_protein_folding/CG_protein_parameterization/
export PATH=${PATH}:~/programs/cg_simtk_protein_folding/Analysis_protocol/

```
