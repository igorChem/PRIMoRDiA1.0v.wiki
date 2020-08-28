In this second tutorial you will perform the reactivity descriptors calculations using the finite difference method for a common organic molecule. 
The most basics about how to prepare the calculations and run it in PRIMoRDiA already were covered in the first [tutorial](https://github.com/igorChem/PRIMoRDiA1.0v/wiki/Tutorial-1:-Calculating-Frozen-Orbital-Reactivity-Descriptors). This calculation method is a common way to approximate derivatives in the physical sciences. For the reactivity descriptors calculated by PRIMoRDiA, finite differences can be chosen to calculate the main global descriptors and the Fukui functions, that  are required to calculate almost all other local reactivity descriptors. The mathematical development of all descriptors and its calculation details in each approximation type. 

The fundamental characteristic of this calculation method is that require three single point Self-Consistent-Field calculations for the same molecular geometry, with three different charged states: 
1. 'Neutral' charged state, the reference one that is which you want to depict the reactivity
2. 'Cationic', positively charged
3. 'Anionic', negatively charged

The charged states are created by the user before the quantum chemistry calculations and often have one more/less electron in relation with the reference state, and in the majority of times with a open-shell multiplicity. If in your system these open shell cause serious convergence problems you can increment this electron number difference, as long this difference keeping the same value in the cationic and anionic states. Also, for larger systems, is often needed the increasing of the perturbation in finite differences calculations.  

Combining with the fact that this approximation type requires three single points and the evaluation of the total electron density for each one, the Finite Differences requires much more computational time than Frozen Orbital Approximation type. 
Thus, there are less proposes to calculate the reactivity descriptors using this method. Although, this method is a classical way to estimate derivatives, as already mentioned above, and was used throughout all CDFT history. To provide the user means of comparison and the complete experience of perform the reactivity descriptors calculations as can be found in the literature, you can follow this tutorial to learn how to produce these quantities with finite differences. 

# Required files and calculations

To run the following instructions you will need the files that are in our repository folder [tutorial_2](https://github.com/igorChem/PRIMoRDiA1.0v/tree/master/data_test/tutorials/tutorial_2), where are output files from Mopac software for a benzene molecule. Also, the PRIMoRDiA [input](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials/tutorial_2/primordia.input) file already are there, to calculate the reactivity descriptors using FOA and FD, for means of comparison. 

For the local reactivity descriptors using FD, is required the total electron density evaluation for the three charged states, and to do that with output from Mopac package is required the '.mgf' file. Other characteristic of this type of calculation, marked with the '2' in the beginning of third line in the [input](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials/tutorial_2/primordia.input) file, is that a additional numerical argument, specifying the charge difference between the reference state and charged states. This argument goes before the 'mopac' keyword. Now, run the PRIMoRDiA software with the following command

`~/path/to/primordia/PRIMoRDiA_LiNUX64 -f primordia.input`

The program should finish the calculation without any problem and the reactivity descriptors and other electronic properties should be written in the folder. In the next section we will analyze the results.

# Results Analysis

The global descriptor results for the Finite differences calculation of benene are in the benzeneFD.GRD, as in the following image

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials/wiki_images/T2_img1.png)

In primordia.input.global file, that must be generated after PRIMoRDiA run, the are presented the global results for the two types of approximation used for benzene. Comparing the approximation methods results, the ionization potential and the electronic chemical potential present the least differences. The significant differences begin to appear for the Electronic Affinity and hardness. The finite differences results are calculated from the electronic energies of the three charged states, in contrast with the frozen orbital approximation, that estimate these descriptors from the frontier orbital energies and for the global descriptors the differences were not so significant.

Now, let us explore the local descriptors results from finite differences calculations and continue to compare with frozen orbital approximation. In the following image we show the local descriptors with their values assigned to each atom. These results can be found in the folder where you have run the program with the '.lrd' extension, you can select all the contents of this files and do copy/paste in a spreadsheet program, as already taught in the first tutorial.

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials/wiki_images/T2_img2.png)

We can observe from the image above several differences in the calculated local reactivity descriptors and some similarities. The 'charge' column have the same values, as it is the partial charges of the system under evaluations, the values for the four methods of local hardness varies significantly, as it depends of the global hardness and other local properties. The electron density estimated for each atom in the FD approximation is greater, because is calculated based on the atomic number minus the partial charge. In FOA, the electron density by atom depends on the occupied molecular orbitals, and for the semiempirical methods the shell level electrons are not considered and the total electron density is less than if all electrons that exist in such system were considered. Although, the total electron density scalar fields calculated for the local reactivity descriptors of the FD approximation in the volumetric approximation also are evaluated considering only the number of electrons that enter in the semiempirical SCF. 

The Fukushima descriptor are the HOMO-LUMO molecular orbitals localization mapped to each atom. This descriptor was implemeted in the software in the context of the macromolecules, to turn possible the reproduction of the analysis made by [Fukushima and coworkers](https://onlinelibrary.wiley.com/doi/full/10.1002/prot.21865?casa_token=0WwQNqqJuE0AAAAA%3AJVavwHErI2AAizfKAcOnjrkUZiZCcUqitAQ1sI99q_MY0Abxde7XB2HuPAHhlZYGIOfAIYArOlsjueie). Thus, you can observe that only for the FOA this such descriptor have non-zero values. This descriptor is only evaluated for the options 1 and 3, where the molecular orbital information required by the program already must to be complete in the output files provided, as well for the overlap matrix. 

Now, we will analyze the local descriptors in the volumetric representation, i.e., we will open the produced '.cube' files in a graphical package and render the volumetric representation. The step-by-step explaining of how to do that in Pymol  software already was presented in our first tutorial. Pymol is a powerful software for visualization of macromolecules and its properties, with some more deep learning of this graphical package it can be very useful for the visualization of all molecules and reactivity descriptors as well. Thus, is recommended that the Pymol tutorials to be taken to combine with PRIMoRDiA when producing results for your publications. Here, I am using the Pymol 2.1v in my Linux desktop, then some visualization differences may occur. 

Finally, lets work! Open your Pymol and load the all cube files in the folder. In the linux terminal you can do this using the following command 

`pymol *cube`

The result should be as shown in the figure below

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials/wiki_images/T2_img3.png)

Now, lets go render the volumes as taught in the first tutorial. 
In the below figure is shown the Electrophilic Attack Susceptibility calculated with finite differences and frozen orbital approximation. The benzene molecule is a very symmetric molecule and it is expected the their reactivity to be evenly distributed among its carbon atoms. When using FOA, this expected reactivity distribution is not show, as it takes the density of only the HOMO to estimate this descriptor. Due to the benzene molecular symmetry the frontier molecular orbitals are significantly degenerated and only one of them to represent the reactivity are not suffice, thus we can rely more in the finite differences approximation for such system. This makes the benzene a interesting molecule to exemplify finite differences as it is one of the few examples where it is worthy to spend computational resources choosing this method instead of the frozen orbital. 


![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials/wiki_images/T2_img4.png)

In the image below is showed the Nucleophilic Attack Susceptibility (NAS), with the iso-values and opacities used to render the volume. You can change the colours and create more iso-levels, giving to each a colour and opacity. Have fun!

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials/wiki_images/T2_img5.png)

In the image below, the NAS rendered volume was saved in a png file, as already shown in the first tutorial. 

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials/wiki_images/T2_img5-1.png)

Do the same for the other cube file objects!!
One interesting is the multiphilicity, that is the result of the multiplication of the total electrophilcitiy ( the global descriptor ) with the netphilicitiy (named in the files as Dual descriptor). In figure below we show such descriptor calculated with the finite differences. Some of the local descriptors have two phases, as the molecular orbitals that can be produced by PRIMoRDiA as well, and for the visualization in Pymol is required two cube files, one where you will render the positive phase and the other that you will render the negative. Using this strategy you can make a full visualization of this such type of descriptor. For these descriptors, PRIMoRDiA always output two identical cube files with different names to be loaded in Pymol.

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials/wiki_images/T2_img6.png)

In the next figure is shown the multiphilic descriptor calculate using FOA. 

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials/wiki_images/T2_img7.png)

The local hardness calculated here were the Fukui potential (mepFukui keyword in the input) for the FOA, and the electron-electron interaction part of the molecular electrostatic potential  ( mepEE keyword in the input file) for FD. In the below figure we can see rendered the local hardness for the benene molecule calculated with FOA, that localizes more its higher values in the same location of the EAS descriptor. 

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials/wiki_images/T2_img8.png)

In the next figure, the benzene local hardness calculated with FD is presented, showing the ring core as the most hardest part of the molecule. meaning that this location concentrate the propensity of electrostatic interactions.

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials/wiki_images/T2_omg8.png)

Now, if you want to go deep in these theoretical quantities, you can analyses all the other descriptors, try to reproduce literature results or run with your molecules. The [userguide](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/userguide/userguide.pdf) provides a suffice theoretical background and the main references of such rich area of chemistry. 
