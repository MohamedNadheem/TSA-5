# Ex.No: 05  IMPLEMENTATION OF TIME SERIES ANALYSIS AND DECOMPOSITION
### NAME : MOHAMED NADHEEM N
### REG NO : 212223240091

### AIM:
To Illustrates how to perform time series analysis and decomposition on the monthly average temperature of a city/country and for airline passengers.

### ALGORITHM:
1. Import the required packages like pandas and numpy
2. Read the data using the pandas
3. Perform the decomposition process for the required data.
4. Plot the data according to need, either seasonal_decomposition or trend plot.
5. Display the overall results.

### PROGRAM:
```
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
from statsmodels.tsa.seasonal import seasonal_decompose
import warnings
warnings.filterwarnings("ignore")

# Load dataset
data = pd.read_csv("asiacup.csv")

# Group by year and calculate average batting strike rate
yearly_strike = data.groupby("Year")["Avg Bat Strike Rate"].mean().reset_index()

# Convert Year into datetime format and set as index
yearly_strike["Year"] = pd.to_datetime(yearly_strike["Year"], format="%Y")
yearly_strike.set_index("Year", inplace=True)

# Perform seasonal decomposition
decomposition = seasonal_decompose(yearly_strike["Avg Bat Strike Rate"], model="additive", period=1)

# Plot decomposition
plt.figure(figsize=(10, 12))

plt.subplot(411)
plt.plot(yearly_strike["Avg Bat Strike Rate"], label="Yearly Avg Batting Strike Rate")
plt.legend(loc="upper left")
plt.title("Original Data")

plt.subplot(412)
plt.plot(decomposition.trend, label="Trend", color="orange")
plt.legend(loc="upper left")
plt.title("Trend")

plt.subplot(413)
plt.plot(decomposition.seasonal, label="Seasonality", color="green")
plt.legend(loc="upper left")
plt.title("Seasonality")

plt.subplot(414)
plt.plot(decomposition.resid, label="Residuals", color="red")
plt.legend(loc="upper left")
plt.title("Residuals")

plt.tight_layout()
plt.show()

```
### OUTPUT:

PLOTTING THE DATA:
<img width="1206" height="357" alt="image" src="https://github.com/user-attachments/assets/580caedf-33a3-4a11-aff7-2d461763ede0" />


SEASONAL PLOT REPRESENTATION :
<img width="1207" height="365" alt="image" src="https://github.com/user-attachments/assets/f358c609-94a7-4da8-9349-c2b189dd96c8" />


TREND PLOT REPRESENTATION :
<img width="1192" height="356" alt="image" src="https://github.com/user-attachments/assets/40b0932e-0cd5-494c-949e-4cf8809292d0" />


OVERALL REPRESENTATION:
<img width="1226" height="353" alt="image" src="https://github.com/user-attachments/assets/87d3a7c6-31b1-415c-a428-fb6831f8a1ce" />


### RESULT:
Thus we have created the python code for the time series analysis and decomposition.
