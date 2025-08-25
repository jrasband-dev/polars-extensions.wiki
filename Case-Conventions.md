

```python
import polars as pl
from polars_extensions import * #Import all extensions

data = pl.read_csv('datasets/employees.csv')
data
```


```python
data.name_ext.to_kebeb_case()
```


```python
data.name_ext.to_train_case()
```


```python
data.name_ext.to_pascal_case()

```


```python
data.name_ext.to_snake_case()
```


```python
data.name_ext.to_camel_case()
```


```python
data.name_ext.to_pascal_snake_case()

```