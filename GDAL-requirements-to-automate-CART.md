So what does GDAL need for a Cart label to be generated?

1. data must be in a known and typical cartographic map projection
2. Input must be in a GDAL-supported format (which again has a map projection section)
* ISIS2/3+ cube
* VICAR
* PDS3
* ENVI
* GeoTIFF
* [GeoFITS](https://agupubs.onlinelibrary.wiley.com/doi/full/10.1029/2018EA000388)
* or other [~100 supported formats](https://gdal.org/drivers/raster/index.html)

example minimal run:
> gdal_translate -of PDS4 in_geo.tif out_pds4.xml

maintain output as a GeoTIFF:
> gdal_translate -of PDS4 -co IMAGE_FORMAT=GEOTIFF in_geo.tif out_pds4.xml

Create a label only next to existin file. If an error is reported, then the input file is not PDS4 compliant (meaning it is likely tiled or uses compression).
> gdal_translate -of PDS4 -co CREATE_LABEL_ONLY=YES my_geo.tif my_pds4_label.xml

more: [https://gdal.org/drivers/raster/pds4.html](https://gdal.org/drivers/raster/pds4.html)
