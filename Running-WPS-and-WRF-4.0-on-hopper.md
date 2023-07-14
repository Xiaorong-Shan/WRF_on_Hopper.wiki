WRF official online tutorial website: https://www2.mmm.ucar.edu/wrf/OnLineTutorial/

# Setup

## Start an interactive job on hopper
```
srun -p normal --mem 30g -t 0-04:00 -c 1 -N 1 --pty /bin/bash
```

## Download the input meteorological data.
https://github.com/HAQ-Lab/WRF_on_ARGO/wiki/Download-and-organize-NARR-data 


## Edit namelist.wps
To add: information on group grid domains
```
start_date = '1940-01-01_00:00:00','1940-01-01_00:00:00',
end_date   = '1940-02-28_18:00:00','1940-02-28_18:00:00',
interval_seconds = 21600
io_form_geogrid = 2,
...
geog_data_path = '/projects/HAQ_LAB/xshan2/WRF/data/all_data/WPS_GEOG/'
```
# Geogrid
## Use ncview to visualize domain 

Go to web:https://ondemand.orc.gmu.edu/pun/sys/dashboard/batch_connect/sessions

Click on **"Desktop"**, choose **"Intel"** as node type and then launch the session.

Go into the session and open the terminal. Then type


```
module load intel
module load impi
module load ncview
```

Then type **ncview** with script path and name to run it.

```
ncview /projects/HAQ_LAB/xshan2/WRF/WRF-4.4/WPS/namelist.wps
```

## Run Geogrid
First, edit the &share and &geogrid sections of the namelist.wps file for your particular domain set-up.

Next, run geogrid (output is in the format of 'geo_em.dxx.nc' - one file for each domain).
```
./geogrid.exe
```
If you run it successfully you will see "Successful completion of geogrid."

# Ungrib


4. Run the link_grib for each season. This will create many links in each seasonal directory (e.g., GRIBFILE.AAA). In addition, create a directory called `GRIBOUT` that will house the ungribbed files.
```
cd run_wint
../link_grib.csh merge/merged
mkdir GRIBOUT
cd ../run_spir
../link_grib.csh merge/merged
mkdir GRIBOUT
cd ../run_summ
../link_grib.csh merge/merged
mkdir GRIBOUT
cd ../run_fall
../link_grib.csh merge/merged
mkdir GRIBOUT
cd ..
```
5. Run ungrib in each seasonal directory. For example:
```
cd run_wint
./ungrib.exe  >&  ungrib_data.log
```
Check that `ungrib_data.log` says "SUCCESSFUL COMPLETION OF UNGRIB" near the bottom of the file. 
6. Clean up each directory:
```
cd run_wint
rm GRIBFILE*
cd ..
```
# Metgrid
## Setup
In each seasonal directory, perform the following:
```
cd run_wint
ln -s /projects/HAQ_LAB/lhennem/Build_WRF/WPS/metgrid.exe  metgrid.exe
ln -s /projects/HAQ_LAB/lhennem/Build_WRF/WPS/metgrid metgrid
ln -s /projects/HAQ_LAB/lhennem/Build_WRF/WPS/geo_em.* .
cd ..
```
## Run metgrid in each directory.
```
cd run_wint
./metrid.exe
```
Clean up
```
mkdir met_d01
mv met_em.d01*.nc met_d01
mkdir met_d02
mv met_em.d02*.nc met_d02
```


### Use ncview on hopper

