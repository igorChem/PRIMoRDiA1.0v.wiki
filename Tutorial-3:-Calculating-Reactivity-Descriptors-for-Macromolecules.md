PRIMoRDiA was developed to make available a tool to easily explore the reactivity, and other electronic properties, of large molecular systems. In this tutorial we will cover the main features that PRIMoRDiA provide to the user, exemplifying the calculation and analysis of the reactivity descriptors for a polypeptide. Completing this tutorial you will:

1. Calculate the band reactivity descriptors using the two exclusively implemented methods in PRIMoRDiA.
2. Produce the reactivity descriptors condensed to the amino-acid residues of the polypeptide.
3. Produce reactivity maps from the condensed reactivity descriptors written in PDB format.
4. Produde reactivity maps using volumetric representation having a powerful controlling of the iso-surfaces properties, saving the figures in high-quality.
5. Produce this reactivity maps with volumetric representation using a restrict box dimensions, where you can have very fine granularity of your grid without loosing performance.

You can repeat this tutorial with you interest protein/enzymatic system. Read our recent publications where we employ the reactivity descriptors for biological relevant structures.

1. Grillo, I. B., Urquiza‐Carvalho, G. A., Chaves, E. J. F., & Rocha, G. B. (2020). Semiempirical methods do Fukui functions: Unlocking a modeling framework for biosystems. Journal of Computational Chemistry, 41(9), 862-873.

2. Grillo, I. B., Urquiza-Carvalho, G. A., Bachega, J. F. R., & Rocha, G. B. (2020). Elucidating Enzymatic Catalysis Using Fast Quantum Chemical Descriptors. Journal of Chemical Information and Modeling, 60(2), 578-591.


# Creating input and running

In this tutorial we will use the mopac output files for the PM7 semiempirical Hamiltonin calculation of the TRP-cage, that are in [tutorial_3](https://github.com/igorChem/PRIMoRDiA1.0v/tree/master/data_test/tutorials/tutorial_3), in a tar.gz file. Unzip the file, which in the Linux terminal can be done using 
`tar xfz 2jof_qm.tar.gz `

There are two '.aux' files, one is a normal SCF single point (2jof_PM7.aux) and the other that was calculated with the linear scaling algorithm MOZYME (2jof_mozymepm7.aux), which accelerates the SCF convergence for very large systems through approximations and a Localized Molecular Orbital scheme. To generate the input you can use the PRIMoRDiA with the '-input' flag, as already mentioned in the first tutorial and the home page. Although, this is more useful when you have several files in your directory that you want to calculate with PRIMoRDiA. 

To follow the tutorial more readily, just go and open the primordia.input file that already is in the folder. There are significant differences to the other inputs that we already used in the last tutorials. In the first line, the 'eband 1' is a global parameter for the software that modifies the calculations for the band reactivity descriptors, i.e., for the entries that used the option 3 of the reactivity descriptor calculation. Then, the arguments in each lines of the primordia.input are:

1. The calculation option, in both entries case '3'
2. Name of the output file
3. Local hardness method keyword
4. Grid granularity to be generated
5. Maximum number of molecular orbitals to be considered in the band reactivity calculations
6. Name of reference PDB file
7. x-axis coordinate of box centre where the cube files will be generated
8. y-axis coordinate of box centre where the cube files will be generated
9. z-axis coordinate of box centre where the cube files will be generated
10. Size of the box side.
11. keyword specifying the band reactivity descriptors method

As you cab observe, there are many more parameters to control in the calculation of this option. A pdb files is required for the reactivity descriptor output in PDB format, and the three dimensional coordinates and size of the cube grid. For macromolecules, the calculation of the scalar field with a granularity of between 40-60 can result in a poor volumetric render of the iso-surface shapes. A larger granularity would make sharply increase the computational time, as the points in space where the descriptors are evaluate scale exponentially with the grid granularity. Thus, PRIMoRDiA provide a way of input these coordinates to generate a limited box in your structure where a low granularity will be suffice to depict well the iso-surfaces shape details. 

You can still calculate for all structure, just keep all the 7-10 arguments with zero value and automatically PRIMoRDiA will generate the cube dimensions that cover the entire structure. If you want to define a box but do not know where to place it, you can run the calculaions firstly with the fourth argument set to zero, to do not perform the scalar field calculations. Then, you can produce the reactivity maps from the descriptors outputted in PDB format, as will be showed in this tutorial. With this reactivity maps you can localize where you want to place the centre of you cube and which size. In our experience with enzymes of more than thousand of atoms, the reactivity maps from the condensed descriptors provide a very good visualization in comparison with the volume rendering with such atoms involved in a figure.     

In the last line argument for this option you can find 'BD', which stands for band density and 'EW', that is the keyword for Energy-Weighted method of calculation. In this tutorial, as can be observed from the input file, these two methods will be calculated. 

Finally. lets run the calculations with the following command

```
computer$user:~/path/to/PRIMoRDiA/PRIMoRDiA1.0v_LINUX64 -f primordia.input 
```

The program should finish its execution without errors and output several files, cube files, folder with PDBs for each local quantity, tables with the condensed descriptors, by atom and residues and the global descriptors. Let us analyze these results in the next section. 

# Results analysis 

You can begin opening the primordia.global file, select all, copy and paste in a spreadsheet, like in the image below

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials/wiki_images/T3_img1.png)

The global descriptors are not relevant for macromolecules as for common organic molecules, because the main interaction occur in particular locations of the system and global electron transference involving these systems in general are not analyzed to estimate the reaction propensity with another species.  Although, these quantities are required in the calculation of some local descriptors that can be used to make intermolecular comparison with homologous systems. Also, this global properties always can be used to provide a quality measure of the SCF procedure.

## Local Descriptors condensed to atoms and residues

In the tutorial 1 and tutorial 2 we already discussed some of the interpretation of local reactivity condensed to atoms for small molecules. In this run type option for macromolecules these descriptors are outputted as well. In the figure below you can observe the local descriptors condensed to atom for the TRP-cage molecule from the electronic structure calculated in mopac with the PM7 semiempirical Hamiltonian.

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials/wiki_images/T3_img2.png)

The main difference of these descriptors in comparison from what you already analyzed in the first tutorial is the calculation procedure of the Frozen Orbital Approximation, that for EAS and NAS considered up to 10 occupied molecular orbitals and 10 molecular orbitals, with a energy difference from HOMO-LUMO up to 1 electron Volt(eV). For the results showed in the above image, these molecular orbital  combination were estimated like the total electronic density, for more theoretical details read our userguide. These calculations of EAS and NAS affects on the other local reactivity descriptors, with some exceptions that depends on the mathematical definition of each one. 

In the below figure these results are from the 

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials/wiki_images/T3_img3.png)

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials/wiki_images/T3_img4.png)


## Reactivity Maps in Pymol from Cube files


![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials/wiki_images/T3_img5.png)

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials/wiki_images/T3_img6.png)

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials/wiki_images/T3_img7.png)

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials/wiki_images/T3_img8.png)

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials/wiki_images/T3_img9.png)

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials/wiki_images/T3_img10.png)

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials/wiki_images/T3_img11.png)

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials/wiki_images/T3_img12.png)

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials/wiki_images/T3_img13.png)

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials/wiki_images/T3_img14.png)

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials/wiki_images/T3_img15.png)


## Reactivity Maps in Pymol from condensed descriptors

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials/wiki_images/T3_img16.png)

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials/wiki_images/T3_img17.png)

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials/wiki_images/T3_img18.png)

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials/wiki_images/T3_img19.png)

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials/wiki_images/T3_img20.png)

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials/wiki_images/T3_img21.png)

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials/wiki_images/T3_img22.png)



