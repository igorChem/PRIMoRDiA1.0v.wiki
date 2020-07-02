# Welcome to the PRIMoRDiA1.0v wiki!
![Logo](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/logo.png)


This is the release of first stable version of PRIMoRDiA software Executable.
In this development stage, we are keeping provisionally the source code closed,until license details and academic publication process completion.

In the wiki pages we will concentrate on usage examples and more complex tutorials. For theory and complete description of the software usage and requirements, see the [userguide](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/userguide/userguide.pdf).  

PRIMoRDiA ( PRIMoRDiA Macromolecular Reactivity Descriptors Access ) is a shared memory parallel software
written in C++ for post electronic structure calculations, that efficiently reads output files from most used quantum mechanics packages, storing molecular information and processing it to generate several descriptors to evaluate the global and local reactivity of molecular systems. PRIMoRDiA supports the main reactivity descriptors of the Conceptual Density Functional Theory, the most famous and used reactivity theory, which works from response variables of the electronic structure of the molecules, as also other electrostatics properties.
 
# Download and installation 

This present repository can be cloned or downloaded as a zip file.
The executable should works in all LINUX machines with the x86_64 architectures. 
Thus there are no installation process needed as you can execute the application given the full path or using an alias defined on your .bashrc file. 

Some problems may occur in the application execution if you do not have missing shared libraries. The execution error must point the missing library, as the openMP for instance, and you can fixed the problem installing the libraries. Other errors we asked to be reported in the [issues](https://github.com/igorChem/PRIMoRDiA1.0v/issues) page of the present repository. 

# General Usage 

# Creating Input to Calculate the Reactivity Descriptors
