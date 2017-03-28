The `BuildingSystems` library contains elements of the [Annex60](https://github.com/iea-annex60/modelica-annex60) library. Executing following steps will integrate the up-to-date version of these components. 

###Step 1: get up to date
Pull the latest version of the master branch of each Annex60 and BuildingSystems.
Both libraries should be stored in a directory with a name that is different from the lib name.
Open both libraries in OpenModelica to make sure they have correct `package.order`.

###Step 2: remove untracked files
[git clean](https://git-scm.com/docs/git-clean) can be used to remove untracked/ignored files.  
Run in both the Annex60 and the BuildingSystems directory some or all of the following commands:  
`git clean -ndX `    
`git clean -fdX`  
`git clean -ndx `    
`git clean -fdx`  
to make sure no `*.mat` files or similar are copied.  
In Annex60, one can manually remove files like `legal.html` that are not required in BuildingSystems. 
Do not commit these changes.

###Step 3: create a new branch
Open the BuildingSystems directory and create a new branch, e.g. `issue88_Annex60`.

###Step 4 (optional): run ttws to avoid whitespace and other trivial commits
* Run `ttws` on BuildingSystems and commit the changes.
* Run `ttws --strip` on BuildingSystems and commit the changes.
* Run `ttws --clean` on BuildingSystems and commit the changes.

This assumes Annex60 uses `ttws` on a regular basis

###Step 5: run the merge script
The merge script is part of BuildingsPy.   
The version on PyPi is (currently) outdated,   
Install the latest [lbl-srg/BuildingyPy](https://github.com/lbl-srg/BuildingsPy) master instead,
by running th command:  
`python -m pip install --upgrade git+https://github.com/lbl-srg/BuildingsPy@master`.  
If necessary, edit the list of excluded packages in `merger.py`.  
If necessary, edit the `package.order` sorting in `refactor.py`.  

To actually merge Annex60 into BuildingSystems run the following script with Python 2.7:

```Python
import os
import sys
BuildingsPyPath = os.path.normpath('[PATH ON YOUR MACHINE]\\BuildingsPy')
sys.path.insert(0, BuildingsPyPath)
import buildingspy.development.merger as m
annexDir = '[PATH TO Annex60 DIRECTORY ON YOUR MACHINE]'
buildingSystemsDir = '[PATH TO BuildingSystems DIRECTORY ON YOUR MACHINE]'
mer = m.Annex60(annexDir, buildingSystemsDir)
mer.merge()
```
Once the merge script has finished, check the result using  
`~\Documents\Dymola>moparser.exe -rl BSgithub\BuildingSystems`  
and open the library in OpenModelica to check the `package.order`.  
If the library opens without warnings, create a commit.
In the commit message, mention the Annex60 SHA hash of the commit that was used.

###Step 6: Pull request
Check the code using all available methods, then create a pull request.
