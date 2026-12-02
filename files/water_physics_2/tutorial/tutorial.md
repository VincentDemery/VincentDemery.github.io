% Water Physics II: Molecular dynamics simulations of electrolytes

In this tutorial, we use molecular dynamics simulations to investigate the organisation of ions in water and to investigate their transport through a charged membrane.

# Tools

We use [LAMMPS-GUI](<https://lammps-gui.lammps.org/>) for the molecular dynamics MD simulations. Very pedagogical tutorials can be found [here](<https://lammpstutorials.github.io/>). In particular, the [first tutorial](<https://lammpstutorials.github.io/sphinx/build/html/tutorial1/lennard-jones-fluid.html>) explains the different components of a LAMMPS script.

The MD simulations output data files that need to be plotted, and the plotting tool of your choice can be used. It could be Python with notebooks, Gnuplot, LibreOffice…

# Electrolyte with explicit or implicit water

In the first part, we investigate the organisation of ions in water. We compare two systems: 

- In the first, the water is treated explicitly: water molecules are simulated. The organisation of the ions is encoded in their pair correlation function.
- In the second, the water is treated implicitly: no water molecule is simulated, but the dielectric permittivity of the medium can be modified. The effect on the organisation of the ions is investigated; the goal is to find whether the organisation of the ions in the explicit solvent can be reproduced.

Examples LAMMPS scripts are provided for the [explicit solvent](<ions_explicit.zip>) and for the [implicit solvent](<ions_explicit>).

You can first run the provided scripts before understanding what they do and changing the parameters.

Once this is done, you can investigate look at the pair correlation function, or radial distribution function (RDF) of the ions for the explicit and implicit solvent. Is there a permittivity that allows the implicit solvent to reproduce the RDF of the explicit solvent? How does it evolve with the ionic concentration? You can also look at the RDF between ions and oxygen or hydrogen atoms to see whether the water molecules are oriented around the ions.

# Ionic transport through a charged membrane

In the second part, we investigate the transport of ions through a charged membrane. In the initial state, all the ions are on one side of the membrane. 

The exemple script is [here](<membrane.zip>).

You can monitor the number of ions crossing the membrane using the `thermo` command, has explained in [the first tutorial](<https://lammpstutorials.github.io/sphinx/build/html/tutorial1/lennard-jones-fluid.html>). Then you can investigate the dependence of the transport properties on the concentration of ions and on the charge and porosity of the membrane.