## Libraries & Settings
```
import rasterio as rio
```

## Storing the image in a variable

```
image_path = '/path/to/image/file'
image_var  = rio.open(image_path)
```

## Looking at meta data of the image
```
image_var.meta
```
OR
- to obtain width and height: 
```
image_var.width 
image_var.height 
```
- to obtain the coordinate reference system
```
image_var.crs 
```
- to obtain number of bands
```
image_var.count 
```