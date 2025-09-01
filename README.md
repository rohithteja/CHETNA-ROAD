# CHETNA-ROAD
CHETNA-Road: Code to plot CO2 and pollutant time series, bar plots, and emission maps. 

Paper: High-resolution gridded CO2 and pollutant emission data from road traffic in Indian cities

To simplify our uncertainty analysis for the reader, we classified the 15 cities into 3 uncertainty classes (A, B, and C - in increasing order of uncertainty). 
We used the following metrics to develop the uncertainty classes:
- FCD data coverage (higher is better, less data imputed)
- Machine learning model performance (R2 score, higher is better)
- Temporal correlation (with CM cities data, higher is better)

We categorized the metrics using quantiles to divide them into 3 balanced groups.

|    |       city | Uncertainty_class |  
|---:|-----------:|-------------------|
|  0 |      delhi |                 A | 
|  1 |   guwahati |                 A |  
|  2 |     indore |                 A |     
|  3 |     jaipur |                 A |   
|  4 |    lucknow |                 A |   
|  5 |   vadodara |                 A |  
|  6 |    kolkata |                 B |  
|  7 |  mangaluru |                 B | 
|  8 |       pune |                 B |  
|  9 |   tiruppur |                 B |  
| 10 |  bengaluru |                 C |  
| 11 | chandigarh |                 C |  
| 12 |    chennai |                 C |  
| 13 |  hyderabad |                 C | 
| 14 |     mumbai |                 C |  
