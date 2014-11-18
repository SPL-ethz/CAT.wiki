On this page, general hints are given about the loaded values and functions in this demo case. If you want an overview and an explanation of the resulting plots, click [here](https://github.com/SPLIfA/CAT/wiki/Solution-Plots-Nucleation).

### Initial settings
<img src="http://129.132.152.20/CATWIKI/DemoCases/Nucleation/InitialSettings.png" title="InitialSettings"  width="400" />

<img src="http://129.132.152.20/CATWIKI/DemoCases/Nucleation/InitDistribution.png" title="InitialSettings"  width="400" />

The first field specifies the initial particle size distribution. Clicking on "Edit" opens a window which shows a preview of the chosen distribution. Moreover, the underlying grid can be specified by setting the number of grid points and the distance of the so called pivot elements.
In the second field the initial seed mass is set. 
The third field asks for the initial mass of the continuous medium, which gives the total mass of solvent and antisolvent. 

In the last field the initial concentration is set. Note that the concentration is defined as

![](http://129.132.152.20/CATWIKI/DemoCases/Dilution/DefConc.png)

and therefore it is dimensionless.

### Kinetics
<img src="http://129.132.152.20/CATWIKI/DemoCases/Nucleation/KineticsGUI.png" title="InitialSettings"  width="400" />

The growth rate is defined according to formula

![](http://129.132.152.20/CATWIKI/DemoCases/Dilution/GrowthRate_Equ.png)

where the first bracket is a logical expression (growth only if supersaturated), k is a constant and the last bracket denotes the driving force.

This time, the **nucleation rate** is non-zero. The nucleation rate is a function of supersaturation, temperature, moments of the distribution and time t. It is defined as an anonymous function.


