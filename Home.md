Welcome to the cgmodsel wiki!


## Pairwise Sparse + Low-Rank Models for Variables of Mixed Type

A standard pairwise model has one interaction parameter for each pair of variables, where here we consider binary/quantitative variables. 
In the natural sciences, one often finds sparse network structures. They result in sparse interaction parameters for the variables (for example, in the Ising model, variables interact only with neighbors in a grid structure).
In the social sciences, the observed interactions are often due to a few latent quantitative variables (for example, latent personality traits such as intelligence). The effect due to these latent quantitative variables induces a low-rank structure on the interaction parameters, very similar to factor models.
Pairwise sparse + low-rank models are the result of fusing factor and graphical models, yielding models where the interaction parameters are decomposed into sparse and low-rank components. 

This package provides with solvers for learning sparse + low-rank (S + L) decompositions for models with binary and quantitative variables. 
A demo on how to learn S + L models can be found in the script `quick_cgmod.py` in the main folder of the repository. After cloning the repository, you can run this file and try learning some models by yourself (basic instructions can be found in the demo file `quick_cgmod.py`).
Here are some example decompositions of pairwise sparse + low-rank models that have been learned from different datasets with binary and/or quantitative variables. The sparse component is respectively to the left, the low-rank component to the right.

Decomposition for the CFMT data (72 binary variables) <br>
<img src="https://github.com/franknu/cgmodsel/blob/master/plots/SLdecompCFMT.png" width="600">

Decomposition for the LSVT data (310 quantitative variables)
<img src="https://github.com/franknu/cgmodsel/blob/master/plots/SLdecompLSVT.png" width="600">

Decomposition for the HELP data (8 binary and 16 quantitative variables)
<img src="https://github.com/franknu/cgmodsel/blob/master/plots/SLdecompHELP.png" width="600">
