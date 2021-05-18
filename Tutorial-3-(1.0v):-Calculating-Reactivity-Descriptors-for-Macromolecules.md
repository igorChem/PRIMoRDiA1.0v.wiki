**This tutorial intends to work with the 1.0v, the first stable release on this repository.**

_The 1.0V is obsolete now but this tutorial have interesting interpretation observations about the descriptors and tips and tricks of using Pymol graphical software. The 1.0v files to complete this tutorial can be found here: https://github.com/igorChem/PRIMoRDiA1.0v/releases/tag/v1.0._

PRIMoRDiA was developed to make available a tool to explore easily the reactivity, and other electronic properties, of large molecular systems. In this tutorial we will cover the key features that PRIMoRDiA provide to the user, exemplifying the calculation and analysis of the reactivity descriptors for a polypeptide. Completing this tutorial you will:

1. Calculate the band reactivity descriptors using the two implemented methods in PRIMoRDiA.
2. Produce the reactivity descriptors condensed to the amino-acid residues of the polypeptide.
3. Produce reactivity maps from the condensed reactivity descriptors written in PDB format.
4. Produce reactivity maps using volumetric representation having a powerful controlling of the iso-surfaces properties, saving the figures in high-quality.
5. Produce these reactivity maps with volumetric representation using a restricted box dimension, where you can have the very fine granularity of your grid without losing performance.

You can repeat this tutorial with your protein/enzymatic system. Read our recent publications where we employ the reactivity descriptors for biologically relevant structures.

1. Grillo, I. B., Urquiza‐Carvalho, G. A., Chaves, E. J. F., & Rocha, G. B. (2020). Semiempirical methods do Fukui functions: Unlocking a modeling framework for biosystems. Journal of Computational Chemistry, 41(9), 862-873.

2. Grillo, I. B., Urquiza-Carvalho, G. A., Bachega, J. F. R., & Rocha, G. B. (2020). Elucidating Enzymatic Catalysis Using Fast Quantum Chemical Descriptors. Journal of Chemical Information and Modeling, 60(2), 578-591.


# Creating input and running

In this tutorial, we will use the MOPAC output files for the PM7 semiempirical Hamiltonian calculation of the TRP-cage, which are in [tutorial_3](https://github.com/igorChem/PRIMoRDiA1.0v/tree/master/data_test/tutorials/tutorial_3), in a tar.gz file. Unzip the file, which in the Linux terminal can be done using 
`tar xfz 2jof_qm.tar.gz `

There are two '.aux' files, one is a normal SCF single point (2jof_PM7.aux) and the other was calculated with the linear scaling algorithm MOZYME (2jof_mozymepm7.aux), which speeds up the SCF convergence for very large systems through approximations and a Localized Molecular Orbital scheme. To generate the input you can use the PRIMoRDiA with the '-input' flag, as already mentioned in the first tutorial and the home page. Although, this is more useful when you have several files in your directory when you want to calculate with PRIMoRDiA. 

To follow the tutorial more readily, open the [primordia.input](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials/tutorial_3/primordia.input) file that already is in the folder. There are significant differences to the other inputs that we already used in the last tutorials. In the first line, the 'eband 1' is a global parameter for the software that changes the calculations for the band reactivity descriptors, i.e., for the entries that used option 3 of the reactivity descriptor calculation. Then, the arguments in each line of the primordia.input are:

1. The calculation option, in both entries case '3'
2. Name of the output file
3. Local hardness method keyword
4. Grid granularity to be generated
5. Maximum number of molecular orbitals to be considered in the band reactivity calculations
6. Name of the reference PDB file
7. x-axis coordinate of box center where the cube files will be generated
8. y-axis coordinate of box center where the cube files will be generated
9. z-axis coordinate of box center where the cube files will be generated
10. Size of the box side.
11. keyword specifying the band reactivity descriptors method

As you can observe, there are many more parameters to control in the calculation of this option. A PDB file is required for the reactivity descriptor output in PDB format, and the three-dimensional coordinates and size of the cube grid. For macromolecules, the calculation of the scalar field with a granularity of between 40-60 can result in a poor volumetric render of the iso-surface shapes. A larger granularity would make sharply increase the computational time, as the points in space where the descriptors are evaluated scale exponentially with the grid granularity. Thus, PRIMoRDiA provide a way of input these coordinates to generate a limited box in your structure where a low granularity will depict well the iso-surfaces shape details. 

You can still calculate for all structures, just keep all the 7-10 arguments with zero value and automatically PRIMoRDiA will generate the cube dimensions that cover the entire structure. If you want to define a box but do not know where to place it, you can run the calculations firstly with the fourth argument set to zero, to do not perform the scalar field calculations. Then, you can produce the reactivity maps from the descriptors outputted in PDB format, as will be shown in this tutorial. With these reactivity maps, you can localize where you want to place the center of your cube and which size. In our experience with enzymes of more than a thousand atoms, the reactivity maps from the condensed descriptors provide a very good visualization in comparison with the volume rendering with such atoms involved in a figure.     

In the last line argument for this option, you can find 'BD', which stands for band density, and 'EW', which is the keyword for the Energy-Weighted method of calculation. In this tutorial, as observed from the input file, these two methods will be calculated. 

Finally. let's run the calculations with the following command:

```
computer$user:~/path/to/PRIMoRDiA/PRIMoRDiA1.0v_LINUX64 -f primordia.input 
```

The program should finish its execution without errors and output several files, cube files, a folder with PDBs for each local quantity, tables with the condensed descriptors, by atom and residues, and the global descriptors. Let us analyze these results in the next section. 

# Results analysis 

You can begin opening the primordia.global file, select all, copy and paste in a spreadsheet, like in the image below

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials/wiki_images/T3_img1.png)

The global descriptors are not relevant for macromolecules as common organic molecules, because the main interaction occurs in particular locations of the system and global electron transference involving these systems is not analyzed to estimate the reaction propensity with another species.  Although, these quantities are required in the calculation of some local descriptors that can make intermolecular comparisons with homologous systems. Also, these global properties always can provide a measure of success for the SCF procedure.

## Local Descriptors condensed to atoms and residues

In tutorials 1 and 2, we already discussed some interpretations of local reactivity condensed to atoms for small molecules. In this run type option for macromolecules, these descriptors are outputted as well. In the figure below you can observe the local descriptors condensed to atom for the TRP-cage molecule from the electronic structure calculated in MOPAC with the PM7 semiempirical Hamiltonian.

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials/wiki_images/T3_img2.png)

The main difference of these descriptors in comparison from what you already analyzed in the first tutorial is the calculation procedure of the Frozen Orbital Approximation, that for EAS and NAS considered up to 10 occupied molecular orbitals and 10 molecular orbitals, with an energy difference from HOMO-LUMO up to 1 electron Volt(eV). For the results shown in the above image, this molecular orbital combination was estimated like the total electronic density, for more theoretical details read our user guide. The calculations of EAS and NAS affect other local reactivity descriptors, with some exceptions that depend on the mathematical definition of each one. 

In the below figure you can observe the condensed to atom results from the MOZYME QM output using the energy-weighted method to calculate the descriptors. These two figures are cropped, showing the values only for the first twenty-seven atoms of the TRP-cage molecule, which has 304. You can wonder that this type of representation is unreliable for large molecules and gets worse for entire enzymatic systems. Even though the PRIMoRDiA outputs such types of data for macromolecules, which can feed machine learning algorithms. Our implemented solution for a practical analysis of the condensed to atom quantities is shown in the last part of this tutorial, providing the most powerful tool of visualization of very large molecules that can be extracted from the PRIMoRDiA results in the present version. 

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials/wiki_images/T3_img3.png)

Although, the condensed quantities in this format can be useful when these values are assigned to each residue of the biological polymer, as these protein/DNA-like molecular systems are written in PDB files. Thus, PRIMoRDiA outputs files with suffix  'residues.lrd', where the prefix is the name of the PDB file provided in the input arguments. If you used the same PDB file for different entries of the input file, the 'residues.lrd' files will be differentiated by '#' plus an integer. as should be the case of the run results that we are analyzing. In the figure below you can observe an example of such file produced by PRIMoRDiA, the 2jof_residues.lrd

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials/wiki_images/T3_img4.png)


## Reactivity Maps in Pymol from Cube files

The reactivity descriptors calculated for the two entries were produced as '.cube' files, which you can render the volumetric visualization of such local functions. As we already did in the previous tutorials, open these files in pymol with the following command:

```
pymol *cube
```
The pymol graphical interface must open with the cube files loaded. To enhance your visualization, you can alter quality in the display menu and other parameters. Here, we also applied these commands in the pymol interface 

```
load 2jof.pdb 
show lines
```

These commands will load the PDB structure information and should be alike, which is shown in the figure below:

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials/wiki_images/T3_img5.png)

To render the iso-values of the reactivity descriptors you can follow the instructions of the first tutorial, but in this one, you will learn to manipulate these objects through the pymol command interface, where you have greater control of the final image. The figure below shows the command to create the volume from the 2jof_EASFOA cube object 

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials/wiki_images/T3_img6.png)

The first argument is the pymol function to create the volume object, the second is the name of the object that you are creating. After that, is required a comma and the name of the cube object where to render the scalar field iso-surfaces. This command only creates the volume object, you must still set the iso-surfaces you want to render. The figure below shows the command to run in pymol command line:

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials/wiki_images/T3_img7.png)

Each argument in that line as explained in the list below:

1. volume_color: pymol command to crate and change all about the iso-surfaces
2. eas_foa_vol: volume object created before in this tutorial
3. 0.001: the first iso-value set
4. cyan: the color name of the first iso-surface
5. 0.02: opacity of the first iso-surface
6. 0.005: the second iso-value 
7. blue: color name of the second iso-surface
8. 0.05: opacity of the second iso-value

You can set any number for iso-surfaces, just remember to set at least two and give the greater opacity to the iso-surface with the greater value. The result of this command should be the one showed in the below figure. We have set the background color to white to enhance the visualization. Follow the instructions on the figure to change the visualization of the residues where the iso-surfaces appear. 

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials/wiki_images/T3_img8.png)

The next figures present how to generate and save high-quality images in pymol, repeating this process for the results from PM7-MOZYME that are defined in a reduced cube grid.  

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials/wiki_images/T3_img9.png)

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials/wiki_images/T3_img10.png)

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials/wiki_images/T3_img11.png)

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials/wiki_images/T3_img12.png)

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials/wiki_images/T3_img13.png)

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials/wiki_images/T3_img14.png)

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials/wiki_images/T3_img15.png)


## Reactivity Maps in Pymol from condensed descriptors

Now, you will learn how to produce reactivity maps for large macromolecules from the condensed to atoms reactivity descriptors. PRIMoRDiA generates a PDB file for each local descriptor, writing the values for each atom in the b-factor column. The calculations performed in this tutorial should have produced two folders corresponding to the entries in the primordia.input. Enter the 2jof_PM7_PDB_RD folder and load all PDB files in pymol. You can do that in the Linux command line using 

```
pymol *.pdb
```

The pymol graphical interface should open, and you can set your visualization parameters. The figure below shows how to set the color of each atom based on the value in the b-column factor. 

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials/wiki_images/T3_img16.png)

The cartoon representation can be changed as a function of these values as showed in the figure below

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials/wiki_images/T3_img17.png)

This sometimes can be useful to highlight the locations in your macromolecular systems where the descriptor presents its higher values. Follow the instructions in the next figures to produce high-quality images.

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials/wiki_images/T3_img18.png)

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials/wiki_images/T3_img19.png)

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials/wiki_images/T3_img20.png)


In the figure below you can observe the results of three methods of local hardness with this graphical representation in high quality. 

In this tutorial, we showed how the descriptors that only can be produced with PRIMoRDiA can be graphically represented for biologically relevant macromolecules. There plenty of information that can be explored. Parameters in the reactivity calculations that can be set and graphical visualization tools that each molecular visualization package has. Thus, this is only a sample of what can be done.

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials/wiki_images/T3_img21.png)

In this tutorial, we showed how the descriptors that only can be produced with PRIMoRDiA can be graphically represented for biologically relevant macromolecules. There plenty of information that can be explored. Parameters in the reactivity calculations that can be set and graphical visualization tools that each molecular visualization package has. Thus, this is only a sample of what can be done with PRIMoRDiA results. Any issues or suggestions, let us know.
