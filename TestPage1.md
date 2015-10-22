	import pandas as pd

	station_data = pd.read_csv('rb_2014_hour_gap2.csv', index_col=1,parse_dates=True)
	#print station_data

	nexrad_data = pd.read_csv('upper_cong_ws_nexrad.csv', index_col=0,parse_dates=True)
	#print nexrad_data

	from numpy import *


	import matplotlib as mpl
	mpl.use('Agg')

	import matplotlib.pyplot as plt

	#0-364 days
	day_start = 0
	day_end = 350

	x = station_data.index[day_start*24:day_end*24]

	y = station_data.m_value_gauge[day_start*24:day_end*24]

	y_copy = y.copy()

	for idx,item in enumerate(y):
	  #print item
	  if idx < len(y)-1 and idx > 1:
	    y_copy[idx] = y[idx]+y[idx-1]


	z_x = nexrad_data.index[day_start*24:day_end*24]
	z = nexrad_data.m_value[day_start*24:day_end*24]

	z_copy = z.copy()


