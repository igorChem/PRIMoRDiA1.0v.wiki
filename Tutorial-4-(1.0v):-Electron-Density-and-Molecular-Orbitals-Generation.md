**This tutorial intends to work with the 1.0v, the first stable release on this repository.**

_The 1.0V is obsolete now but this tutorial have interesting interpretation observations about the descriptors and tips and tricks of using Pymol graphical software. The 1.0v files to complete this tutorial can be found here: https://github.com/igorChem/PRIMoRDiA1.0v/releases/tag/v1.0._

Besides the reactivity descriptors calculations, PRIMoRDiA provides some extra functionalities:

1. Molecular Orbitals cube files generation
2. Total electron density cube files generation
3. Cube file differences calculations

All these functionalities are detailed in the [userguide](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/userguide/userguide.pdf), but the first two you can learn how to run in PRIMoRDiA and visualize the results in the present tutorial. 

This tutorial is very short due to the simplicity to run in PRIMoRDiA and that the visualization of cube files in a graphical package was very well covered in the other three tutorials. The files required to complete this tutorial are in [tutorial_4](https://github.com/igorChem/PRIMoRDiA1.0v/tree/master/data_test/tutorials/tutorial_4) folder.

# Total electron density and Molecular Orbital calculation

The total electron density and molecular orbitals can be calculated from the quantum chemistry packages outputs supported by PRIMoRDiA. In this tutorial, you will calculate the total electron density of the acrolein anion (-1) molecule calculated with B3LYP DFT functional using ORCA. In your terminal emulator, run the following command

```
~/path/to/PRIMoRDiA/PRIMoRDiA_1.0v_LINUX64 -ed acrolein_orca_an.out 40 orca 
```

The '-ed' flag indicates for the program that the run-type is the generation of the total electron density cube file with a grid granularity of 40 from an ORCA output. Now, use the following command to generate the cube files for the two phases of the 20th molecular orbital of acrolein molecule

```
~/path/to/PRIMoRDiA/PRIMoRDiA_1.0v_LINUX64 -mo acrolein.out 40 20 orca 
```
The program should finish the calculation well, outputting the cube files. Open the cube files in Pymol using the following command

```
pymol *.cube
```

The Pymol interface should open in your desktop as in the below figure. Follow the instructions in the following figures to produce the visualization of these cube files. More details about these rendering process in Pymol can be found in the other tutorials.

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials/wiki_images/T4_img1.png)

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials/wiki_images/T4_img2.png)

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials/wiki_images/T4_img3.png)


![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials/wiki_images/T4_img4.png)