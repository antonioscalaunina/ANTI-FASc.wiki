# Welcome to the ANTI-FASc wiki!


![Under Construction](https://www.google.com/imgres?imgurl=https%3A%2F%2Fwww.mastercopy.it%2Fwordpress%2Fwp-content%2Fuploads%2F2019%2F09%2FUnder-Construction-Sign-e1546880752659.png&tbnid=YVU_eFb1GnATqM&vet=12ahUKEwj5zqTp2q-EAxX85LsIHb7vDZUQMygBegQIARBa..i&imgrefurl=https%3A%2F%2Fwww.mastercopy.it%2Fportalecliente%2Funder-construction-sign-e1546880752659%2F&docid=4a6ogHaqocWfQM&w=500&h=236&q=under%20construction&ved=2ahUKEwj5zqTp2q-EAxX85LsIHb7vDZUQMygBegQIARBa)

### DISCLAIMER: This wiki documentation is under construction. It is planned to be completed by June 2024

## Summary

1. [What is ANTI-FASc](https://github.com/antonioscalaunina/ANTI-FASc/wiki#what-is-anti-fasc)
1. [License Notice](https://github.com/antonioscalaunina/ANTI-FASc/wiki#license-notice)
1. [Running ANTI-FASc](https://github.com/antonioscalaunina/ANTI-FASc/wiki#running-anti-fasc)
>  [Pre-process](https://github.com/antonioscalaunina/ANTI-FASc/wiki#pre-process)
1. [References](https://github.com/antonioscalaunina/ANTI-FASc/wiki#references)



## What is ANTI-FASc

ANTI-FASc (acronym for Automatic Numerical Tsunami Initial conditions: on-the-Fly rupture Areas and earthquake Scenarios) is a **free** and **open source** software platform aimed to the fast computation of large ensembles of slip distributions on complex non-planar fault interfaces (Maesano et al. 2017, Sci. Rep.; Tonini et al. 2021, GJI) such as the subducting plates. These slip models can be promptly used as initial conditions for the computation of tsunami scenarios in the framework of both Seismic-Probabilistic Tsunami Harzard Assessment (see Scala et al. 2020 PAGEOPH - Basili et al. 2021 Frontiers) and for real-time Probabilisitic Tsunami Forecasting (see Selva et al. 2021 Nature). All the released versions are available and can be downloaded at the following DOI: https://zenodo.org/doi/10.5281/zenodo.7101459.

The software is mainly targeted at **researchers and scientists in the field of seismology and tsunami science**, and to **tsunami services providers** who are interested in characterizing, with as much as possible physical accuracy, large number of realistic earthquake scenarios either to develop cutting-edge research analysis or to provide estimate of both long-term (e.g. Probabilistic Tsunami Hazard Assessment - PTHA) or short-term (e.g. Tsunami Early Warning) hazard estimation.

ANTI-FASc requires as input a description of the fault geometry reporting for each point of a predefined discreization the latitude, the longitude and the depth. As an example, ANTI-FASc is able to process files like the one at the following link https://raw.githubusercontent.com/antonioscalaunina/ANTI-FASc/main/utils/sz_slabs/kur_slab2_dep_02.24.18.xyz. Such kind of files have been made available for most of the subducting plates on the Earth thanks to the project Slab 2.0 (Hayes et al. 2018) and can be found at the webpage https://www.sciencebase.gov/catalog/item/5aa1b00ee4b0b1c392e86467.
The different steps leading from the initial geometrical description of the seismogenic area of interest to the computation of ensembles of stochastic slip distributions are summarized in Table 1 and will be described in details in the Section [Running ANTI-FASc](https://github.com/antonioscalaunina/ANTI-FASc/wiki#running-anti-fasc)


Table 1: Scheme of the different phase and modules of ANTI-FASc
| Phase | Algorithm | Description |
| :---: | :---: |:--- |
| Pre-process | Mesh Generation | The mesh is computed through a **Delaunay triangulation**: in this step, starting from the provided geometry a triangular mesh is computed. The user can select the maximum depth to be included in the mesh and the average size of the cells|
| | Source selection | In this step a certain number of possible rupturing area barycenters are selected. The user can make different choices for an optimal selection in this phase like the minimum distance of source barycenters from the mesh boundaries or minimum interdistance between selected barycenters. These choices depend on different possible applications and the size of the modelled events and hence require that users select the magnitude bins and one (or more) scaling laws between the magnitude and the geometry of the source|
| Processing | Rupture areas | In this phase, for each selected source (barycenter) a rupture surface is defined. The geometrical extension of the ruptures must be defined accordingly to the same magnitude sampling and scaling law(s) selected in the preprocess steps. The user can select either a circular or a rectangular shape |  
| | k<sup>-2</sup> slip distribution | For each of the selected rupture area a certain number of stochastic k<sup>-2</sup> slip distribution are realized. The user can select the number of distributions, the number of slip main asperities to be modelled and to impose either a depth-dependent or depth-independent rigidity/stress-drop model |
| Post-Process | Slip distribution plots | Within the distributed versions is included a simple MATLAB scripts allowing to plot the computed the slip distributions with the aim of preliminarily checking the outputs |


The Scheme is summarized in Figure 1

## License Notice

## Running ANTI-FASc

### Pre-process 

## References

Basili R. et al. (2021), The Making of the NEAM Tsunami Hazard Model 2018 (NEAMTHM18), Frontiers in Earth Science, DOI: http://www.doi.org/10.3389/feart.2020.616594

Hayes, G., 2018, Slab2 - A Comprehensive Subduction Zone Geometry Model: U.S. Geological Survey data release, https://doi.org/10.5066/F7PV6JNV.

Herrero and Murphy (2018), Self-similar slip distributions on irregular shaped faults, Geophysical Journal International, DOI: 10.1093/gji/ggy104

Maesano, F.E., Tiberti, M.M. and Basili, R. (2017), The Calabrian Arc: Three-dimensional modelling of the subduction interface, Scientific Reports DOI: 10.1038/s41598-017-09074-8

Murotani, S., Satake, K., and Fujii, Y. (2013), Scaling relations of seismic moment, rupture area, average slip, and asperity size for M~9 subduction-zone earthquakes, Geophysical Research Letters, 40, DOI: 10.1002/grl.50976.

Scala A. et al. (2020), Effect of Shallow Slip Amplification Uncertainty on Probabilistic Tsunami Hazard Analysis in Subduction Zones: Use of Long-Term Balanced Stochastic Slip Models, Pure and Applied Geophysics, DOI: 10.1007/s00024-019-02260-x

Selva, J., Lorito, S., Volpe, M. et al. (2021). Probabilistic tsunami forecasting for early warning. Nat Commun 12, 5677 (2021). DOI: 10.1038/s41467-021-25815-w

Strasser, F. O., Arango, M. C., & Bommer, J. J. (2010), Scaling of the source dimensions of interface and intraslab subduction-zone earthquakes with moment magnitude. Seismological Research Letters, DOI: 10.1785/gssrl.81.6.941.

Tonini et al. (2020), Importance of earthquake rupture geometry on tsunami modelling: The Calabrian Arc subduction interface (Italy) case study, Geophysical Journal International, DOI: 10.1093/gji/ggaa409

