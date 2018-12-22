### 1. Run a GSI experiment assimilating observations from all radars

### 2. Compute and plot the single value and elementwise standard deviation and mean from bufr obs over time window.

`cd /home/Donald.E.Lippi/plotting/python/py-ncepbufr/polar_l2rw/plot_drw_time_window`  
`vi run.ksh` [modify station ids and del times]  

### 3. Compute and plot the single value and element-wise standard deviation and mean for bufr ob file.

`cd /home/Donald.E.Lippi/plotting/python/py-ncepbufr/polar_l2rw/plot_drw`  
`vi run.ksh`  [modify station id and fields]  
`ksh run.ksh`  

## 4. Compute and plot the single value (no element-wise) standard deviation and mean for the subob file.

`cd /home/Donald.E.Lippi/plotting/python/py-ncepbufr/polar_supob`  
`ksh run_superob_plot.ksh`


## 5. Create summary plot of standard deviation and mean of all tested radars.

`cd /home/Donald.E.Lippi/plotting/python/py-ncepbufr/polar_l2rw/plot_drw_time_window/plot_stats`  
`python plot_stats.py`