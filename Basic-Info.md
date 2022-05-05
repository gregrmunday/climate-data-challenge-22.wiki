### Welcome to the climate-data-challenge-22 wiki!
***
Here's quick run down of what you'll need to run this code using Python:

###### Packages:
* Iris
* NumPy
* Matplotlib
* Pandas
* Cartopy

###### Data:
All the required projection + courtroom data is included in the repo under 'data'. 

###### Changing output from projections.py:
To use monthly data instead of annual, simply switch 'tas_annual' on lines 210, 212 and 215 for 'tas_monthly'.

To select specific courtroom 'tas' projections, change the 'i_court' counter on line 179.

###### CSV contents
The CSV file outputted from the script contains projected temperature data from the vicinity of magistrate buildings around the UK. This can be easily plotted as a timeseries for each building for the length of the projection.


