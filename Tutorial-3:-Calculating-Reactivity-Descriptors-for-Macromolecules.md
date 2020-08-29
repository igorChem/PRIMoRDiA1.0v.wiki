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


# Results analysis 

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials/wiki_images/T3_img1.png)

## Local Descriptors condensed to atoms and residues

![](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials/wiki_images/T3_img2.png)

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



