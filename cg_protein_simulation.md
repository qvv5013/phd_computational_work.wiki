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
An example is 2ww4, from JACS 2020- this protein contains 283 residues and is two-domain proteins. Domain 1: 1-164 and domain 2: 165-283
scale factor:
Domain 1: 1.114 (alpha-beta class)
Domain 2: 1.114 (alpha-beta class)
Interface: 2.124 (for the interaction between two domains)

Prepare control.ctrl file:
```
pdbfile = 2ww4_native.pdb
potential_name = bt
casm = 0
domain_file = domain_def.dat
```
domain_def.dat:
```
domain = 1-164
domain = 165-283
scale factor = 1.114
scale factor = 1.114
scale factor = 2.124
```
For more information, [check this](https://github.com/obrien-lab/cg_simtk_protein_folding/wiki/create_cg_protein_model.py).
Then run the command to generate the model:
`create_cg_protein_model.py -f control.ctrl`