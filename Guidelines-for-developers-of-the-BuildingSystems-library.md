Following guidelines are binding for the development within the BuildingSystems library and concerns therefore mostly the usage of Modelica.  
They based mainly on conventions published by Annex60 and conventions of the Modelica Standard Library and have been adapted at the research group VPT (UdK Berlin). 

***

### History
- 2015-07-24: Initial Release 

## 1. Namespaces and graphical representation
Guidelines regarding the namespace for Modelica objects, i.e. allowed characters, upper- or lowercase, differences between objects. 

#### 1.1 General
Class, instance and constant names are written in upper and lower case letters and may contain numbers, e.g., "ElectricCurrent". An underscore is only used at the end of a name to characterize a lower or upper index, e.g., "pin_a".

#### 1.2 Class Names
**Class names** start always with an upper case letter.

#### 1.3 Instance Names
**Instance names**, i.e., names of component instances and of variables (with the exception of constants), start usually with a lower case letter with only a few exceptions if this is common sense (such as "T" for a temperature variable).

#### 1.4 Constant Names
**Constant names**, i.e., names of variables declared with the "constant" prefix, start usually with a upper case letter with only a few exceptions if this is common sense  e.g. pi, cp.

#### 1.5 Parameter and Variable Names
Parameter and variables names are usually a character, such as `T` for temperature and `p` for pressure, or a combination of the first three characters of a word, such as `higPreSetPoi` for high pressure set point.   
**TODO:** Crossref to list of variables!

#### 1.6 Model, Block and Package Names
Names of models, blocks and packages should start with an upper-case letter and be a noun or a noun with a combination of adjectives and nouns. Use camel-case notation to combine multiple words, such as `HeatTransfer`.

#### 1.7 Nomenclature
The nomenclature used in the package Buildings.Utilities.Psychometric and in the package BuildingSystems is as follows:

- Uppercase `X` denotes mass fraction per total mass.
- Lowercase `x` denotes mass fraction per mass of dry air.
- The notation `z_xy` denotes that the function or block has output `z` and inputs `x` and `y`.
- The symbol `pW` denotes water vapour pressure, `TDewPoi` denotes dew point temperature, `TWetBul` denotes wet bulb temperature, and `TDryBul` (or simply `T`) denotes dry bulb temperature.

#### 1.8 Displayed Names
- The **instance name** of a component is always displayed in its icon (= text string "%name") in **blue colour**. A connector class has the instance name definition in the diagram layer and not in the icon layer. 
- If displayed, **parameter values**, e.g. resistance, mass, gear ratio, are displayed in the icon in **black colour** in a smaller font size as the instance name.

## 2. Architecture
Guidelines regarding the structure of the library. 

#### 2.1 Alphabetically Order of Packages
Packages are first sorted alphabetically by the function `_sort_package_order`. That function is part of BuildingsPy and is called by  
`import buildingspy.development.refactor as r`  
`r.write_package_order(".", True)`

#### 2.2 Top-Level Packages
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

#### 2.3 Mandatory Subpackages
First and second level packages have usually the following subpackages: 

- **UsersGuide** containing an overall description of the library and how to use it.  
- **Examples** containing models demonstrating the usage of the library.  
- **Interfaces** containing connectors and partial models.  
- **Types** containing type, enumeration and choice definitions.  

#### 2.4 Filewise Implementation
Models, Functions and Blocks must be implemented file-wise, i.e. one model, function or block per file.

#### 2.5 Partial Classes
Partial classes and base classes that are not of interest to the user should be stored in a subdirectory called BaseClasses. Each other class except for constants must have an icon

#### 2.6 Examples
Examples and validation models should be in directories such as *Valves.Examples* and *Valves.Validations*. A script for the regression tests must be added as described below.

#### 2.7 Fluid Flow Systems
In the case of fluid flow systems, implement components by extending the partial classes in Annex60.Fluid.Interfaces.

#### 2.8 Instantiating a Class
Use the full package names when instantiating a class.

#### 2.9 Comments
Comments should be added to each class (e.g. package, model, function). The first character should be upper case. For one-line comments of parameters, variables and classes, no period should be used at the end of the comment.

## 3. Type Declarations
Guidelines regarding the declaration of types, i.e. default values, value range or units. 

#### 3.1 Protected
Declare variables and final parameters that are not of interest to users as protected.

#### 3.2 Skipping Default Value
If a parameter value can range over a large region, do not provide a default value, i.e. nominal mass flow rates.

#### 3.3 Using Default Value
If a parameter value does not vary significantly, provide a default by using its start attribute.  Use  
`parameter Real eps(start=0.8)"Heat exchanger effectiveness";`   
instead of  
`parameter Real eps = 0.8 "Heat exchanger effectiveness";`.  
Providing default values for all parameters can lead to errors that are difficult to detect, since a modeller may have forgotten to provide a meaningful value (the model simulates, but gives wrong results due to wrong parameter values).

#### 3.4 Precomputed Default Value
If a parameter value can be precomputed based on other parameters, set its default value to this equation. Use  
`parameter Medium.MassFlowRate m_flow_small(start = 1E-4*m_flow_nominal);`.

#### 3.5 Final
If a parameter value should not be changed by a user, use the `final` keyword.

#### 3.6 Min/Max
For parameters and variables, provide values for the `min` and `max` attribute where applicable.
Be aware, that these bounds are not enforced by the simulator.
If the `min` and `max` attribute are set, each violation of these bounds
during the simulation may raise a warning. (Simulators may allow to suppress these warnings.)

#### 3.7 Start
For any variable or parameter that may need to be solved numerically, provide a value for the `start` attribute 

#### 3.8 SIUnits
All variables that have a physical correspondence, including physical ratios, must have a unit. Use (derived) SI units, and where possible, use types from `Modelica.SIunits`. Non-SI units are to be kept at an absolute minimum, and they must be declared as <code>protected</code>.

#### 3.9 Order of public and protected
Declare all public parameters before protected ones.

## 4. Equations and Algorithms
Guidelines regarding the use of numerical operations. 

### 4.1 Events
Avoid events where possible.

#### 4.2 Division
Only divide by quantities that cannot take on zero. For example, if `x `may take on zero, use `y=x`, not `1=y/x`, as the second version indicates to a simulator that it is save to divide by `x`.

#### 4.3 Assert
Use the `assert` function to check for invalid values of parameters or variables, i.e. use
`assert(phi>=0, "Relative humidity must not be negative.")`

#### 4.4 Graphical Modelling vs. Textual Code
Use either graphical modelling or textual code. A class should only contain `connect()` rows or concrete equations - but not a mixture of both

#### 4.5 Continuously Differentiable Equations
For computational efficiency, equations shall where possible be differentiable and have a continuous first derivative.

#### 4.6 Differentiable Equations
Avoid equations where the first derivative with respect to another variable is zero. For example, if `x, y` are variables, and `x = f(y)`, avoid `y = 0` for `x<0` and `y=x^2` otherwise.  
The reason is that if a simulator tries to solve `0=f(x)`, then any value of `x <= 0` is a solution, which can cause instability in the solver.  

Note that this problem does not exist for constant functions, as their first derivative will replaced due to optimization within the  solver.

#### 4.7 Replacing Equations
Do not replace an equation by a constant for a single value, unless the derivative of the original equation is zero for this value. If computing a pressure `dropdp` may involve computing a long equation, but one knows that the result is always zero if the volume flow rate `V_flow` is zero, one may be inclined to use a construct of the form:  
`dp = smooth(1, if V_flow == 0 then 0 else f(V_flow));`

The problem with this formulation is that for `V_flow=0`, the derivative is `dp/dV_flow = 0`. However, the limit `dp/dV_flow`, as `|V_flow|` tends to zero, may be non-zero. Hence, the first derivative has a discontinuity at `V_flow=0`, which can cause a solver to fail to solve the equation because the `smooth` statement declared that the first derivative exists and is continuous.

#### 4.8 Bounded Equations
Make sure that the derivatives of equations are bounded on compact sets, i.e., instead of using `y=sign(x) * sqrt(abs(x))`, approximate the equation with a differentiable function that has a finite derivative near zero. Use functions from `Annex60.Utilities.Math` for this approximation.

#### 4.9 Numerical Jacobians
Whenever possible, a Modelica tool should not have to do numerical differentiation.   
For example in Dymola, if your model translation log shows `Number of numerical Jacobians: 1` (or any number other than zero), then enter on the command line `Hidden.PrintFailureToDifferentiate = true;`.   
Next, translate the model again to see what functions cannot be differentiated symbolically. Then, implement symbolic derivatives for this function. 

#### 4.10 If... ElseIf... Else
Each `if  elseif` section needs an `else` condition even if the `else` condition contains just a message like `"This should never happen"`.

## 5 Functions
Guidelines regarding the use of functions. 

#### 5.1 SmoothOrder
Use the `smoothOrder` annotation if a function is differentiable.

#### 5.2 Inverse
If a function is invertible, also implement its inverse function and use the `inverse` annotation. See `Annex60.Fluid.BaseClasses.FlowModels` for an example.

#### 5.3 Linearised Equation
If a model allows a linearised implementation of an equation, then implement the linearised equation in an `equation` section and not in the `algorithm` section of a function. Otherwise, a symbolic processor cannot invert the linear equation, which can lead to coupled systems of equations.  See `Annex60.Fluid.BaseClasses.FlowModels` for an example.

## 6 Documentation
Guidelines regarding the topic of documentation. Note, that without a good documentation, your code is very likely to be unreadable even for yourself in a year from now. So spend some time on documentation, as long as you still have an idea, what your code is doing. 

#### 6.1  Description String
Add a description string  to all parameters and variables, including protected ones.

#### 6.2 Graphical Documentation of Variables
Group similar variables using the `group` and `tab` annotation. For example use  
`parameter Modelica.SIunits.Time tau = 60 "Time constant at nominal flow"  annotation (Dialog(group="Nominal condition"));`  
or use  
`parameter Types.Dynamics substanceDynamics=energyDynamics "Formulation of substance balance" annotation(Evaluate=true, Dialog(tab = "Assumptions", group="Dynamics"));`

#### 6.3 Info Section
Add model documentation to the `info`section. 

* To document equations, use the format:  
`<p>`  
`The polynomial has the form`  
`</p>`  
`<p align="center" style="font-style:italic;">`  
`y = a<sub>1</sub> + a<sub>2</sub> x + a<sub>3</sub> x<sup>2</sup> + ...,`  
`</p>`  
`<p>`  
`where <i>a<sub>1</sub></i> is ...`  
which looks like:
<p>
The polynomial has the form
</p>
<p align="center" style="font-style:italic;">
y = a<sub>1</sub> + a<sub>2</sub> x + a<sub>3</sub> x<sup>2</sup> + ...,
</p>
<p>
where <i>a<sub>1</sub></i> is ...

* To denote time derivatives, such as for mass flow rate, use `<code>m&#775;</code>` which looks like <code>m&#775;</code>.

* To format tables, use following format. Each table must have set a summary attribute.   
`<p>`  
`<table summary="summary" border="0" cellspacing="0" cellpadding="2" style="border-collapse:collapse;">`  
`<tr><th>Header 1</th>       <th>Header 2</th>     </tr>`  
`<tr><td>Data 1</td>         <td>Data 2</td>       </tr>`  
`</table>`  
`</p>`  
which looks like: 
<p>
<table summary="summary" border="0" cellspacing="0" cellpadding="2" style="border-collapse:collapse;">
<tr><th>Header 1</th>       <th>Header 2</th>     </tr>
<tr><td>Data 1</td>         <td>Data 2</td>       </tr>
</table>
</p>

* To include figures, place the figure into a directory in Annex60/Resources/Images/ that has the same name as the full package. Each figure must have set an alt attribute. To create new figures, put the source file for the figure, preferably in svg format, in the same directory as the png file. svg files can be created with http://inkscape.org/, which works on any operating system. See for example the file in Resources/Images/Examples/Tutorial/SpaceCooling/schematics.svg. For example, use  
`</p>`  
`<p align="center">`  
`<img alt="Image of ..."`  
`src="modelica://Annex60/Resources/Images/Fluid/FixedResistances/FixedResistanceDpM.png"/>`  
`</p>`  
`<p>`

#### 6.4 Author Information
Add author information to the `revision` section.

#### 6.5 Spell check
Run a spell check.

#### 6.6 Level of Headings
Start headings with `<h4>`.

#### 6.7 Hyperlinks
Add hyperlinks to other models using their full name, i.e. use  
`see <a href="modelica://Annex60.Fluid.Sensors.Density"> Annex60.Fluid.Sensors.Density</a>.`

#### 6.8 References
To refer to names of parameters or variables in the documentation and revision sections, use the syntax `<code>...</code>`. Do not use `<tt>...</tt>`.

#### 6.9 Default Component Name
Add a default component name, such as `annotation(defaultComponentName="senDen",  )`, to objects that will be used as drag and drop elements, as this automatically assigns them this name

#### 6.10 Line Length
Keep the line length to no more than around 80 characters.

#### 6.11 User Guide
For complex packages, provide a User's Guide, and reference the User's Guide in Annex60.UsersGuide.

#### 6.12 FixMe
Use the string "fixme" within development branches to mark passages, that still needs to be revises (i.e. to improve code, to fix bugs,  ). Before merging a branch into the master, all "fixme"s must be removed. Within the master, no "fixme" shall exist.

#### 6.13 HTML-Tags
Always use html-tags with lower case.

#### 6.14 Template
Suggested Template:  

`<p>`  
`A short introduction.`  
`</p>`  
`<h4>Main equations</h4>`  
`<p>`  
`xxx`  
`</p>`  
`<h4>Assumption and limitations</h4>`  
`<p>`  
`xxx`  
`</p>`  
`<h4>Typical use and important parameters</h4>`  
`<p>`  
`xxx`  
`</p>`  
`<h4>Options</h4>`  
`<p>`  
`xxx`  
`</p>`  
`<h4>Validation</h4>`  
`<p>`  
`Describe whether the validation was done using analytical validation, comparative model validation or empirical validation.`  
`</p>`  
`<h4>Implementation</h4>`  
`<p>`  
`xxx`  
`</p>`  
`<h4>References</h4>`  
`<p>`  
`xxx`  
`</p>`

which looks like:  
<p>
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
</p>

## 7. Unit Tests
Guidelines regarding unit tests. Even if testing is the first thing, that is going to be dropped when faced with deadlines - you (and let us be honest - this is true for most developers) should rethink this strategy. It is quite similar to the point documentation: The small amount of extra time you invest now, will save you much (really much) time in future, when you have to find the source of some new and totally unexpected behaviour of your code. 

#### 7.1 Existence of Unit Tests
Implement at least one unit test for every model and every function and run the unit tests. See unit test implementation.

#### 7.2 Using Asserts
Use `Annex60.Utilities.Diagnostics.AssertEquality` to cause a test to fail if the result is incorrect.

#### 7.3 Avoid Numerical Jacobians in Unit Tests
Ensure that no unit test requires a numerical Jacobian. If a numerical Jacobian is needed, improve the model.
