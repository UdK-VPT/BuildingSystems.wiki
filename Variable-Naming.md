The following lists of variable names and subscribs shall be used for the implementation of models of the BuildingSystems library. In both lists the conventions of the Modelica Standard Library (MSL) and the Modelica IBPSA Library (https://ibpsa.github.io/project1) are generally considered.

#### 8.1 Variables

-   Greek symbols are expressed with their written-out name: alpha, beta, gamma etc..
-   Geometric variable names are described with their full names: length, with, diameter etc..
-   Dimensionless variables are abbreviated with two letters (Pr, Re, Gr, Nu etc.).
-   The dimension and size of a vector variable is declared with the variable name:

    ``` sourceCode
    Modelica.SIunits.Length posVec[3];
    ```

<table>
<colgroup>
<col width="13%" />
<col width="7%" />
<col width="26%" />
<col width="12%" />
<col width="40%" />
</colgroup>
<thead>
<tr class="header">
<th align="left">BuildingSystems</th>
<th align="left">Modelica IBPSA Library</th>
<th align="left">Meaning</th>
<th align="left">SI unit</th>
<th align="left">Modelica Type</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">A</td>
<td align="left">A</td>
<td align="left">Area</td>
<td align="left">m2</td>
<td align="left">Modelica.SIUnits.Area</td>
</tr>
<tr class="even">
<td align="left">abs</td>
<td align="left">abs</td>
<td align="left">Short-wave absorptance</td>
<td align="left">1</td>
<td align="left">BuildingSystems.Types.Absorptance</td>
</tr>
<tr class="odd">
<td align="left">alpha</td>
<td align="left"></td>
<td align="left">Convective heat transfer coeff.</td>
<td align="left">W/(m2.K)</td>
<td align="left">Modelica.SIUnits.SurfaceCoefficientOfHeatTransfer</td>
</tr>
<tr class="even">
<td align="left">angle</td>
<td align="left"></td>
<td align="left">Angle in radiant</td>
<td align="left">rad</td>
<td align="left">Modelica.SIUnits.Angle</td>
</tr>
<tr class="odd">
<td align="left">angleDeg</td>
<td align="left"></td>
<td align="left">Angle in degree</td>
<td align="left">deg</td>
<td align="left">BuildingSystems.Types.Angle_deg</td>
</tr>
<tr class="even">
<td align="left">beta</td>
<td align="left"></td>
<td align="left">Moisture transfer coefficient</td>
<td align="left">kg/(m2.Pa.s)</td>
<td align="left">BuildingSystems.Types.MoistureTransferCoefficient</td>
</tr>
<tr class="odd">
<td align="left">c</td>
<td align="left"></td>
<td align="left">Specific heat capacity</td>
<td align="left">J/(kg.K)</td>
<td align="left">Modelica.SIUnits.SpecificHeatCapacity</td>
</tr>
<tr class="even">
<td align="left">cp</td>
<td align="left"></td>
<td align="left">Spec. heat capacity (const. p)</td>
<td align="left">J/(kg.K)</td>
<td align="left">Modelica.SIUnits.SpecificHeatCapacityAtConstantPressure</td>
</tr>
<tr class="odd">
<td align="left">cv</td>
<td align="left"></td>
<td align="left">Spec. heat capacity (const. V)</td>
<td align="left">J/(kg.K)</td>
<td align="left">Modelica.SIUnits.SpecificHeatCapacityAtConstantVolume</td>
</tr>
<tr class="even">
<td align="left">C</td>
<td align="left">C</td>
<td align="left">Heat capacity</td>
<td align="left">J/K</td>
<td align="left">Modelica.SIUnits.HeatCapacity</td>
</tr>
<tr class="odd">
<td align="left">CLt</td>
<td align="left"></td>
<td align="left">Liquid transport conductance</td>
<td align="left">kg/(s.m)</td>
<td align="left">BuildingSystems.Types.CoefficientOfLiquidTransport</td>
</tr>
<tr class="even">
<td align="left">CMd</td>
<td align="left"></td>
<td align="left">Moisture diffusion conductance</td>
<td align="left">kg/(s.Pa)</td>
<td align="left">BuildingSystems.Types.CoefficientOfMoistureDiffusion</td>
</tr>
<tr class="odd">
<td align="left">CTh</td>
<td align="left"></td>
<td align="left">Thermal conductance</td>
<td align="left">W/K</td>
<td align="left">Modelica.SIUnits.ThermalConductance</td>
</tr>
<tr class="even">
<td align="left">diameter</td>
<td align="left">diameter</td>
<td align="left">Diameter</td>
<td align="left">m</td>
<td align="left">Modelica.SIUnits.Diameter</td>
</tr>
<tr class="odd">
<td align="left">distance</td>
<td align="left"></td>
<td align="left">Distance</td>
<td align="left">m</td>
<td align="left">Modelica.SIUnits.Length</td>
</tr>
<tr class="even">
<td align="left">dp</td>
<td align="left">dp</td>
<td align="left">Pressure difference</td>
<td align="left">Pa</td>
<td align="left">Modelica.SIUnits.PressureDifference</td>
</tr>
<tr class="odd">
<td align="left">dx,dy,dz</td>
<td align="left"></td>
<td align="left">Differential length in 3D space</td>
<td align="left">m</td>
<td align="left">Modelica.SIUnits.Length</td>
</tr>
<tr class="even">
<td align="left">epsilson</td>
<td align="left"></td>
<td align="left">Long-wave emittance</td>
<td align="left">1</td>
<td align="left">Modelica.SIUnits.Emissivity</td>
</tr>
<tr class="odd">
<td align="left">eta</td>
<td align="left"></td>
<td align="left">Efficiency</td>
<td align="left">1</td>
<td align="left">Modelica.SIUnits.Efficiency</td>
</tr>
<tr class="even">
<td align="left">ViewFac</td>
<td align="left"></td>
<td align="left">View factor</td>
<td align="left">1</td>
<td align="left">BuildingSystems.Types.ViewFactor</td>
</tr>
<tr class="odd">
<td align="left">h</td>
<td align="left">h</td>
<td align="left">Specific enthalpy</td>
<td align="left">J/kg</td>
<td align="left">Modelica.SIUnits.SpecificEnthalpy</td>
</tr>
<tr class="even">
<td align="left">height</td>
<td align="left"></td>
<td align="left">Height</td>
<td align="left">m</td>
<td align="left">Modelica.SIUnits.Length</td>
</tr>
<tr class="odd">
<td align="left">I</td>
<td align="left"></td>
<td align="left">Current</td>
<td align="left">A</td>
<td align="left">Modelica.SIUnits.Current</td>
</tr>
<tr class="even">
<td align="left">Irr</td>
<td align="left"></td>
<td align="left">Solar irradiation</td>
<td align="left">W/m2</td>
<td align="left">Modelica.SIUnits.RadiantEnergyFluenceRate</td>
</tr>
<tr class="odd">
<td align="left">k</td>
<td align="left">k</td>
<td align="left">Air path flow coefficient</td>
<td align="left">m3/(s.Pa)</td>
<td align="left">BuildingSystems.Types.FlowCoefficient</td>
</tr>
<tr class="even">
<td align="left">lambda</td>
<td align="left"></td>
<td align="left">Heat conductivity</td>
<td align="left">W/(m.K)</td>
<td align="left">Modelica.SIUnits.ThermalConductivity</td>
</tr>
<tr class="odd">
<td align="left">latitudeDeg</td>
<td align="left"></td>
<td align="left">Latitude of the location</td>
<td align="left">deg</td>
<td align="left">BuildingSystems.Types.Angle_deg</td>
</tr>
<tr class="even">
<td align="left">length</td>
<td align="left"></td>
<td align="left">Length</td>
<td align="left">m</td>
<td align="left">Modelica.SIUnits.Length</td>
</tr>
<tr class="odd">
<td align="left">longitudeDeg</td>
<td align="left"></td>
<td align="left">Longitude of the location</td>
<td align="left">deg</td>
<td align="left">BuildingSystems.Types.Angle_deg</td>
</tr>
<tr class="even">
<td align="left">n</td>
<td align="left">n</td>
<td align="left">Number of something (1,2,3,...)</td>
<td align="left">1</td>
<td align="left">Real</td>
</tr>
<tr class="odd">
<td align="left">m</td>
<td align="left">m</td>
<td align="left">Air path flow exponent</td>
<td align="left">1</td>
<td align="left">Real</td>
</tr>
<tr class="even">
<td align="left">m</td>
<td align="left">m</td>
<td align="left">Mass</td>
<td align="left">kg</td>
<td align="left">Modelica.SIUnits.Mass</td>
</tr>
<tr class="odd">
<td align="left">m_flow</td>
<td align="left">m_flow</td>
<td align="left">Mass flow rate</td>
<td align="left">kg/s</td>
<td align="left">Modelica.SIUnits.MassFlowRate</td>
</tr>
<tr class="even">
<td align="left">ny</td>
<td align="left"></td>
<td align="left">Kinematic viscosity</td>
<td align="left">m2/s</td>
<td align="left">Modelica.SIUnits.KinematicViscosity</td>
</tr>
<tr class="odd">
<td align="left">p</td>
<td align="left">p</td>
<td align="left">Pressure</td>
<td align="left">Pa</td>
<td align="left">Modelica.SIUnits.Pressure</td>
</tr>
<tr class="even">
<td align="left">P</td>
<td align="left">P</td>
<td align="left">Power</td>
<td align="left">W</td>
<td align="left">Modelica.SIUnits.Power</td>
</tr>
<tr class="odd">
<td align="left">posX,posY,PosZ</td>
<td align="left"></td>
<td align="left">Space coordinates (x,y,z dim.)</td>
<td align="left">m</td>
<td align="left">Modelica.SIUnits.Length</td>
</tr>
<tr class="even">
<td align="left">posVec[3]</td>
<td align="left"></td>
<td align="left">position vector (x,y,z coord.)</td>
<td align="left">m</td>
<td align="left">Modelica.SIUnits.Length</td>
</tr>
<tr class="odd">
<td align="left">phi</td>
<td align="left">phi</td>
<td align="left">Relative humidity</td>
<td align="left">1</td>
<td align="left">BuildingSystems.Types.RelativeHumidity</td>
</tr>
<tr class="even">
<td align="left">Pr</td>
<td align="left">Pr</td>
<td align="left">Prandtl number</td>
<td align="left">1</td>
<td align="left">Modelica.SIUnits.PrandtlNumber</td>
</tr>
<tr class="odd">
<td align="left">Q</td>
<td align="left">Q</td>
<td align="left">Heat</td>
<td align="left">J</td>
<td align="left">Modelica.SIUnits.Heat</td>
</tr>
<tr class="even">
<td align="left">Q_flow</td>
<td align="left">Q_flow</td>
<td align="left">Heat flow rate</td>
<td align="left">J/s</td>
<td align="left">Modelica.SIUnits.HeatFlowRate</td>
</tr>
<tr class="odd">
<td align="left">R</td>
<td align="left"></td>
<td align="left">Electrical resistance</td>
<td align="left">Ohm</td>
<td align="left">Modelica.SIUnits.Resistance</td>
</tr>
<tr class="even">
<td align="left">rho</td>
<td align="left">rho</td>
<td align="left">Density</td>
<td align="left">kg/m3</td>
<td align="left">Modelica.SIUnits.Density</td>
</tr>
<tr class="odd">
<td align="left">Re</td>
<td align="left">Re</td>
<td align="left">Reynolds number</td>
<td align="left">1</td>
<td align="left">Modelica.SIUnits.ReynoldsNumber</td>
</tr>
<tr class="even">
<td align="left">T</td>
<td align="left">T</td>
<td align="left">Thermodynamic temperature</td>
<td align="left">K</td>
<td align="left">Modelica.SIUnits.Temp_K</td>
</tr>
<tr class="odd">
<td align="left">tau</td>
<td align="left"></td>
<td align="left">Transmittance</td>
<td align="left">1</td>
<td align="left">Real</td>
</tr>
<tr class="even">
<td align="left">time</td>
<td align="left">time</td>
<td align="left">Time</td>
<td align="left">s</td>
<td align="left">Modelica.SIUnits.Time</td>
</tr>
<tr class="odd">
<td align="left">thickness</td>
<td align="left"></td>
<td align="left">Thickness</td>
<td align="left">m</td>
<td align="left">Modelica.SIUnits.Thickness</td>
</tr>
<tr class="even">
<td align="left">U</td>
<td align="left">U</td>
<td align="left">Internal energy</td>
<td align="left">J</td>
<td align="left">Modelica.SIUnits.Energy</td>
</tr>
<tr class="odd">
<td align="left">U</td>
<td align="left"></td>
<td align="left">Voltage</td>
<td align="left">V</td>
<td align="left">Modelica.SIUnits.Voltage</td>
</tr>
<tr class="odd">
<td align="left">UVal</td>
<td align="left"></td>
<td align="left">U-value</td>
<td align="left">W/(m2.K)</td>
<td align="left">Modelica.SIunits.CoefficientOfHeatTransfer</td>
</tr>
<tr class="even">
<td align="left">v</td>
<td align="left">v</td>
<td align="left">Velocity</td>
<td align="left">m/s</td>
<td align="left">Modelica.SIUnits.Velocity</td>
</tr>
<tr class="odd">
<td align="left">vVec[3]</td>
<td align="left"></td>
<td align="left">Velocity vector (x,y,z comp.)</td>
<td align="left">m/s</td>
<td align="left">Modelica.SIUnits.Velocity</td>
</tr>
<tr class="even">
<td align="left">vX, vY, vZ</td>
<td align="left"></td>
<td align="left">Velocity magnitude (x,y,z dim.)</td>
<td align="left">m/s</td>
<td align="left">Modelica.SIUnits.Velocity</td>
</tr>
<tr class="odd">
<td align="left">V</td>
<td align="left">V</td>
<td align="left">Volume</td>
<td align="left">m3</td>
<td align="left">Modelica.SIUnits.Volume</td>
</tr>
<tr class="even">
<td align="left">w</td>
<td align="left"></td>
<td align="left">Water content</td>
<td align="left">kg/m3</td>
<td align="left">Modelica.SIUnits.MassConcentration</td>
</tr>
<tr class="odd">
<td align="left">width</td>
<td align="left"></td>
<td align="left">Width</td>
<td align="left">m</td>
<td align="left">Modelica.SIUnits.Length</td>
</tr>
<tr class="even">
<td align="left">x</td>
<td align="left"></td>
<td align="left">Absolute humidity</td>
<td align="left">kg/kg</td>
<td align="left">Modelica.SIUnits.MassFraction</td>
</tr>
<tr class="odd">
<td align="left">Xi</td>
<td align="left">Xi</td>
<td align="left">Mass fraction of substance i</td>
<td align="left">kg/kg</td>
<td align="left">Modelica.SIUnits.MassFraction</td>
</tr>
</tbody>
</table>

#### 8.2 Subscripts of variable names
In general subscripts shall be combined with variable names by the use of the lowerCamelCase notation: e.g. vAir (velocity of the air).

<table>
<colgroup>
<col width="25%" />
<col width="15%" />
<col width="40%" />
</colgroup>
<thead>
<tr class="header">
<th align="left">BuildingsSystems</th>
<th align="left">Modelica IBPSA Library</th>
<th align="left">Meaning</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td align="left">Air</td>
<td align="left"></td>
<td align="left">Air</td>
</tr>
<tr class="even">
<td align="left">Amb</td>
<td align="left"></td>
<td align="left">Ambient</td>
</tr>
<tr class="odd">
<td align="left">Azi</td>
<td align="left"></td>
<td align="left">Azimuth</td>
</tr>
<tr class="even">
<td align="left">constant</td>
<td align="left">constant</td>
<td align="left">Constant value</td>
</tr>
<tr class="odd">
<td align="left">Dec</td>
<td align="left"></td>
<td align="left">Declination</td>
</tr>
<tr class="even">
<td align="left">Deg</td>
<td align="left"></td>
<td align="left">Degree</td>
</tr>
<tr class="odd">
<td align="left">Der</td>
<td align="left"></td>
<td align="left">Derivation</td>
</tr>
<tr class="even">
<td align="left">Dir</td>
<td align="left">Dir</td>
<td align="left">Direct</td>
</tr>
<tr class="odd">
<td align="left">Dif</td>
<td align="left">Dif</td>
<td align="left">Diffuse</td>
</tr>
<tr class="even">
<td align="left">flow</td>
<td align="left">flow</td>
<td align="left">Flow of energy or mass</td>
</tr>
<tr class="odd">
<td align="left">Hor</td>
<td align="left">Hor</td>
<td align="left">Horizontal</td>
</tr>
<tr class="even">
<td align="left">Hr</td>
<td align="left"></td>
<td align="left">Hour</td>
</tr>
<tr class="odd">
<td align="left">Inc</td>
<td align="left"></td>
<td align="left">Incident</td>
</tr>
<tr class="even">
<td align="left">Layers</td>
<td align="left"></td>
<td align="left">Layers of a construction</td>
</tr>
<tr class="odd">
<td align="left">Mean</td>
<td align="left"></td>
<td align="left">Mean value</td>
</tr>
<tr class="even">
<td align="left">Nodes</td>
<td align="left"></td>
<td align="left">Numerical nodes</td>
</tr>
<tr class="odd">
<td align="left">nominal</td>
<td align="left">nominal</td>
<td align="left">Nominal value</td>
</tr>
<tr class="even">
<td align="left">Sat</td>
<td align="left">Sat</td>
<td align="left">Saturation</td>
</tr>
<tr class="odd">
<td align="left">start</td>
<td align="left">start</td>
<td align="left">Start value</td>
</tr>
<tr class="even">
<td align="left">Til</td>
<td align="left">Til</td>
<td align="left">Tilted</td>
</tr>
<tr class="odd">
<td align="left">Tot</td>
<td align="left"></td>
<td align="left">Total</td>
</tr>
<tr class="even">
<td align="left">X, Y, Z</td>
<td align="left"></td>
<td align="left">Subscripts of the 3D space</td>
</tr>
<tr class="odd">
<td align="left">Ver</td>
<td align="left"></td>
<td align="left">Vertical</td>
</tr>
<tr class="even">
<td align="left">Zen</td>
<td align="left"></td>
<td align="left">Zenith</td>
</tr>
</tbody>
</table>

-   There are some exceptions for
    -   Flow variables: e.g. Q\_flow, m\_flow, ...
    -   Start variables: e.g. T\_start, p\_start ...
    -   Indices of ports: e.g. port\_a, port\_b, heatPort\_x1, heatPort\_x2, radiationPort\_in, radiationPort\_out ...
    -   Nominal variables: e.g. T\_nominal, m\_flow\_nominal ...
    -   Constant variables: e.g. x\_constant ...