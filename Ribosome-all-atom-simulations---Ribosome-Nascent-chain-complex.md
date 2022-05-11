# Preparation:
```
copy forcefield folder and residuetypes.dat into the working directory
List of files and folders:
1. forcefield
2. residuetypes.dat ( which has been modified to change NLE to protein)
3. 1_gmx.sh 
4. 2_gen_posre_out.py
```
change PDB input name in 1_gmx to correct file name.

# 1: generate gro file
`1_gmx.sh`

# 2: Generate position restrait
generate position restraint for the outer region of the ribosome, all heavy atoms are not within R=25A, force constant =10.000 kj/mol/nm^2
`python 2_gen_posre_out.py`

################################################################################################
 then add position restraint of C-terminal of the nascent chain
 In MD simulation, remember to add the restraint C terminal of Villin (residue 35-CA)
 in posre_out.itp
```
; restraint C-terminal (CA of PHE35 in vilin) 
 25880     1  10000  10000  10000
```
## 3: edit topol.top to include posre_out.itp for MD
```
#ifdef POSRES_OUT
#include "posre_out.itp"
#endif
```
## 4. generate new box with buffer 1.0nm, center the system:
`gmx editconf -f conf.gro -o newbox.gro -c -d 1.0 `
# 5.  make x-direction extend 2nm further in case villin extended:then add 2nm more in X direction
`cp newbox.gro newbox_extend.gro && vim newbox_extend.gro `

# 6. solvate the box:
`gmx solvate -cp newbox_extend.gro -cs spc216.gro -p topol.top -o solv.gro`
# 7. adding Ions:
```
cp ../mdp/ions.mdp . && gmx grompp -f ions.mdp -c solv.gro -p topol.top -o ions.tpr
echo -e "14" | gmx genion -s ions.tpr -o solv_KCL.gro -p topol.top -pname K -nname CL -neutral -conc 0.15
gmx grompp -f ions.mdp -c solv_KCL.gro -p topol.top -o ions.tpr
echo -e "16" | gmx genion -s ions.tpr -o solv_ions.gro -p topol.top -pname MG -nname CL -pq 2 -conc 0.007
```


# 8. EM
```
mkdir em && cp ../mdp/minim.mdp em && gmx grompp -f em/minim.mdp -c solv_ions.gro -r solv_ions.gro  -p topol.top -o em/em.tpr
cd em/ && gmx mdrun -v -deffnm em 
```
# make index file:
```
gmx make_ndx -f em/em.gro -o index.ndx
echo -e "1|5\nname 24 RNC\nq\n" | 
r 1038-1072
name 25 villin
```
# 9. NVT
```
mkdir nvt && cp ../mdp/nvt.mdp nvt && cp ../mdp/job_nvt.sh nvt
gmx grompp -f nvt/nvt.mdp -c em/em.gro -r em/em.gro -n index.ndx -p topol.top -o nvt/nvt.tpr
```
# 10. NPT (remember to check the pressure of the last frame)
```
mkdir npt && cp ../mdp/npt.mdp npt && cp ../mdp/job_npt_gpu.sh npt
gmx grompp -f npt/npt.mdp -c nvt/nvt.gro -r nvt/nvt.gro -t nvt/nvt.cpt -n index.ndx -p topol.top -o npt/npt.tpr
```
# 11: MD (NVT ensemble)
```
mkdir md && cp ../mdp/md.mdp md && cp ../mdp/job_md.sh md
gmx grompp -f md/md.mdp -c npt/npt.gro -r npt/npt.gro -t npt/npt.cpt -n index.ndx -p topol.top -o md/md.tpr
```
# 12: restart production run if not finish
`cp ../mdp/job_md_restart.sh md/`

# restart after terminated
` mpiexec gmx_mpi mdrun -s md1.tpr -deffnm md1 -cpi md1.cpt`

# MD2
```
mkdir md2 && cp md1/md.mdp md2/ && cp md1/job_md.sh md2/ && cp md1/job_md_restart.sh md2/
gmx_mpi grompp -f md2/md.mdp -c md1/md1.gro -r npt/npt.gro -t md1/md1.cpt -n index.ndx -p topol.top -o md2/md2.tpr
```
# MD3
```
mkdir md3 && cp md2/md.mdp md3/ && cp md2/job_md.sh md3/ && cp md2/job_md_restart.sh md3/
gmx_mpi grompp -f md3/md.mdp -c md2/md2.gro -r npt/npt.gro -t md2/md2.cpt -n index.ndx -p topol.top -o md3/md3.tpr
```
# MD4
```
mkdir md4 && cp md3/md.mdp md4/ && cp md3/job_md.sh md4/ && cp md3/job_md_restart.sh md4/
gmx_mpi grompp -f md4/md.mdp -c md3/md3.gro -r npt/npt.gro -t md3/md3.cpt -n index.ndx -p topol.top -o md4/md4.tpr
```
# MD5
```
mkdir md5 && cp md4/md.mdp md5/ && cp md4/job_md.sh md5/ && cp md4/job_md_restart.sh md5/
gmx_mpi grompp -f md5/md.mdp -c md4/md4.gro -r npt/npt.gro -t md4/md4.cpt -n index.ndx -p topol.top -o md5/md5.tpr
```
# MD6
```
mkdir md6 && cp md5/md.mdp md6/ && cp md5/job_md.sh md6/ && cp md5/job_md_restart.sh md6/
gmx_mpi grompp -f md6/md.mdp -c md5/md5.gro -r npt/npt.gro -t md5/md5.cpt -n index.ndx -p topol.top -o md6/md6.tpr
```
# MD7
```
mkdir md7 && cp md6/md.mdp md7/ && cp md6/job_md.sh md7/ && cp md6/job_md_restart.sh md7/
gmx_mpi grompp -f md7/md.mdp -c md6/md6.gro -r npt/npt.gro -t md6/md6.cpt -n index.ndx -p topol.top -o md7/md7.tpr
```

# MD8
```
mkdir md8 && cp md7/md.mdp md8/ && cp md7/job_md.sh md8/ && cp md7/job_md_restart.sh md8/
gmx_mpi grompp -f md8/md.mdp -c md7/md7.gro -r npt/npt.gro -t md7/md7.cpt -n index.ndx -p topol.top -o md8/md8.tpr
```
# MD9
```
mkdir md9 && cp md8/md.mdp md9/ && cp md8/job_md.sh md9/ && cp md8/job_md_restart.sh md9/
gmx_mpi grompp -f md9/md.mdp -c md8/md8.gro -r npt/npt.gro -t md8/md8.cpt -n index.ndx -p topol.top -o md9/md9.tpr
```
# MD10
```
mkdir md10 && cp md9/md.mdp md10/ && cp md9/job_md.sh md10/ && cp md9/job_md_restart.sh md10/
gmx_mpi grompp -f md10/md.mdp -c md9/md9.gro -r npt/npt.gro -t md9/md9.cpt -n index.ndx -p topol.top -o md10/md10.tpr
```
# MD11
```
mkdir md11 && cp md10/md.mdp md11/ && cp md10/job_md.sh md11/ && cp md10/job_md_restart.sh md11/
gmx_mpi grompp -f md11/md.mdp -c md10/md10.gro -r npt/npt.gro -t md10/md10.cpt -n index.ndx -p topol.top -o md11/md11.tpr
```
# MD12
```
mkdir md12 && cp md11/md.mdp md12/ && cp md11/job_md.sh md12/ && cp md11/job_md_restart.sh md12/
gmx_mpi grompp -f md12/md.mdp -c md11/md11.gro -r npt/npt.gro -t md11/md11.cpt -n index.ndx -p topol.top -o md12/md12.tpr
```
---------------------------------------------
# Analysis

## extract villin coordinate only:
`gmx trjconv -s md.tpr -f md.xtc -n ../index.ndx -o villin_only.xtc`

script to automatic extract for each trajectory:
