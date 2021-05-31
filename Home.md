# Welcome to the PRIMoRDiA software wiki!
![Logo](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/logo.png)

This is the page dedicated for the PRIMoRDiA software first version series release.
Any doubt you can contact me directly by the email: barden.igor@gmail.com

In the wiki pages, we will concentrate on usage examples and more complex tutorials. For theory and complete description of the software usage and requirements, see the [userguide](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/userguide/userguide.pdf).  

PRIMoRDiA ( PRIMoRDiA Macromolecular Reactivity Descriptors Access ) is a shared memory parallel software
written in C++ for post electronic structure calculations, that efficiently reads output files from most used quantum mechanics packages, storing molecular information and processing it to generate several descriptors to evaluate the global and local reactivity of molecular systems. PRIMoRDiA supports the main reactivity descriptors of the Conceptual Density Functional Theory, the most famous and used reactivity theory, which works from response variables of the electronic structure of the molecules, as also other electrostatics properties.
 
# PRIMoRDiA 1.2v Important Update

Now, is time to improve several functionalities and usability of our software.
In this new release we bring a new and more complete input file structure and a series of new scripts outputted by the software to aid in the visualization and interpretation of the calculates properties. The first version becomes deprecated, but still can be retrieved using the release tag [1.0v](https://github.com/igorChem/PRIMoRDiA1.0v/releases/tag/v1.0)

We will have a series of new tutorials, some of them very similar to the first ones, but shorter because now the results will be processed more automatically with scripts for Pymol and R package. We also will show new functionalities, like analysis a chemical reaction calculating the frames of a reaction path, and making all statistical treatment. 

# Download and installation 

This present repository can be cloned or downloaded as a zip file.
The executable should work in all LINUX machines with the x86_64 architectures. 
Thus there is no installation process needed as you can execute the application given the full path or using an alias defined on your .bashrc file. This can be done with the following line command in your terminal emulator.

`echo "alias primordia='/home/user/path/to/executable/PRIMoRDiA1.0v/PRIMoRDiA_1.2v_LINUX64 '" >> ~/.bashrc`

Some problems may occur in the application execution if you do not have missing shared libraries. The execution error must point to the missing library, as the openMP for instance, and you can fix the problem by installing the libraries. Other errors we asked to be reported in the [issues](https://github.com/igorChem/PRIMoRDiA1.0v/issues) page of the present repository. 

# Compilation with CMAKE

You can compile and built PRIMoRDiA source code very easily using CMake. 
Besides the compilers (g++-8) and Cmake installation, PRIMoRDiA requires Eigen 3 headers and openMP shared libraries.
In Linux ubuntu/debian system, you can use the following commands:

```
sudo apt install g++-8
sudo apt install libeigen3-dev
cd ~/PRIMoRDiA1.0v 
cmake .  
make  
````

To put the generated executable in your path you can execute the command below

echo "alias primordia='/home/user/path/to/executable/PRIMoRDiA1.0v/PRIMoRDiA_1.2v_LINUX64 '" >> ~/.bashrc`


**These pacakges can be easily found and installed in the linux debian/ubuntu based distro repos**

# General Usage

The application requires at least one mandatory flag indicating the type of run, some positional arguments, and other optional flags and arguments that can be set in any order. In the code below we present an example with the "-f" flag indicating that an input file is provided with the options for the main function of PRIMoRDiA executable, which is the Reactivity Descriptor calculation. After the main flag "-f", the name of the input file must be provided, i.e., is a **positional argument**. The flag "-np" stands for the maximum number of virtual threads allowed to be used, which is provided as an integer after that flag. 

`computer@user:$ /path/to/PRIMoRDiA/PRIMoRDiA_1.0v_LINUX64 -f input -np 4 `

# Creating Input to Calculate the Reactivity Descriptors

One of the run options is made to automate the input generation from quantum chemistry packages output files in the current folder. 
The flag that must be set after the executable name is "-input", as the "-op" indicating the calculation option, that varies from 1 up to 3, and "-p" flag indicating the Quantum Chemistry Package. These flags are the valid values that must be provided, the other has default values, such as "-grid", which is the cube resolution to be generated and has 0 as the default value, and "-lh" that indicates the local hardness method to be calculated and output in a cube file, with the default as "none". 

`computer@user:$ /path/to/PRIMoRDiA/PRIMoRDiA_1.0v_LINUX64 -input -op 1 -grid 40 -p mopac -lh LCP`

This command above will generate a file with the basic structure of an input file required for the reactivity descriptors evaluation by PRIMoRDiA software for the MOPAC output files found on the current directory, like in the [example from tutorial 1](https://github.com/igorChem/PRIMoRDiA1.0v/blob/master/data_test/tutorials/tutorial_1/primordia.input). The run option 1, indicated by the integer provided after the flag "-op" indicates that the RD calculations for these files must be performed with the frozen orbital approximation, a type of calculation, in the user guide more details about the methods and theory can be found. 

# Tutorials for 1.2v (In development)

The tutorials links for the most recent stable release (1.2) is listed below. They are shorter than the old ones, because the resultas analyisis are well more automatized by the scripts that the software now produces. Other novelty is that we have tutorials in portuguese, which will be finished first. Also, the fourth and fifth tutorials are applications for interesting molecular modeling simulations. 

1. [Tutorial 1:](https://github.com/igorChem/PRIMoRDiA1.0v/wiki/Tutorial-1-:-Calculando-Descritores-de-Reatividade-com-FOA-(-Basic-1.2v-)-%5BPT-BR%5D) Cálculo dos descritores com Orbital Congelado ( não completo )[Português-BR]
2. [Tutorial 2:](https://github.com/igorChem/PRIMoRDiA1.0v/wiki/Tutorial-2-:-Calculando-Descritores-de-Reatividade-com-FD-(-Basic-1.2v-)-%5BPT-BR%5D) Cálculo dos descritores com diferenças finitas ( não completo )[Português-BR]
3. [Tutorial 3:](https://github.com/igorChem/PRIMoRDiA1.0v/wiki/Tutorial-3:-Calculando-Descritores-de-Reatividade-para-Macromoleculeculas--(-Basic-1.2v-)-%5BPT-BR%5D) Cálculo dos descritores para macromoléculas [Português-BR]
4. [Tutorial 4:](https://github.com/igorChem/PRIMoRDiA1.0v/wiki/Tutorial-4:-An%C3%A1lise-de-for%C3%A7a-%C3%A1cida-usando-os-descritores-(-Aplica%C3%A7%C3%A3o-1.2v--)-%5BPT-BR%5D) Análise de força ácida com os descritores [Português-BR]
5. [Tutorial 5:](https://github.com/igorChem/PRIMoRDiA1.0v/wiki/Tutorial-5:-An%C3%A1lise-de-Caminho-de-Rea%C3%A7%C3%A3o-Enzim%C3%A1tica-(-Aplica%C3%A7%C3%A3o-1.2v-)-%5BPT-BR%5D) Análise de uma reação enzimática  [Português-BR]

# Tutorials for 1.0v 

The following links present four basic tutorials on PRIMoRDiA usage. Running PRIMoRDiA is a very simple task, although the visualization of the results in graphical packages can become a complex task as the volume of results produced by PRIMoRDiA increases. Thus, the tutorials are an invitation to users to discuss the meaning of these theoretical quantities and understand how to transform them into useful chemical information.

With the new release, the 1.0v is a deprecated version, although its tutorials still have relevant information about the descriptors and useful tips and instructions for the Pymol usage. 

The 1.0v files to complete this tutorial can be found here: https://github.com/igorChem/PRIMoRDiA1.0v/releases/tag/v1.0

1. [Tutorial 1](https://github.com/igorChem/PRIMoRDiA1.0v/wiki/Tutorial-1-(1.0v):-Calculating-Frozen-Orbital-Reactivity-Descriptors): Frozen Orbital Method calculations
2. [Tutorial 2](https://github.com/igorChem/PRIMoRDiA1.0v/wiki/Tutorial-2-(1.0v):-Calculating-Finite-Differences-Reactivity-Descripors): Finite Differences Method calculations
3. [Tutorial 3](https://github.com/igorChem/PRIMoRDiA1.0v/wiki/Tutorial-3-(1.0v):-Calculating-Reactivity-Descriptors-for-Macromolecules): Band Reactivity Descriptors
4. [Tutorial 4](https://github.com/igorChem/PRIMoRDiA1.0v/wiki/Tutorial-4-(1.0v):-Electron-Density-and-Molecular-Orbitals-Generation): Electron Density and Molecular Orbital generation



