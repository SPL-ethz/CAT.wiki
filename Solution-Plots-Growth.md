### Process Variables

In the plot process variables, the graphs show the temperature and total solvent and antisolvent mass profile, respectively.

<img src="http://129.132.152.20/CATWIKI/Matlab/DemoCases/SizeDepGrowth/TempASolvProf.png" title="Profiles"  width="500" />

The temperature graph can be separated into three regions:

Region I:   strong linear decrease of temperature<br>
Region II:  constant temperature <br>
Region III: lower linear decrease of temperature

The total mass stays constant throughout the process.

### Concentration plot

<img src="http://129.132.152.20/CATWIKI/Matlab/DemoCases/SizeDepGrowth/ConcPlot.png" title="Concentration"  width="250" />

The concentration decreases permanently because mass of the solute is taken away due to the growth rate.

### Supersaturation plot

<img src="http://129.132.152.20/CATWIKI/Matlab/DemoCases/SizeDepGrowth/SupersatPlot.png" title="Supersaturation"  width="250" />

The supersaturation plot is a representation of the following equation:

![](http://129.132.152.20/CATWIKI/DemoCases/Dilution/SatEqu.png)

where all of the time the decrease in the denominator prevails over the decrease in the nominator.

### Operating system plot

In this plot the concentration is shown dependent on the temperature. Basically, the information from the concentration and supersaturation plot are respresented in one plot. The three regions mentioned above can be recognized again. 

<img src="http://129.132.152.20/CATWIKI/Matlab/DemoCases/SizeDepGrowth/OperatingSystemPlot.png" title="OperatingSystem"  width="350" />

### Change in the distribution due to size dependent growth
Since in this case the growth rate is size dependent, bigger crystals grow faster than smaller ones. As a consequence, smaller particles at the outer part of the distribution curve are pushed further outside. This leads to a widening of the distribution plot. The following graph shows the inital distribution in blue and the final one in green.

<img src="http://129.132.152.20/CATWIKI/Matlab/DemoCases/SizeDepGrowth/Distribution_StartEnd.png" title="OperatingSystem"  width="350" />

### PSD cumulative properties

In this plot, the 0-th and 3-rd moment of the distribution and the volume average length are plotted. The moments are defined as

![](http://129.132.152.20/CATWIKI/DemoCases/Dilution/IthMoment.png)

and the volume average length is defined as

![](http://129.132.152.20/CATWIKI/DemoCases/Dilution/VolumeAvLength.png).

<img width="350" src="http://129.132.152.20/CATWIKI/Matlab/DemoCases/SizeDepGrowth/PSDCumPlot.png">

### PSDs 3D (time evolution)
<img width="500" src="http://129.132.152.20/CATWIKI/Matlab/DemoCases/SizeDepGrowth/PSD3DPlot.png">