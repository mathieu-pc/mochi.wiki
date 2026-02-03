In a first step, MOCHI interpolates the input particles to a grid. There are different base interpolants included in the [``Interpolants``](https://github.com/mathieu-pc/mochi/blob/main/Mochi/Interpolants.py) submodule.

# SPH Interpolation
The SPH interpolant contained in [``Interpolants.SPH``](https://github.com/mathieu-pc/mochi/blob/main/Mochi/Interpolants.py#L135) is based on the Smooth Particle Hydrodynamics method developed by [Gingold & Monagan (1977)](https://doi.org/10.1093%2Fmnras%2F181.3.375) and [Lucy (1977)](https://doi.org/10.1086%2F112164). This interpolant may not be accurate to all SPH implementations. It smooths the conserved quantities such as mass and momentum using the input kernel. A conserved quantity $q$ is smoothed using the scatter interpretation:

$$
q(\mathbf{x})=\sum_i q_i k(\mathbf{x}-\mathbf{x}_i)
$$

with $i$ iterating over each particle.

# MFM Interpolation
The MFM interpolant contained in [``Interpolants.MFM``](https://github.com/mathieu-pc/mochi/blob/main/Mochi/Interpolants.py#L136) is based on the Meshless Finite Mass method developed by [Hopkins (2015)](https://doi.org/10.1093/mnras/stv195).

# Voronoi Interpolantion
The Voronoi Interpolant contained in [``Interpolants.voronoiMesh``](https://github.com/mathieu-pc/mochi/blob/main/Mochi/Interpolants.py#L146) uses nearest neighbour assignment of non conserved quantities like density and velocity. The density of a particle is calculated by dividing its mass by the total volume of the cells it is assigned to. It should be used for moving mesh codes like Arepo [(Weinberger et al. 2019)](https://doi.org/10.3847/1538-4365/ab908c).