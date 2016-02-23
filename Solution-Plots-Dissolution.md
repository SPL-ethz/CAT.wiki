### Process Variables

In the plot process variables, the graphs show the temperature and total solvent and antisolvent mass profile, respectively.

<img src="http://129.132.152.104/CATWIKI/Matlab/DemoCases/Dissolution/TempASolvProf.png" title="Profiles"  width="500" />

The temperature graph can be separated into three regions:

Region I:   strong linear decrease of temperature<br>
Region II:  constant temperature <br>
Region III: low linear decrease of temperature

The total mass stays constant throughout the process.

### Concentration plot

<img src="http://129.132.152.104/CATWIKI/Matlab/DemoCases/Dissolution/ConcPlot.png" title="Concentration"  width="250" />

First, the concentration increases due to a temperature drop in the subsaturated state. <br>
The maximum is reached when the state switches from undersaturated to supersaturated (solubility curve, S=1). <br>
Afterwards, the concentration decreases again.

### Supersaturation plot

<img src="http://129.132.152.104/CATWIKI/Matlab/DemoCases/Dissolution/SupersatPlot.png" title="Supersaturation"  width="250" />

Region I:   monotonous increase due to temperature drop<br>
Region II:  constant when neither temperature nor total mass changes <br>
Region III: increase to 1 and afterwards balance according to the following relation

![](http://129.132.152.104/CATWIKI/DemoCases/Dilution/SatEqu.png)

where all time the decrease in the denominator prevails over the decrease in the nominator.

### Operating system plot

In this plot the concentration is shown dependent on the temperature. Basically, the information from the concentration and supersaturation plot are respresented in one plot. The three regions mentioned above can be recognized again. Note that it can nicely be seen that our process starts in the subsaturated domain.

<img src="http://129.132.152.104/CATWIKI/Matlab/DemoCases/Dissolution/OperatingSystemPlot.png" title="OperatingSystem"  width="350" />

### PSD cumulative properties

In this plot, the 0-th and 3-rd moment of the distribution and the volume average length are plotted. The moments are defined as

![](http://129.132.152.104/CATWIKI/DemoCases/Dilution/IthMoment.png)

and the volume average length is defined as

![](http://129.132.152.104/CATWIKI/DemoCases/Dilution/VolumeAvLength.png).

<img width="350" src="http://129.132.152.104/CATWIKI/Matlab/DemoCases/Dissolution/PSDCumPlot.png">

### PSDs 3D (time evolution)
<img width="550" src="http://129.132.152.104/CATWIKI/Matlab/DemoCases/Dissolution/PSD3DPlot.png">