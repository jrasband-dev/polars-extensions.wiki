```python
import polars as pl
df = pl.DataFrame({"numbers": [1, 2, 309, 4, 5]})
df
```

## to_roman
```python
import polars_extensions as plx

result = df.with_columns(
    pl.col('numbers').num_ext.to_roman().alias("Roman")
)

result
```

## from_roman
```python
new_result = result.with_columns(
    pl.col('Roman').num_ext.from_roman().alias("Decoded")
)
new_result
```

```python
import polars as pl
df = pl.DataFrame({"numbers": ['6', 'two', 'three hundred and nine', '5', '4']})
df
```

## word_to_number
```python
import polars_extensions as plx
df.with_columns(
    pl.col('numbers').num_ext.word_to_number().alias("Actual Numbers")
)
```