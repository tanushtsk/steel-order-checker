**The Problem:** Invoicing or creating product sheets from customer requirements or specifications tend to be error prone due to several factors. This project aims to create a better system to catch these errors sooner and rectify them seamlessly.

### Assumptions
##### Product Family
Starting with one: Circular Steel Pipes
##### Product Table Fields:
Note: MS is Mild Steel
- MS Pipe NB(Nominal Bore):
	- Inch
	- mm
* OD(Outer Diameter)
	* Inch
	* mm
* Light (Class-A) MS Pipes Weight
	* Thickness in mm
	* kg/meter
 * Medium (Class-B) MS Pipes Weight
	* Thickness in mm
	* kg/meter
 * Heavy (Class-C) MS Pipes Weight
	* Thickness in mm
	* kg/meter
##### Items that commonly get confused
These are items that are largely similar differing in only one or two dimensions which may easily be overlooked.
Eg. Similar OD but different thickness.

##### How would my System phrase vague requests by customers?
tbd

##### Order units
Customers order in both tonnes and piece count.

##### Minimum price per tonne or per piece
In ruppees, exact price tbd

##### Who can approve a held order
For the time being, anyone other than the person who entered it.
### AI Assistance
Project setup steps (Git, GitHub, venv, `.gitignore`, folder layout) were suggested by Claude.
This checklist and edits to `CLAUDE.md` (the project brief) were written by Claude from my interview notes and decisions.
All application code and tests are my own. Claude reviewed code and gave hints.

### Sources
[Mild Steel Round Pipe Weight Chart](https://www.aesteiron.com/ms-pipe-weight-chart.html)
[Steel Pipe Weight Chart](https://www.octalsteel.com/pdf/steel-pipe-weight-chart.pdf)
[Calculator For Seamless Circular Steel Pipes](https://www.maiak-m.bg/en/calculator/i2/Seamless-steel-pipes-circular.html)
