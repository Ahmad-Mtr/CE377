How to handle Noise?
- Binning
- Regression
- Clustering
- Combined Computer + Human Intervension


Types of Data
- Matrix
- Text
- Images
- Sets (Group of Scheisse)
- Sequence data  
- Time Series
- Graphs


Nominal Attributes: categorical/"related to names" data, like enums in programming.

- Hair
	- Black
	- Brown
	- ...etc

Ordinal Variables: "related to orders" 🤯🤯, aka enums with ordered values
Example:
- Potato Size
	- small
	- medium
	- large


Ratio-scaled Variables: basically ratios as attr. can be used to calc other things like mean, median...etc
`example`: a price of 100 dollars is twice a price of 50 dollars etc


> A **low standard deviation** means that the data observations tend to be very **close to mean**, while a **high standard deviation** indicates that the data are **spread** out over a large range of values. 



$$Std. Deviation = \sqrt{\sigma^2 }$$
 `Sigma squared is variance`


---
Data Access Tools Examples:
- SQL queries
- Hive
- Pig



Data has misssing Values or outliers?
- get Mean for numerical attr., mode for categorical values.
- Based on attr. type, replace missing or outlier with Mean | Mode

**Types of visualization & analysis**

1.  Feature and target summaries: like histograms and others
2. Feature-Target correlation
	1. Correlation measures like mutual information, Pearson’s correlation coefficient
	2. Class distribution conditioned on feature values, scatter plots
	3. Identify features with predictive power, target leakers 


trimmed mean: remove extreme values .

---
### Measuring the Dispersion of Data

IQR = Q3 – Q1

Outlier: usually, a value lower (Q1-1.5 x IQR) and higher (Q3+1.5 * IQR)

Five number summary: $min$, $Q$ , $M$, $Q3$ , $max$


1. Count the number of Observations (n)
2. Sort Values
3. Find First Quarter (Q1): $n * (1/4)$
	1.  if value is integer then it's also the Mean, if not round and its Q1
4. Find Second Quarter (Q2): $n * (2/4)$
	1.  if value is integer then it's also the Mean, if not round and its Q2
5. Find Second Quarter (Q3): $n * (3/4)$
	1.  if value is integer then it's also the Mean, if not round and its Q3


![[Pasted image 20251121201733.png]]


> [!NOTE]
> Continue this Chapter from slide 95 

