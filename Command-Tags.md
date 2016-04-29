## Intended Tags ##

#### Help and interaction ####
| char | name | description |
|:---|:---------|:----------------------------------|
| h | help | display the 'man' style help info for system |
| d | dublin-core | display the dc metadata structures supported by the system | 
|~~i~~|~~interactive~~|~~enter an interactive mode~~|

#### Configuration ####
| char | name | description |
|:---|:---------|:----------------------------------|
| c | config | path to a text file containing an alternative header arrangement | 
| s | shared | path to a shared.csv file containing shared fields info | 

#### Output Formats ####
| char | name | description |
|:---|:---------|:----------------------------------|
| C | csv | Create a single .csv file containing metadata for collection |
| M | mrk | Create .mrk file containing metadata for collection |
| J, j | json | Create .json file/s containing metadata for collection (one, or each) |
| X, x | xml | Create .xml file/s containing metadata for collection (one, or each) |
| z | zip | (optional) Zip the output | 


[note: big thanks to apache commons CLI library]