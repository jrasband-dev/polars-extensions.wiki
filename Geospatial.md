# Geospatial

```python
import polars as pl 
import polars_extensions as plx

data = pl.DataFrame({
    "geometry": [
        "POINT (-101.044612343761 45.139066210329)",
        "POINT (-101.044119223429 48.1390850482555)",
        "POINT (-102.044733837176 43.1389478003816)",
        "POINT (-114.04470525049 43.1385010700204)",
    ]
})
data

```


```python
new = data.with_columns(
    pl.col('geometry').geo_ext.wkt_to_coords().alias('coords'))
new
```

## Coords to WKT
```python
new.with_columns(
    pl.col('coords').geo_ext.coords_to_wkt().alias('wkt')
    ,pl.col('coords').geo_ext.coords_to_wkb().alias('wkb'))
```


```python
import geoframe as gf
import polars as pl

gdf = gf.read_geoarrow('./datasets/ns-water-basin_poly-wkb.arrow',geometry_format='wkb')
gdf
```


```python
import polars_extensions as plx

gdf.with_columns(
    pl.col('geometry').geo_ext.wkb_to_wkt().alias('geometry_wkt')
    ,pl.col('geometry').geo_ext.wkb_to_wkt().geo_ext.wkt_to_wkb(format='raw').alias('geometry_wkb_raw')
    ,pl.col('geometry').geo_ext.wkb_to_wkt().geo_ext.wkt_to_wkb(format='hex').alias('geometry_wkb_hex')
)

```
