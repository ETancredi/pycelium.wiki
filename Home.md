# Welcome to the python_nsm wiki!

This is part of my PhD project to understand how antimicrobial resistance (AMR) evolves in hyphal complexes.

The inspiration for this project hails from the original Neighbour-Sensing Model of Filamentous Fungal Growth published by Meškaukas et al. roughly two decades ago. 

I'm hoping to turn this into a tool that biologists can use to interact with fungi and eventually use it to predict how AMR will evolve in silico.

## Overall Aims of the Project

### 1. Convert Java NSM into a Python-based Model

I went through the original java source code (thankfully provided open source by the original authors) of the Neighbour-Sensing Model to understand the key elements required to get it to run.

To stay true to source material, I retained the GUI element of the model (see README to try it out for yourself). 

### 2. Coding in Nuclei

My next challenge with this code is going to be to code in nuclei. It is our understanding that spontaneous mutations in nuclei may confer resistance to antimicrobials, allowing for the survival of these nuclei preferentially over those which are naive. 

Filamentous fungi are different from many other organisms in that a single "cell" (I say "cell" in quotations because they are not indeed truly separate cells) contains multiple nuclei, which continue to divide at the growing tip of the mycelium but seem to halt division thereafter. 

This brings me to where I am now... how do we do this? (I'm still figuring the part out, stay tuned).