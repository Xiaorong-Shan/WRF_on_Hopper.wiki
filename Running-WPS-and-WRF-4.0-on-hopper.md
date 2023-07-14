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

The purpose of UNGRIB is to unpack GRIB (GRIB1 and GRIB2) meteorological data and pack it into an [intermediate file format](https://www2.mmm.ucar.edu/wrf/OnLineTutorial/IM_files/index.php).

First, download data and place in a unique directory (it is not essential to place the data in a unique directory, but is recommended to maintain organization).

Here we use ERA5 dataset to simulate the meteorology for 1940. The [data downloading tutorial is here](https://mp.weixin.qq.com/s?__biz=MzU1OTgwNTU2Mg==&mid=2247484170&idx=1&sn=91321223d83fb1388532b03c49a4467e&chksm=fc10e61fcb676f09b33afa54e9f9a01d394f27c10ed59ac717127955286654ff1aaca915a130&mpshare=1&scene=23&srcid=0404FGZL0htvFEYlFGx0jvpP&sharer_sharetime=1680570412861&sharer_shareid=a694f8940316f7ba93b42fa65318b8e1#rd)

Then link (with the UNIX command ln) the correct Vtable 

```
ln -sf ungrib/Variable_Tables/Vtable.ECMWF Vtable
```

Link (with supplied script [link_grib.csh](https://www2.mmm.ucar.edu/wrf/OnLineTutorial/Basics/UNGRIB/data_link.php)) the input GRIB data

```
./link_grib.csh -sf /scratch/xshan2/WRF/data/ERA5/era*
```

Edit the &share and &ungrib sections of the namelist.wps file. You only need to pay attention to the following parameters:
start_date ; end_date ; interval_seconds ; prefix
Note: Normally one will leave the "prefix" set to "FILE", except in cases where this may overwrite data.

Run ungrib.exe (output will be intemediate files in the format of FILE:YYYY-MM-DD_hh - one file for each time)
```
./ungrib.exe
```
You can find a Chinese version tutorial [here](https://xg1990.com/blog/archives/206)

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

