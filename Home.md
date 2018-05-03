Welcome to the BayesLands wiki!

**## Overview**
**BayesLands**, a Bayesian framework for [**Badlands**](https://github.com/badlands-model/pyBadlands) that fuses information obtained from complex forward models with observational data and prior knowledge. As a proof-of-concept, we consider a synthetic and real-world topography with two free  parameters, namely precipitation and erodibility, that we need to estimate through BayesLands. The results of the experiments shows that BayesLands yields a promising distribution of the  parameters. Moreover, the challenge in sampling due to multi-modality is presented through visualizing a likelihood surface that has a  range of suboptimal modes.

<div align="center">
    <img width=500 src="https://github.com/badlands-model/BayesLands/Examples/basin/images/elev_500kyr.png" alt="likelihood surface" title="Likelihood surface for the Crater Example."</img>
    <img width=500 src="https://github.com/badlands-model/BayesLands/Examples/basin/images/elev_500kyr.png" alt="etopo topography" title="Input Topography of the Continental Margin example"</img>
</div>
![Likelihood surface for Crater Example](BayesLands/doc/figures/likelihood_surface_crater.png)

### Usage Instructions

Installation: 
+ Git clone https://github.com/badlands-model/BayesLands.git
+ Stepwise instructions to install BayesLands and it's prerequisite python packages are provided in the **installation.txt** file.


+ bl_mcmc.py - File that executes an mcmc chain.

+ bl_preproc - File includes functions to crop rescale or edit input topographies to be used in the model.

+ bl_postproc - File used to produce figures for posterior distributions of the free parameters and time variant erosion deposition.

+ bl_surflikl - File used to generate the likelihood surface of the free parameters.

+ bl_topogenr - File used to generate the input and final-time topography used by the mcmc file. 
