### 1. Run a GSI experiment assimilating observations from all radars

### 2. Compute and plot the single value and elementwise standard deviation and mean from bufr obs over time window.

`cd /home/Donald.E.Lippi/plotting/python/py-ncepbufr/polar_l2rw/plot_drw_time_window`  
`vi run.ksh` [modify station ids and del time=0.5]  
`ksh run.ksh`  
wait until jobs are finished  
`vi run.ksh` [modify station ids and del time=0.125]  
`ksh run.ksh`  

### 3. Compute and plot the single value and element wise standard deviation and mean for bufr ob file.

`cd /home/Donald.E.Lippi/plotting/python/py-ncepbufr/polar_l2rw/plot_drw`  
`vi run_l2rw_plot.ksh.qsub`  [modify station id and field="REFLECTIVITY"]  
`ksh run_l2rw_plot.ksh.qsub`  
`vi run_l2rw_plot.ksh.qsub`  [modify station id and field="RADIAL WIND"]  
`ksh run_l2rw_plot.ksh.qsub`  
Do this for every radar station.

## 4. Compute and plot the single value (no element wise) standard deviation and mean for the subob file.

`cd /home/Donald.E.Lippi/plotting/python/py-ncepbufr/polar_supob`  
`ksh run_superob_plot.ksh`


## 5. Create summary plot of standard deviation and mean of all tested radars.

`cd /home/Donald.E.Lippi/plotting/python/py-ncepbufr/polar_l2rw/plot_drw_time_window/plot_stats`  
`python plot_stats.py`