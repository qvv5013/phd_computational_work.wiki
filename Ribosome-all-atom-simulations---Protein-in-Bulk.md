# Bulk simulation

```
echo -e "1\n1\n" | gmx_mpi pdb2gmx -f 1.pdb -o conf.gro -p topol.top -ignh

gmx_mpi editconf -f conf.gro -o newbox.gro -c -d 1.5 && gmx_mpi solvate -cp newbox.gro -cs spc216.gro -o solv.gro -p topol.top 
```
## Genion
```
cp ../mdp/ions.mdp . && gmx_mpi grompp -f ions.mdp -c solv.gro -p topol.top -o ions.tpr
echo -e "13" | gmx_mpi genion -s ions.tpr -o solv_KCL.gro -p topol.top -pname K -nname CL -neutral -conc 0.15
gmx_mpi grompp -f ions.mdp -c solv_KCL.gro -p topol.top -o ions.tpr
gmx_mpi genion -s ions.tpr -o solv_ions.gro -p topol.top -pname MG -nname CL -pq 2 -conc 0.007
```
## EM
```
mkdir em && cp ../mdp/minim.mdp em && gmx_mpi grompp -f em/minim.mdp -c solv_ions.gro -p topol.top -o em/em.tpr
cd em && gmx_mpi mdrun -v -deffnm em
```
## NVT
```
cd ../ && mkdir nvt && cp ../mdp/nvt.mdp nvt/ && cp ../mdp/job_nvt.sh nvt/
gmx_mpi grompp -f nvt/nvt.mdp -c em/em.gro -r em/em.gro -p topol.top -o nvt/nvt.tpr
```
## NPT 
```
mkdir npt && cp ../mdp/npt.mdp npt && cp ../mdp/job_npt.sh npt
gmx_mpi grompp -f npt/npt.mdp -c nvt/nvt.gro -r nvt/nvt.gro -t nvt/nvt.cpt -p topol.top -o npt/npt.tpr
```
## MD1
```
mkdir md1 && cp ../mdp/md.mdp md1/ && cp ../mdp/job_md.sh md1
gmx_mpi grompp -f md1/md.mdp -c npt/npt.gro -t npt/npt.cpt -p topol.top -o md1/md1.tpr
```

## restart:
cp ../../mdp/job_md_restart.sh .

## Analysis
#### Remove PBC and extract protein only
```
echo -e "0" | gmx_mpi trjconv -s md1/md1.tpr -f md1/md1.xtc -o md1/md_nojump.xtc -pbc nojump
(select 1 for center (protein) and 1 for output ( protein)
gmx_mpi trjconv -s md1/md1.tpr -f md1/md_nojump.xtc -center -pbc mol -ur compact -o md1/md_protein_nopbc.xtc
```
## RMSD Analysis
`echo -e "3\n3" | gmx_mpi rms -s ../mdp/2f4k_mod.gro -f md1/md_protein_nopbc.xtc -o rmsd/rmsd1.xvg`

### run next part of md
```
mkdir md2
cp md1/md.mdp md2 && cp md1/job_md.sh md2/
gmx_mpi grompp -f md2/md.mdp -c md1/md1.gro -t md1/md1.cpt -p topol.top -o md2/md2.tpr
cd md2/
vim job_md.sh
sbatch job_md.sh
```

Or Extend from the previous tpr:
```
gmx_mpi convert-tpr -s md1/md1.tpr -extend 1000000 -o md2/md2.tpr

```

In case restart (continue )simulation, change gmx command: gmx_mpi mdrun -s md.tpr -deffnm md -cpi md.cpt

MD3:
```
mkdir md3
cp md2/md.mdp md3 && cp md2/job_md.sh md3
gmx_mpi grompp -f md3/md.mdp -c md2/md2.gro -t md2/md2.cpt -p topol.top -o md3/md3.tpr
```