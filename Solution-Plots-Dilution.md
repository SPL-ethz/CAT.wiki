### Process Variables

In the plot process variables, the graphs show the temperature and total solvent and antisolvent mass profile, respectively.

<img src="http://129.132.152.104/CATWIKI/Matlab/DemoCases/Dilution/TempASolvProf.png" title="Profiles"  width="500" />

Both graphs can be separated into three regions:

Region I:   linear decrease of temperature while total mass stays constant<br>
Region II:  constant temperature while total mass increases <br>
Region III: linear decrease of temperature while total mass stays constant

### Concentration plot

<img src="http://129.132.152.104/CATWIKI/Matlab/DemoCases/Dilution/ConcPlot.png" title="Concentration"  width="250" />

Region I:   Drop because of consumption of solute due to growth<br>
Region II:  Dilution due to increase in total mass<br>
Region III: same as I

### Supersaturation plot

<img src="http://129.132.152.104/CATWIKI/Matlab/DemoCases/Dilution/SupersatPlot.png" title="Supersaturation"  width="250" />

Region I:   monotonous increase due to temperature drop<br>
Region II:  decrease because concentration decreases due to increase of total mass <br>
Region III: balance according to the following relation

![](http://129.132.152.104/CATWIKI/Matlab/DemoCases/Dilution/SatEqu.png)

where at the beginning, the denominator prevails, later the nominator.

### Operating system plot

In this plot the concentration is shown dependent on the temperature. Basically, the information from the concentration and supersaturation plot are represented in one plot. The three regions mentioned above can be recognized again. Furthermore, the graph shows that the system is supersaturated at any point.

<img src="http://129.132.152.104/CATWIKI/Matlab/DemoCases/Dilution/OperatingSystemPlot.png" title="OperatingSystem"  width="350" />

### PSD cumulative properties

In this plot, the 0-th and 3-rd moment of the distribution and the volume average length are plotted. The moments are defined as

![](http://129.132.152.104/CATWIKI/Matlab/DemoCases/Dilution/IthMoment.png)

and the volume average length is defined as

![](http://129.132.152.104/CATWIKI/Matlab/DemoCases/Dilution/VolumeAvLength.png).

<img width="350" src="http://129.132.152.104/CATWIKI/Matlab/DemoCases/Dilution/PSDCumPlot.png">

### PSDs 3D (time evolution)
<img width="500" src="http://129.132.152.104/CATWIKI/Matlab/DemoCases/Dilution/PSD3DPlot.png">