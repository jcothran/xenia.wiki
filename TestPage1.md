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

	#2 hour accumulation
	y_copy = y.copy()
	for idx,item in enumerate(y):
	  #print item
	  if idx < len(y)-1 and idx > 1:
	    y_copy[idx] = y[idx]+y[idx-1]


	z_x = nexrad_data.index[day_start*24:day_end*24]
	z = nexrad_data.m_value[day_start*24:day_end*24]

	#2 hour accumulation
	z_copy = z.copy()
	for idx,item in enumerate(z):
	  #print item
	  if idx < len(z)-1 and idx > 1:
	    z_copy[idx] = z[idx]+z[idx-1]

	#concatenate separate arrays using time column index only where nexrad(inner) exists
	test1 = pd.concat([z_copy,y_copy],axis=1,join='inner')
	#print test1

	#for item in test1.index:
	#  if test1.ix[item].m_value_gauge > 2:
	#    print test1.ix[item]

	z1 = test1.m_value
	y1 = test1.m_value_gauge

	# beautify the x-labels
	#plt.gcf().autofmt_xdate()

	fig = plt.figure()
	ax = fig.add_subplot(111)

	ax.plot(z_x,z,'r+',label='nexrad')
	ax.set_xlabel('Time')

	#plot second y-axis label
	ax2 = ax.twinx()
	ax2.plot(x,y,'b+',label='gauge')

	plt.gcf().autofmt_xdate()

	plt.legend(loc='upper left')

	fig.savefig('temp2.png')

	#analysis
	
	#use higher polynomial number for more graph curves(less linear plot)
	coefficients = polyfit(z1, y1, 1)
	polynomial = poly1d(coefficients)
	xs = arange(0,200, 0.1)
	ys = polynomial(xs)

	fig2 = plt.figure()
	ax3 = fig2.add_subplot(111)

	plt.ylim(-20,20)
	ax3.plot(z1, y1, 'o')
	ax3.plot(xs, ys)

	#ax.ylabel('y')
	#ax.xlabel('x')

	fig2.savefig('temp.png')
