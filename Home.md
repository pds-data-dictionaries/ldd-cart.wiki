Welcome to the ldd-cart wiki. On the right-side, there are many pages to help describe how the cartography (or CART) section within a PDS4 label can be created. The CART section of the PDS4 label houses the defined map projection and parameters of that map projection. While CART can be manually created, ideally this is automated by tools like GDAL. To do this the input data must be map projected and using a capable format which defines that map projection. 

Where to start:
1. A brief introduction to the PDS4 label cartography discipline section [docs](https://pds-data-dictionaries.github.io/ldd-cart/).
2. GDAL requirements to automate CART ([link](https://github.com/pds-data-dictionaries/ldd-cart/wiki/GDAL-requirements-to-automate-CART))
3. A Raster Introduction for PDS4 Conversion Using GDAL ([link](https://github.com/pds-data-dictionaries/ldd-cart/wiki/A-Raster-Introduction-for-PDS4-Conversion-Using-GDAL))
4. GDAL help pages for PDS4 creation ([link](https://gdal.org/en/stable/drivers/raster/pds4.html)) 
5. A Vector GIS Introduction for PDS4 Conversion Using GDAL ([link](https://github.com/pds-data-dictionaries/ldd-cart/wiki/A-Vector-GIS-Introduction-for-PDS4-Conversion-Using-GDAL))
6. Data with no Projection ([link](https://github.com/pds-data-dictionaries/ldd-cart/wiki/Data-with-No-Projection))
7. PDS3 to PDS4 Mapping for Simple Cylindrical ([link](https://github.com/pds-data-dictionaries/ldd-cart/wiki/PDS3-to-PDS4-Mapping-for-Simple-Cylindrical))
8. browse remaining wiki pages.
9. Test writing a PDS4 label/image using GDAL in your browser!. https://gdal3.js.org/ (no installing needed - data is not pushed to a server, this runs in your local browser only).

Note that GDAL is not a silver bullet for PDS4 creation. Outside of custom scripts, there is almost no way to fully automate a PDS4 label. This is for any PDS4 tool. For any GDAL created PDS4 label, a user will likely need a well-formed input template ([see](https://github.com/pds-data-dictionaries/ldd-cart/wiki/LROC-DTM-minimal-PDS4-template.xml)) or they will need to edit the label after running through GDAL to clean it up. One trick GDAL supports is the ability to create a PDS4 label next to an existing image format including: ENVI, GeoTIFF, ISIS3, VICAR, FITS or PDS3 ([see](https://gdal.org/en/stable/drivers/raster/pds4.html#creation-support) the -co CREATE_LABEL_ONLY=YES option). 
