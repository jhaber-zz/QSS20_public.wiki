# `df.groupby()`
(credit: Prof. Haber)

## Brief description
Summarize over a grouping variable: e.g., how many charges by ward, enrollment rates by district. Can use with a number of built-in pandas functions, e.g. `'nunique'`, `'mean'`, `'median'`, `.startswith()`, `str.contains()`.

### [Link to documentation](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.groupby.html)

## When to use
When you want to look at something over time, over geographic units, etc. For instance, cases with more than one defendant or defendants (nested in cases) facing more than one charge.
The dictionary in `agg()` lets us name the specific columns to summarize by and what functions to use; keys in the dictionary are the variables to summarize by, values are what function to use.

## General syntax
``df.groupby('grouping_var').agg(``
          ``{'var_to_summarize': function_to_summarize})``


## Example
Get number of unique offenses for each month:
```python
df.groupby('month').agg(
          {'offense': 'nunique'})
```


# `groupby()` with `lambda`
(credit: Prof. Haber)

## Brief description
Using lambda as a throw-away function with greater flexibility than built-in pandas functions. 

### [Link to blog on lambda](https://realpython.com/python-lambda/)

## General syntax
```python
df.groupby('grouping_varname').agg(
          {'var_to_summarize': lambda x: function_to_summarize(x)})
```

## Example
Get number of unique charges for each month:
```python
df.groupby('month').agg({'CHARGE_ID': 
                    lambda x: len(x.unique())})
```


# `np.where()`
credit: Kayla

## Brief description
Similar to an if/else statement, return one of two choices based on a condition

### [[Link to documentation]](https://numpy.org/doc/stable/reference/generated/numpy.where.html)

## When to use
Use when you only have 1-2 conditions, otherwise use np.select() ! 

## General syntax

`np.where(condition, what_value_should_be_if_true, value_if_condition_is_false) `

## Example
`df['column'] = np.where(df.column2 == 'Test', True, False)`


# `np.select()`

## Brief description

### Used to recode based on specific parameters within a data-frame  

## When to use
Use when you want to recode according to specific conditions 

## General syntax

#conditions list
```python
conditions = insert_conditions
```

#what you want to code-to list
```python
code_to = ["option_one", "option_two"]
```

#apply np select
```python
np.select(conditions, code_to, default = 'non_violent')
```


## Example
offense_conditions = [df['is_theft'] & df['METHOD'].isin(['GUN', 'KNIFE']),
                     ~df['is_theft'] & df['METHOD'].isin(['GUN', 'KNIFE'])]

code_to = ["violent theft", "violent other"] 

df["offense_summary"] = np.select(offense_conditions, code_to, default = 'non_violent') #set a default for if neither cond. is true


# 'df.apply()'
credit: Luca D'Ambrosio

## Brief description
We can use df.apply() to compute some computations on some subsets of our dataset

### [Link to documentation](https://numpy.org/doc/stable/reference/generated/numpy.apply_along_axis.html)

## When to use
When we want a clear output on a certain subset of our dataset

## General syntax
df.apply(np.method, axis= 0|1)
axis=1 when we want to go across rows
axis=0 when we want to go across columns

## Example
dc_crim_2020[["LATITUDE", "LONGITUDE"]].apply(np.mean, axis = 1)

# `map()` with a dictionary

## Brief description
Define a dictionary where each key is a value to recode and each value is what to recode to. Then map using that dictionary to transform the original column to the new values.

### [Link to documentation](link here)

## When to use
To recode values within a column. 

## General syntax

## Example
```python
## step one: create dictionary
quarter_dict = {"Jan": "winter_q",
                "Feb": "winter_q",
                "March": "winter_q",
                "April": "spring_q",
                "May": "spring_q",
                "June": "spring_q",
                "Sept": "fall_q",
                "Oct": "fall_q",
                "Nov": "fall_q",
                "Dec": "fall_q"}

## step two: map with the dictionary
df["quarter_type"] = df.monthname.map(quarter_dict).fillna("summer_q")
```
# `pd.DataFrame()`
(credit: Daniel Xu)

## Brief description
Creates a Pandas dataframe that can be further manipulated

### [Link to documentation](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.html)

## General syntax
pd.DataFrame(data=None, index=None, columns=None, dtype=None, copy=None)