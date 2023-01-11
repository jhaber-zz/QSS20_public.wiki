# `pd.merge()`

## Brief description
`pd.merge()` allows the user to combine two datasets together. However, the user must save the newly created dataset to a variable to preserve the combined dataset. Within `pd.merge()`, multiple types of margining can be conducted: namely `inner join`, `left join`, `right join`, and `outer join`.

### [Link to documentation](link here)

## When to use
`pd.merge()` is used to merge (combine) two datasets together into 1 dataset.

## General syntax
```
dataset_combined = pd.merge(df1, df2, left_on = "column to match df", right_on = "column to match on df2", how = "type of method")

```


## Example
```
dataset_combined = pd.merge(df1, df2, left_on = "id", right_on = "id_2", how = "inner")

```