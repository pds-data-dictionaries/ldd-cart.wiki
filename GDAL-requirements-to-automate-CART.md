So what does GDAL need for a Cart label to be generated? First, how to install GDAL [see](https://github.com/pds-data-dictionaries/ldd-cart/wiki/Raster-Introduction-for-PDS4-Conversion-Using-GDAL).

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

Create a label only next to existing file. If an error is reported, then the input file is not PDS4 compliant (meaning it is likely tiled or uses compression).
> gdal_translate -of PDS4 -co CREATE_LABEL_ONLY=YES my_geo.tif my_pds4_label.xml

Generally during any of these runs, GDAL will need a PDS XML label template to help fill-out parts it can't gleam from the input image (e.g., LIDVID, target name, optional references, optional processing section, etc.). That could simply be a template for a single file in the group, which can be used to automate the remaining information for each image (map projection, number of pixels, cellsize,...). Note the template can have "variables" using braces {MY_DESC}, which can be replaced at run time from the command line. See "VAR_*" in the link below. (e.g., -co VAR_MY_DESC="CTX elevation model").

GDAL run with a XML template:
> gdal_translate -of PDS4 -co IMAGE_FORMAT=GEOTIFF -co TEMPLATE=my_template.xml in_geo.tif out_pds4.xml


more: 
* [https://gdal.org/drivers/raster/pds4.html](https://gdal.org/drivers/raster/pds4.html)
* This visual example might help for a couple simple cases for Ceres and Vesta where the images are 1 deg/pixel (360 x 180 in image size):
https://github.com/pds-data-dictionaries/ldd-cart/wiki/A-Visual-Example-for-CART