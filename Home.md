Welcome to the py-ncepbufr wiki!

# Plotting radial wind observations

## 1. polar_l2rw - Used to plot radial wind observation from level 2 bufr format.
### Method 1: Plot at a single instance in time.
`cd py-ncepbufr/polar_l2rw/plot_drw` and modify `run_l2rw_plot.ksh.qsub` for desired:
* date (ANAL_TIME)
* path to observations (OBS_PATH)
* station id (staid)
* radial wind or reflectivity (field)
* elevation angle (anel0)

`ksh [qsub] run_l2rw_plot.ksh.qsub`

OUTPUT - should look like the following:
> 1 NC006027 2015103018\
2 NC006027 2015103018\
3 NC006027 2015103017\
4 NC006027 2015103017\
...\
356 / 360\
357 / 360\
358 / 360\
359 / 360

Files produced:
* l2rwbufr.table - ignore this, it is just needed by the program
* KGRK_0.48_201510301805.png - this is a plot of the observations
* KGRKstats2015103018 - this is a short text document with info about the single value standard deviation, mean, and variance of the observations.

### Method 2: Plot averaged over a time window (no spatial averaging).
`cd py-ncepbufr/polar_l2rw/plot_drw_time_window` and modify `plot_radar_polar_timew.py` for desired:
* path to observation file (OBS_FILE)
* bufr message type (message_type1 & message_type2)
* date (date)
* station id (STAID)
* elevation angle (anel0)
* size of elevation angle height (del_anel)
* size of observation time window (del_time; 0.5 = +/- 30 min or 1 hour time window)

`ksh [qsub] run_timew.ksh` (you'll also want to modify the path in this file before running)

OUTPUT - should look like the following:
> Average obs with time window of 30.0 minutes\
14086 NC006027 2015103017 30.0 30.0\
14087 NC006027 2015103017 30.0 30.0\
14088 NC006027 2015103017 30.0 30.0\
...\
39081 NC006027 2015103017 30.0 30.0\
39081 SSTN,DATE/TIME :  KGRK [2015.0 10.0 30.0 17.0 54.0] 0.48 317.47 4\
39081 SSTN,DATE/TIME :  KGRK [2015.0 10.0 30.0 17.0 54.0] 0.48 318.49 4\
39081 SSTN,DATE/TIME :  KGRK [2015.0 10.0 30.0 17.0 54.0] 0.48 319.49 4\
...\
42341 NC006028 2015103018 30.0 30.0\
42341 SSTN,DATE/TIME :  KGRK [2015.0 10.0 30.0 18.0 5.0] 0.48 236.48 6\
42341 SSTN,DATE/TIME :  KGRK [2015.0 10.0 30.0 18.0 5.0] 0.48 237.46 6\
42341 SSTN,DATE/TIME :  KGRK [2015.0 10.0 30.0 18.0 5.0] 0.48 238.49 6\
...\
64094 NC006028 2015103018 30.0 30.0\
64095 NC006028 2015103018 30.0 30.0\
64096 NC006028 2015103018 30.0 30.0\
shape of l2rwX is(11, 360, 400)\
type= <type 'numpy.ndarray'>\
shape of rw is(360, 400)\
time it took to run: 1187.52 seconds.\
time it took to run: 1188.49 seconds.

Files produced:
* l2rwbufr.table - ignore this, it is just needed by the program
* KGRK_0.5_2015103018_0.5.png - this is a plot of the observations averaged over time window
* KGRK_0.5_2015103018_0.5.txt- this is a short text document with info about the single value standard deviation, mean, and variance of the observations.

### Method 3: Plot standard deviation of observations over a time window.
`cd py-ncepbufr/polar_l2rw/plot_drw_time_window` and modify `plot_radar_polar_timew_std.py` for desired:
* path to observation file (OBS_FILE)
* bufr message type (message_type1 & message_type2)
* date (date)
* station id (STAID)
* elevation angle (anel0)
* size of elevation angle height (del_anel)
* size of observation time window (del_time; 0.125 = +/- 7.5 min or 15 hour time window)

`ksh [qsub] run_timew_std.ksh` (you'll also want to modify the path in this file before running)

OUTPUT - should look like the following:
>Thus no job control in this shell.\
Average obs with time window of 7.5 minutes\
14086 NC006027 2015103017 52.5 7.5\
14087 NC006027 2015103017 52.5 7.5\
14088 NC006027 2015103017 52.5 7.5\
...\
42342 NC006028 2015103018 52.5 7.5\
42342 SSTN,DATE/TIME :  KGRK [2015.0 10.0 30.0 18.0 5.0] 0.48 273.45 2\
42342 SSTN,DATE/TIME :  KGRK [2015.0 10.0 30.0 18.0 5.0] 0.48 274.47 2\
...\
64094 NC006028 2015103018 52.5 7.5\
64095 NC006028 2015103018 52.5 7.5\
64096 NC006028 2015103018 52.5 7.5\
shape of l2rwX is(3, 360, 400)\
type= <type 'numpy.ndarray'>\
shape of rw is(360, 400)\
time it took to run: 611.22 seconds.

Files produced:
* l2rwbufr.table - ignore this, it is just needed by the program
* KGRK_0.5_2015103018_0.125_std.png - this is a plot of the observations
* KGRK_0.5_2015103018_0.125_std.txt - this is a short text document with info about the single value standard deviation, mean, and variance of the observations.


## 2. polar_supob - Used to plot radial wind observation from GSI pre-processed radial wind binary file.
More to come
`cd py-ncepbufr/polar_supob` and modify `run_superob_plot.ksh` for desired:
* date (ANAL_TIME)
* station id (STAID)
* GSI experiment name (EXPLIST)
* path to super obs from corresponding GSI experiment (SUPOBS_PATH)
* the super obs file (SUPOBS_FILE)
* path to this tool (PYBUFR_PATH)
* GSI parm file (GSIPARM)

`ksh [qsub] run_superob_plot.ksh`

OUTPUT - should look like the following:
> cp //scratch4/NCEPDEV/stmp4/Donald.E.Lippi/2015103018/dl2rw_tuned_30min//radar_supobs_from_level2 .\
del_azimuth=3 del_elev=.25 del_range=3000. del_time=.5 minnum=20\
3 .25 3000. .5 20\
2015103018 KGRK 3 .25 3000. .5 20\
   30.7200000000000       -97.3800000000000        179.000000000000     \
 -0.178572222222222        224.907874642382       -11.3150000000000     \
   359.788760384875        2.62216990296205       0.515641548742990     \
   5283.55030532361     \
...\
 -0.171643614568926        723.740082326506       -14.6763485477178     \
   355.377611754182        5.82481285177323        1.08735492635904     \
   31846.9452595305     \
 num_supob_boxes =        4307\
 number of records read =       31118

 
> You are using the following settings:\
del_azimuth    : 3.0\
start_az       : 0.0\
end_az         : 360.0\
number of rows (azimuths) ( 360.0 / 3.0 ) : 120\
range_max      : 100000.0\
del_range      : 3000.0\
gates per beam : 33\
number of columns (rw) ( 100000.0 / 3000.0 ) : 33.3333333333\
giving the shape of (120, 33)


> Max value should be... 23.0\
The max rw value is:  23.0\
3960  out of  [4307]  super ob boxes read\
time it took to run: 0.81 seconds.\
3 .25 3000. .5 20


Files produced:
* radar_supobs_from_level2 - an input unformatted fortran input file copied from a GSI run directory (required).
* num_supob_boxes.bin - unformatted fortran file with the count of super ob boxes.
* output.bin - unformatted fortran intermediate file processed from radar_supobs_from_level2. 
* KGRK_2015103018_3000-3.0-0.500-20.png - this is a plot of the observations
* KGRKstats2015103018tuned_30min - this is a short text document with info about the single value standard deviation, mean, and variance of the observations.
