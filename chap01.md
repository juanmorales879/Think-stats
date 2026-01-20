## Chapter 01

Using data from the National Survey of Family Growth, we are trying to prove whether the following statement is true: Are first babies more likely to be born late?

Reports like these are usually anecdotal evidence, or data collected informally from a small number of individual cases. 

To address the limitations of anecdotes we can use tools:

- Data collection: data from the national survey
- Descriptive statistics: summarize data and visualize it
- Estimation: use data from a small sample to estimate characteristics
- Hypothesis testing: evaluate whether effects happen by chance between groups

Data from a subset of the population is called a sample and people who participate in a survey are called correspondents

The NSFG is conducted several times every year, each deployment is called a cycle. The data collected by the survey is stratified, meaning it oversamples some groups, thus making it non representative or the sample is not similar to the target population. 

We will import data using the following function

```sql
dct_file = "2002FemPreg.dct"
dat_file = "2002FemPreg.dat.gz"

from statadict import parse_stata_dict

def read_stata(dct_file, dat_file):
    stata_dict = parse_stata_dict(dct_file)
    resp = pd.read_fwf(
        dat_file,
        names=stata_dict.names,
        colspecs=stata_dict.colspecs,
        compression="gzip",
    )
    return resp
  
```

```sql
preg = read_stata(dct_file, dat_file)
```

Helpful functions that can help us visualize the data

```sql
preg.shape #number of rows and columns
preg.head() # displays the first few rows
preg.columns #names of the columns
pregordr = preg["pregordr"] # column name are store in an index object
```

Validating the data with published results

```sql
preg["outcome"].value_counts().sort_index()
counts = preg["birthwgt_lb"].value_counts(dropna=False).sort_index() # we can show NaN using dropna
preg["birthwgt_oz"] = preg["birthwgt_oz"].replace([97, 98, 99], np.nan) # we can also replace not desirable values
```

Summary statistics

```sql
weights = preg["totalwgt_lb"]
weights.mean()

Variance is a statistic that quantifies the spread of a set of values. It is the mean of the squared deviations, which are the distances of each point from the mean.
weights.var() # How much values of a data set vary from each other

A better option is the standard deviation, which is the square root of variance. We can compute it like this.
weights.std(ddof=0) # How much they vary from the mean
```

Exercise 1.1

Select the `birthord` column from `preg`, print the value counts, and compare to results published in the codebook at

```sql
bord = preg["birthord"].value_counts(dropna=False).sort_index()
```

Exercise 1.2

Create a new column named `totalwgt_kg` that contains birth weight in kilograms (there are approximately 2.2 pounds per kilogram). Compute the mean and standard deviation of the new column

```sql
weightKg = preg["totalwgt_lb"] / 2.2
weightKg.mean()
weightKg.std()
```

Exercise 1.3

What are the pregnancy lengths for the respondent with `caseid` 2298?

```sql
subset1 = preg.query("caseid == 2298")
subset1["prglngth"].values
```

---

What was the birth weight of the first baby born to the respondent with `caseid` 5013? Hint: You can use `and` to check more than one condition in a query.

```sql
preg[(preg.caseid == 5013) & (preg.pregordr == 1)].birthwgt_lb
```