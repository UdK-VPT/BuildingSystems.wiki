Documention of Modelica code can be exported to HTML. Still, it is necessary to use correct syntax such that the documentation can be interpreted in the right way.

### Typical Errors
The following rules fixed 90% of syntac errors/warnings:

<p> <table summary="summary" border="0" cellspacing="0" cellpadding="2" style="border-collapse:collapse;"> <tr><th>Never use</th> <th>Always use</th> <th>Comment</th> </tr>
<tr> <td> `<br>` </td> <td> `<br/>` </td> <td> tags must be closed </td> </tr>
<tr> <td> `<HTML>` or `&QUOT;` </td> <td> `<html>` or `&quot;` </td> <td>tags must be lowercase</td> </tr>
<tr> <td> `size=5` or `cellspacing=0` </td> <td> `size=\"5\"` and `cellspacing=\"0\"` </td> <td>double quotes around values, double quotes must be escaped</td> </tr>
<tr> <td> `x > 3` or `<` </td> <td> `x &gt 3;` or `&lt;` </td> <td>< and > are special characters</td> </tr>    
<tr> <td> `->` or `<-` </td> <td> `&rarr;` or `&larr;` </td> <td>< and > are special characters</td> </tr>   
<tr> <td> `<p><h4>Title</h4></p>` </td> <td> `<h4>Title</h4>` </td> <td>headers and lists already create paragraphs</td> </tr>  
</table></p>

### Checking HTML Automatically
There exist several tools to check the HTML syntax for errors.

**Buildings.py with HTML-tidy**  
[BuildingsPy](https://github.com/lbl-srg/BuildingsPy) can validate the HTML documentation.  
To install it, run `pip install -U buildingspy` (and possibly also `pip install -U pytidylib`).  
You will also need the `libtidy.dll` from [http://tidy.sourceforge.net/](http://tidy.sourceforge.net/).

Then you can run the following Python 2.7 script (remember to change the path):
```Python
import os
import buildingspy.development.validator as v
moLibPath = '[PATH TO THE MODELICA LIBRARY ON YOUR MACHINE]'

val = v.Validator()
errStr = val.validateHTMLInPackage(moLibPath)
print(errStr)
```

**htmlhint package of Atom editor**  
Experience shows, that BuildingsPy and HTML tidy did not find all the warnigns/errors!
In addtion one could use the [Atom.io](https://atom.io/) editor with the [htmlhint package](https://atom.io/packages/linter-htmlhint) to check the HTML syntax.
