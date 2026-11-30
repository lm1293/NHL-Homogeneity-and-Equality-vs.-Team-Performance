# NHL-Homogeneity-and-Equality-vs.-Team-Performance
Python code compatible with Jupyter Notebooks to clean and analyze NHL equality and homogeneity data (wage distribution, age distribution, etc.) vs. team performance

This repository helps with analysis of NHL data in hopes of reducing fragmentation for future projects. The code is compatible with data downloaded from Spotrac.com and MoneyPuck.com (for non-commercial purposes and as authorized on their websites) and has the following functions:

1) Data Cleaning File: helps synthesize data downloads, concatenate seasons, and extract the most relevant rows from each dataset to avoid oversized files. (COMING SOON)

2) Data Analysis File: takes inputs of biographical data, player data, and team performance as cleaned above. Calculates the correlation between wage distribution, age distribution, ice time distribution, shot distribution, and country of origin distribution in relation to team performance through the use of the following indexes: variance, coefficient of variation, Gini index, Theil index, HHI. Can be easily modified to calculate other indexes or to analyze different metrics of equality and homogeneity for additional exploration.

Please see the comments in the code to appropriately name and store output files on your device.

This code was created by me with implementation assistance and debugging through Claude.

Happy analyzing :)
