# Timer in Python
we want to call our sensors and store data to a continious DataFrame with a specified time step (frequency) in between samples, e.g. once every 3 seconds:

make sure to install pandas and embedded numpy the proper way on your raspberry, assuming you run python 3 use  
**sudo apt-get install python3-pandas **   

```python
import time, serial, struct
import pandas as pd
import datetime as dt

dfaq = pd.DataFrame({'DateTime':[dt.datetime.now()],'PM25':[0],'PM10':[0]}) #preallocating DF for logger storage, adapt to your sensors and readouts

starttime = time.time()
loggstep = 3 # in seconds
while True:
    pmout = getsds011(comsds011) #insert function to call any sensor here 
    newdata = [{'DateTime':dt.datetime.now(),'PM25':pmout[0],'PM10':pmout[1]}]
    dfaq = dfaq.append(newdata,ignore_index = True); del newdata; del pmout
    print("appended new data to Logger DF")
    time.sleep(loggstep - ((time.time() - starttime) % loggstep))
```  
## need to figure out how to save a DF as .csv once per day