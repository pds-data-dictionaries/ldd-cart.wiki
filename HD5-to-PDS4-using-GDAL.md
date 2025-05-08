Convert HDF5 formatted files to PDS4 can be quite a challenge. They can have tables and lots of diverse array types of different sizes and bit types ([for more](https://support.hdfgroup.org/documentation/hdf5/latest/_intro_h_d_f5.html)). HDF5 calls each separate image array a "dataset". GDAL calls each HDF5 array a "subdataset", which is the same terminology GDAL uses for multiple arrays in [PDS4](https://gdal.org/en/stable/drivers/raster/pds4.html). 

Fortunately, there are many HF5 tools out there to help including [HDFView](https://wiki.earthdata.nasa.gov/display/DAS/HDFView+HDF-EOS+Plug-in) and [HEG](https://wiki.earthdata.nasa.gov/display/DAS/HEG%3A++HDF-EOS+to+GeoTIFF+Conversion+Tool) as well as Python packages like [h5py](https://docs.h5py.org/en/stable/index.html).

GDAL also has basic support to read HDF5. That means for some HDF5 files, there could be support from GDAL to convert to an acceptable PDS4 format including to potentially help translate the map projection into the PDS4 CART section. 

Here is a very simple Python script to loop over the HDF5 datasets (individual image arrays) and append them to a "raw" formatted (*.img) file with a PDS4 label. GDAL will not automatically convert a multiple-array (subdatasets) for you. Note that GDAL will export a very minimal PDS4 label as it expects a well formed PDS4 input template during conversion (or updates post-conversion). The appended arrays (and if available the map projection), should be correctly propagated into the PDS4 label and *.img file.

to run _(gdal installation [tips](https://github.com/pds-data-dictionaries/ldd-cart/wiki/Raster-Introduction-for-PDS4-Conversion-Using-GDAL))_:

`>python h5_GDAL_loop2PDS4.py input.h5 out_pds4.xml`

script: h5_GDAL_loop2PDS4.py
```from osgeo import gdal
import sys
from osgeo import gdal

# Open the HDF5 file
hdf5_file = sys.argv[1]
output_PDS4 = sys.argv[2]

dataset = gdal.Open(hdf5_file, gdal.GA_ReadOnly)

# Get subdatasets (each represents a different layer)
subdatasets = dataset.GetSubDatasets()

# Loop through each subdataset and export
for i, (subdataset_name, subdataset_desc) in enumerate(subdatasets):
    print(f"Processing subdataset {i}: {subdataset_name}")

    # Open subdataset
    subdataset = gdal.Open(subdataset_name, gdal.GA_ReadOnly)

    if subdataset:

        subdataset_clean = subdataset_name.replace('"','')
        if (i==0): #first layer create not append
             createOptions = ["ARRAY_IDENTIFIER="+subdataset_clean]
        else:
             createOptions = ["APPEND_SUBDATASET=YES","ARRAY_IDENTIFIER="+subdataset_clean]

        gdal.Translate(output_PDS4, subdataset, format="PDS4", creationOptions=createOptions)

        subdataset = None  # Close subdataset

dataset = None  # Close main dataset

print('{output_PDS4} : ' + str(i+1) + ' HDF5 subdatasets exported successfully.')
```