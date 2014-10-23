On this page, general hints are given about the loaded values and functions in this demo case. If you want an overview and an explanation of the resulting plots, click [here](https://github.com/SPLIfA/CAT/wiki/Solution-Plots).

###  Tool Tips
For each specification that has to be given or field that has to be filled, CAT provides a tool tip. By moving the cursor over the specification's name or over the field, it occurs as illustrated in the following graphic.
<table border="0"><tr> <td><img width="500" src="http://129.132.152.20/CATWIKI/ToolTips.png"></td></table>

###  Units
The standard units for the properties are:

 <table style="width:60%">
  <tr>
    <td>mass</td>
    <td>gramm</td>
  </tr>
  <tr>
    <td>length</td>
    <td>micrometers</td>
  </tr>
  <tr>
    <td>time</td>
    <td>seconds</td>
  </tr> 
  <tr>
    <td>temperature</td>
    <td>kelvin</td>
  </tr>
</table> 

Nevertheless, units are less important in CAT as long as the same units are used for different properties. Using the tip tool, it is also shown to which properties the units used have to be consistent with.

### Initial settings
<table border="0"><tr> <td><img width="400" src="http://129.132.152.20/CATWIKI/DemoCases/Dilution/InitialSettings.png"></td></table>
<table border="0"><tr> <td><img width="400" src="http://129.132.152.20/CATWIKI/DemoCases/Dilution/EditInitDistri.png"></td></table>
The first field specifies the initial particle size distribution. Clicking on "Edit" opens a window which shows a preview of the chosen distribution. Moreover, the underlying grid can be specified by setting the number of grid points and the distance of the so called pivot elements.
In the second field the initial seed mass is set. 
The third field asks for the initial mass of the continuous medium, which gives the total mass of solvent and antisolvent. 

In the last field the initial concentration is set. Note that the concentration is defined as

![](http://129.132.152.20/CATWIKI/DemoCases/Dilution/DefConc.png)

and therefore it is dimensionless.

### Process settings
In the first field the temperature profile is set. The default profile is a piecewise linear profile defining three regions. In the second field the profile for the antisolvent is defined. It is also a piecewise linear profile with the same regions but different values giving a different shape of the curve. The profiles will be [plotted](https://github.com/SPLIfA/CAT/wiki/Solution-Plots) automatically by solving the system.

### Thermodynamics and substance properties
Note that the solubility function is an anonymous function with up to two variables. The two variables are temperature (T) and antisolvent mass fraction (xm). However, the default function loaded in this case is a function of temperature only.

The shape factor for a cube is 1 (default). For a sphere it would be Pi/6 (where the characteristic length is the diameter).

### Kinetics
The growth rate is defined according to formula

![](http://129.132.152.20/CATWIKI/DemoCases/Dilution/GrowthRate_Equ.png)

where the first bracket is a logical expression (growth only if supersaturated), k is a constant and the last bracket denotes the driving force.

To get an overview and explanation of the solution plots, click [here](https://github.com/SPLIfA/CAT/wiki/Solution-Plots).