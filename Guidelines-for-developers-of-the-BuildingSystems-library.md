# Guidelines for Modelica used within the BuildingSystems library (UdK Berlin)

Following guidelines are binding for the development within the BuildingSystems library. They based mainly on Conventions published by Annex60 and conventions of the Modelica Standard Library.   

## 1. General
*Some text*

### 1.1 
Class, instance and constant names are written in upper and lower case letters and may contain numbers, e.g., "ElectricCurrent". An underscore is only used at the end of a name to characterize a lower or upper index, e.g., "pin_a".

### 1.2
**Class names** start always with an upper case letter.

### 1.3
**Instance names**, i.e., names of component instances and of variables (with the exception of constants), start usually with a lower case letter with only a few exceptions if this is common sense (such as "T" for a temperature variable).

### 1.4
**Constant names**, i.e., names of variables declared with the "constant" prefix, start usually with a upper case letter with only a few exceptions if this is common sense  e.g. pi, cp.

### 1.5
The **instance name** of a component is always displayed in its icon (= text string "%name") in **blue color**. A connector class has the instance name definition in the diagram layer and not in the icon layer. If displayed, **parameter values**, e.g., resistance, mass, gear ratio, are displayed in the icon in **black color** in a smaller font size as the instance name.

### 1.6
First and second packages have usually the following subpackages: 

- **UsersGuide** containing an overall description of the library and how to use it.  
- **Examples** containing models demonstrating the usage of the library.  
- **Interfaces** containing connectors and partial models.  
- **Types** containing type, enumeration and choice definitions.  

### 1.7
Models, Functions and Blocks must be implemented file-wise, i.e. one model, function or block per file.

## 2. General
*some text*

### 2.1
The nomenclature used in the package Buildings.Utilities.Psychrometrics and in the package BuildingSystems is as follows,

* Uppercase `X` denotes mass fraction per total mass.
* Lowercase `x` denotes mass fraction per mass of dry air.
* The notation `z_xy` denotes that the function or block has output z and inputs x and y.
* The symbol `pW` denotes water vapor pressure, `TDewPoi` denotes dew point temperature, `TWetBul` denotes wet bulb temperature, and `TDryBul` (or simply `T`) denotes dry bulb temperature.

### 2.2
Names of models, blocks and packages should start with an upper-case letter and be a noun or a noun with a combination of adjectives and nouns. Use camel-case notation to combine multiple words, such as `HeatTransfer`.

### 2.3
Parameter and variables names are usually a character, such as `T` for temperature and `p` for pressure, or a combination of the first three characters of a word, such as `higPreSetPoi` for high pressure set point.

### 2.4
Comments should be added to each class (package, model, function etc.). The first character should be upper case. For one-line comments of parameters, variables and classes, no period should be used at the end of the comment.

### 2.5
All variables that have a physical correspondence, including physical ratios, must have a unit.   
Use (derived) SI units.
Non-SI units are to be kept at an absolute minimum, and they must be declared as <code>protected</code>.

## 3. General Style Convention
*some text*

### 3.1 
Partial classes and base classes that are not of interest to the user should be stored in a subdirectory called BaseClasses. Each other class except for constants must have an icon

### 3.2
Examples and validation models should be in directories such as *Valves.Examples* and *Valves.Validations*. A script for the regression tests must be added as described below.

### 3.3
In the case fluid flow systems implement components by extending the partial classes in Annex60.Fluid.Interfaces.

### 3.4
Use the full package names when instantiating a class.

## 4. Type Declarations
*some text*

### 4.1
Declare variables and final parameters that are not of interest to users as protected.

### 4.2
If a parameter value can range over a large region, do not provide a default value, i.e. nominal mass flow rates.

### 4.3
If a parameter value does not vary significantly, provide a default by using its start attribute.  Use  
`parameter Real eps(start=0.8)"Heat exchanger effectiveness";`   
instead of  
`parameter Real eps = 0.8 "Heat exchanger effectiveness";`.  
Providing default values for all parameters can lead to errors that are difficult to detect, since a modeller may have forgotten to provide a meaningful value (the model simulates, but gives wrong results due to wrong parameter values).

### 4.4
If a parameter value can be precomputed based on other parameters, set its default value to this equation. Use  
`parameter Medium.MassFlowRate m_flow_small(start = 1E-4*m_flow_nominal);`.

### 4.5
If a parameter value should not be changed by a user, use the `final` keyword.

### 4.6
For parameters and variables, provide values for the `min` and `max` attribute where applicable.
Be aware, that these bounds are not enforced by the simulator.
If the `min` and `max` attribute are set, each violation of these bounds
during the simulation may raise a warning. (Simulators may allow to supress these warnings.)

### 4.7
For any variable or parameter that may need to be solved numerically, provide a value for the `start` attribute 

### 4.8
Use types from `Modelica.SIunits` where possible.

### 4.9
Declare all public parameters before protected ones.

## 5. Equations and Algorithms
*some text*

### 5.1 
Avoid events where possible.

### 5.2
Only divide by quantities that cannot take on zero. For example, if `x `may take on zero, use `y=x`, not `1=y/x`, as the second version indicates to a simulator that it is save to divide by `x`.

### 5.3
Use the `assert` function to check for invalid values of parameters or variables, i.e. use
`assert(phi>=0, "Relative humidity must not be negative.")`

### 5.4
Use either graphical modelling or textual code. A class should only contain `connect()` rows or concrete equations - but not a mixture of both

### 5.5
For computational efficiency, equations shall where possible be differentiable and have a continuous first derivative.

### 5.6
Avoid equations where the first derivative with respect to another variable is zero. For example, if `x, y` are variables, and `x = f(y)`, avoid `y = 0` for `x<0` and `y=x^2` otherwise.  
The reason is that if a simulator tries to solve `0=f(x)`, then any value of `x <= 0` is a solution, which can cause instability in the solver.  

Note that this problem do not exist for constant functions, as their first derivate will replaced due to optimization within the  solver.

### 5.7
Do not replace an equation by a constant for a single value, unless the derivative of the original equation is zero for this value. If computing a pressure `dropdp` may involve computing a long equation, but one knows that the result is always zero if the volume flow rate `V_flow` is zero, one may be inclined to use a construct of the form:  
`dp = smooth(1, if V_flow == 0 then 0 else f(V_flow));`

The problem with this formulation is that for `V_flow=0`, the derivative is `dp/dV_flow = 0`. However, the limit `dp/dV_flow`, as `|V_flow|` tends to zero, may be non-zero. Hence, the first derivative has a discontinuity at `V_flow=0`, which can cause a solver to fail to solve the equation because the `smooth` statement declared that the first derivative exists and is continuous.

### 5.8
Make sure that the derivatives of equations are bounded on compact sets, i.e., instead of using `y=sign(x) * sqrt(abs(x))`, approximate the equation with a differentiable function that has a finite derivative near zero. Use functions from `Annex60.Utilities.Math` for this approximation.

### 5.9
Whenever possible, a Modelica tool should not have to do numerical differentiation.   
For example in Dymola, if your model translation log shows `Number of numerical Jacobians: 1` (or any number other than zero), then enter on the command line `Hidden.PrintFailureToDifferentiate = true;`.   
Next, translate the model again to see what functions cannot be differentiated symbolically. Then, implement symbolic derivatives for this function. 

### 5.10
Each `if … elseif` section needs an `else` condition even if the `else` condition contains just a message like `"This should never happen"`.

## 6 Functions
*some text*

### 6.1 
Use the `smoothOrder` annotation if a function is differentiable.

### 6.2
If a function is invertible, also implement its inverse function and use the `inverse` annotation. See `Annex60.Fluid.BaseClasses.FlowModels` for an example.

### 6.3
If a model allows a linearized implementation of an equation, then implement the linearized equation in an `equation` section and not in the `algorithm` section of a function. Otherwise, a symbolic processor cannot invert the linear equation, which can lead to coupled systems of equations.  See `Annex60.Fluid.BaseClasses.FlowModels` for an example.

## 7 Package Order
*some text*

### 7.1
Packages are first sorted alphabetically by the function `_sort_package_order`. That function is part of BuildingsPy and is called by  
`import buildingspy.development.refactor as r`  
`r.write_package_order(".", True)`

### 7.2
After alphabetical sorting, the following packages, if they exist, are moved to the front:   
`Tutorial`  
`UserGuide`  
`Examples`  

and the following packages, if they exist, are moved to the end:
`Data`  
`Types`  
`Validation`  
`Benchmarks`  
`Experimental`  
`Interfaces`  
`BaseClasses`  
`Internal`  
`Obsolete`  

The remaining classes are ordered as follows and inserted between the above list: First, models, blocks and records are listed, then functions, and then packages.

## 8 Documentation
*some text*

### 8.1 
Add a description string  to all parameters and variables, including protected ones.

### 8.2
Group similar variables using the `group` and `tab` annotation. For example use  
`parameter Modelica.SIunits.Time tau = 60 "Time constant at nominal flow"  annotation (Dialog(group="Nominal condition"));`  
or use  
`parameter Types.Dynamics substanceDynamics=energyDynamics "Formulation of substance balance" annotation(Evaluate=true, Dialog(tab = "Assumptions", group="Dynamics"));`

### 8.3
Add model documentation to the `info` section. Use following formats for documentation:
<p>
<table summary="summary" border="1" cellspacing="0" cellpadding="2" style="border-collapse:collapse;">
<colgroup>
   <col span ="1" style = "width: 30%;">
   <col span="1" style="width: 35%;">
   <col span="1" style="width: 35%;">
</colgroup>
<tr>
<th></th> 
<th>Code</th>
<th>Looks like...</th>
</tr>
<tr>
<td>Equations:</td>
<td>`<p> The polynomial has the form </p> <p align="center" style="font-style:italic;"> y = a<sub>1</sub> + a<sub>2</sub> x + a<sub>3</sub> x<sup>2</sup> + ...,  </p> <p> where <i>a<sub>1</sub></i> is ...`</td>
<td><p> The polynomial has the form </p> <p align="center" style="font-style:italic;"> y = a<sub>1</sub> + a<sub>2</sub> x + a<sub>3</sub> x<sup>2</sup> + ...,  </p> <p> where <i>a<sub>1</sub></i> is ...</td>       
</tr>
<tr>
<td>Time derivatives:</td>
<td>`<code>m&#775;</code>`</td>
<td><code>m&#775;</code></td>
</tr>
<tr>
<td>Tables:<br>(attribute "summary" must be set)</td>
<td>`<p><table summary="summary" border="1" cellspacing="0" cellpadding="2" style="border-collapse:collapse;"><tr><th>Header 1</th><th>Header 2</th>     </tr><tr><td>Data 1</td><td>Data 2</td></tr></table></p>`</td>
<td><p><table summary="summary" border="1" cellspacing="0" cellpadding="2" style="border-collapse:collapse;"><tr><th>Header 1</th><th>Header 2</th>     </tr><tr><td>Data 1</td><td>Data 2</td></tr></table></p></td>
</tr>
<tr>
<td>Figures:<br>(attribute "alt" must be set)</td>
<td>`<p align="center"><img alt="Image of ..." src="modelica://SomePath.png"/></p>`</td>
<td><p align="center"><img alt="Image of ..." src="modelica://Annex60/Resources/Images/Fluid/FixedResistances/FixedResistanceDpM.png"/></p></td>
</tr>
</table>
</p>

To create new figures, put the source file for the figure, preferably in svg format, in the same directory as the png file. svg files can be created with <http://inkscape.org/>, which works on any operating system. See for example the file in `Resources/Images/Examples/Tutorial/SpaceCooling/schematics.svg`.

### 8.4 
Add author information to the `revision` section.

### 8.5
Run a spell check.

### 8.6
Start headings with `<h4>`.

### 8.7
Add hyperlinks to other models using their full name, i.e. use  
`see <a href="modelica://Annex60.Fluid.Sensors.Density"> Annex60.Fluid.Sensors.Density</a>.`

### 8.8
To refer to names of parameters or variables in the documentation and revision sections, use the syntax `<code>...</code>`. Do not use `<tt>...</tt>`.

### 8.9
Add a default component name, such as `annotation(defaultComponentName="senDen", … )`,  to objects that will be used as drag and drop elements, as this automatically assigns them this name

### 8.10
Keep the line length to no more than around 80 characters.

### 8.11
For complex packages, provide a User's Guide, and reference the User's Guide in Annex60.UsersGuide.

### 8.12
Use the string "fixme" within development branches to mark passages, that still needs to be revises (i.e. to improve code, to fix bugs, … ). Before merging a branch into the master, all "fixme"s must be removed. Within the master, no "fixme" shall exist.

### 8.13
Always use html-tags with lower case.

### 8.14
<p>
<table summary="summary" border="1" cellspacing="0" cellpadding="2" style="border-collapse:collapse;">
<colgroup>
   <col span ="1" style = "width: 30%;">
   <col span="1" style="width: 35%;">
   <col span="1" style="width: 35%;">
</colgroup>
<tr>
<th></th> 
<th>Code</th>
<th>Looks like...</th>
</tr>
<tr>
<td>Suggested Template:</td>
<td>`<p>
A short introduction.
</p>
<h4>Main equations</h4>
<p>
xxx
</p>
<h4>Assumption and limitations</h4>
<p>
xxx
</p>
<h4>Typical use and important parameters</h4>
<p>
xxx
</p>
<h4>Options</h4>
<p>
xxx
</p>
<h4>Validation</h4>
<p>
Describe whether the validation was done using analytical validation, comparative model validation or empirical validation.
</p>
<h4>Implementation</h4>
<p>
xxx
</p>
<h4>References</h4>
<p>
xxx
</p>`</td>
<td>`<p>
A short introduction.
</p>
<h4>Main equations</h4>
<p>
xxx
</p>
<h4>Assumption and limitations</h4>
<p>
xxx
</p>
<h4>Typical use and important parameters</h4>
<p>
xxx
</p>
<h4>Options</h4>
<p>
xxx
</p>
<h4>Validation</h4>
<p>
Describe whether the validation was done using analytical validation, comparative model validation or empirical validation.
</p>
<h4>Implementation</h4>
<p>
xxx
</p>
<h4>References</h4>
<p>
xxx
</p></td>
</tr>
</table>
</p>

## 9. Unit Tests
*some text*

### 9.1 
Implement at least one unit test for every model and every function and run the unit tests. See unit test implementation.

### 9.2
Use `Annex60.Utilities.Diagnostics.AssertEquality` to cause a test to fail if the result is incorrect.

### 9.3
Ensure that no unit test requires a numerical Jacobian. If a numerical Jacobian is needed, improve the model.

