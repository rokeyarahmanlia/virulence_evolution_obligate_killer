**Title:** When to attack and how: the evolution of quorum sensing thresholds and virulence factor production in obligate killer pathogens

**Summary:** This repository contains the Julia code used to produce all results and figures in the manuscript. 
We model a host–pathogen interaction in which bacteria use quorum sensing (QS) to switch from a non-virulent to a virulent state. 
The model is a system of six ordinary differential equations (ODEs) for:

| Parameter | Meaning                  
|-----------|---------------------------------------|
| B_g       | Non-virulent bacteria                 |
| B_v       | Virulent bacteria                     | 
| V_D       | Virulence factor that damages the host|
| V_I       | Immunosuppressive virulence factor    |
| I         | Host immunity                         |
| D         | Host damage                           |


Non-virulent bacteria switch to the virulent state once their density passes the QS threshold `Bx`. Virulent bacteria produce virulence factors. A fraction `s` goes to immune suppression (`V_I`) and the rest, `1 − s`, to host damage (`V_D`). 
Producing virulence factors slows the growth of virulent bacteria (the cost of virulence, set by `ρ`). The host dies when damage `D` reaches the threshold `D_threshold = 0.85`.
We study how the QS threshold `Bx` and the allocation `s` affect the outcome of infection in four regimes, which cross:
cost of virulence: low (`ρ = 0.01`) vs. costly (`ρ = 1`)
host immunity: efficient (`xe = 0.1`) vs. inefficient (`xe = 1.0`)
We measure pathogen fitness in three ways: (1) bacterial density at host death, (2) density divided by time to death, and (3) density multiplied by time to death.
Our results show that efficient host immunity favors greater investment in immunosuppressive factors, especially when the cost of virulence is low. 
In contrast, when virulence production is costly and immunity is strong, pathogen fitness exhibits a sharp optimum with respect to the quorum-sensing threshold. 
If bacteria activate too early or too late, their fitness drops sharply - a pattern we refer to as a "cliff-edge" optimum.
For more details about the model, check 

**Software, code and package versions**
Julia Version 1.11.9
Operating system windows 11

|Package                    |version
|---------------------------|---------|
|ComponentArrays            |v0.15.50 |
|DifferentialEquations      |v8.0.3   |
|Distributions              |v0.25.134|
|IJulia                     |v1.34.4  |
|LaTeXStrings               |v1.4.1   |
|Optimization               |v5.9.1   |
|OptimizationOptimJL        |v0.4.21  |
|OptimizationPolyalgorithms |v0.3.11  |
|Parameters                 |v0.13.1  |
|Plots                      |v1.41.6  |
|SciMLSensitivity           |v7.119.12|

**How to run the code**
Install Julia 1.11.9 from https://julialang.org/downloads/.
Download this repository and open Julia in its folder.
Install the packages.
Open Time_dynamics_Fig1-4.ipynb and --> Run All. Do the same for Contour_fitness_Fig5-7.ipynb.




