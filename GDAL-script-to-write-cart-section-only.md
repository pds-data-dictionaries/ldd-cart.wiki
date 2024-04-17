There are times when an existing PDS4 pipeline just needs a single section to make their label complete. The CART (cartography) section can be intimidating and confusing to manually create, thus it is recommended that an application like _gdal_translate_ can help to automate its creation from supported formats like PDS3, ISIS, VICAR, GeoTIFF, GeoFITS, ENVI and many others. Of course, that format must also support a defined map projection to propagate into the CART section for the PDS4 label.

Below are two options, including a Python simple script, which will get you that elusive CART section. Note, for the Python script,\ I added an update to replace the first line with only the <cart:Cartography> tag. As initially extracted, the _tree.find_ function will return the CART XML namespace inside <cart:Cartography> which is not needed in the label. This update uses the _replace_first_line_ helper function to replace that first line.

***

**Option 1**. There is an interesting project which runs GDAL commands in your browser (supports raster and vector conversions). This is not running GDAL on someone's server, but it is GDAL running in your browser (truly compiled for your browser). For example, drop a supported format and set the output to PDS4. If the input file has a supported map projection, the CART section will be created within your browser: [https://gdal3.js.org/](https://gdal3.js.org/). After running, download the created XML label, open the file, and manually copy out the CART section.

***

**Option 2**. For pipelines, perhaps this is a more robust method. To run GDAL scripts, I currently recommend an Anacona/Miniconda environment. Once Anaconda is installed, launch a terminal or command prompt, and setup GDAL using these commands:
```
conda create --name gdal3
conda activate gdal3
conda install -c conda-forge gdal
gdalinfo --version
```
Remember to launch `conda activate gdal3` each time you want to run gdal commands or scripts when starting a new terminal or session.

example run (data: https://wms.lroc.asu.edu/lroc/view_rdr/NAC_DTM_MAFICMOUND):

`> python gdal_extract_PDS4cart.py NAC_DTM_MAFICMOUND.tif`


script: gdal_extract_PDS4cart.py
```
from osgeo import gdal
from lxml import etree
import sys, os

#helper fuction to replace first line with only <cart:Cartography>
def replace_first_line(string_block, new_line):
    lines = string_block.splitlines()
    lines[0] = new_line
    return "\n".join(lines)

#grab input file
infile = sys.argv[1]
# temp file, will be deleted below 
in_template = 'temp_crat_template.xml'

# Create the output dataset
gdal.Translate(in_template, infile,
    format = 'PDS4',
    creationOptions = ['CREATE_LABEL_ONLY=YES'])
#Extract cart from GDAL created label
tree = etree.parse(in_template )
cart_xml = tree.find('.//cart:Cartography', 
    namespaces={'cart':'http://pds.nasa.gov/pds4/cart/v1'})

#convert cart section to nicely formatted XML string
cart_str = etree.tostring(cart_xml, pretty_print=True).decode()
#print(cart_str)

#clean up first line for label
cart_str = replace_first_line(cart_str,"      <cart:Cartography>")

#write new file
basename = os.path.basename(infile).split('.')[0]
with open(basename+"_cart.xml", "w") as f:
    f.write(cart_str)
print("file: "+ basename+"_cart.xml"+ " created with extracted CART section")

# delete temporary full label
gdal.Unlink(in_template)
```

The output is written to a file or you could remove all that code and redirected to a file on the commandline:
```
      <cart:Cartography>
        <Local_Internal_Reference>
          <local_identifier_reference>image</local_identifier_reference>
          <local_reference_type>cartography_parameters_to_image_object</local_reference_type>
        </Local_Internal_Reference>
        <cart:Spatial_Domain>
          <cart:Bounding_Coordinates>
            <cart:west_bounding_coordinate unit="deg">-161.86447550082832</cart:west_bounding_coordinate>
            <cart:east_bounding_coordinate unit="deg">-161.458219872900059</cart:east_bounding_coordinate>
            <cart:north_bounding_coordinate unit="deg">-56.6921522837863563</cart:north_bounding_coordinate>
            <cart:south_bounding_coordinate unit="deg">-57.761493222252895</cart:south_bounding_coordinate>
          </cart:Bounding_Coordinates>
        </cart:Spatial_Domain>
        <cart:Spatial_Reference_Information>
          <cart:Horizontal_Coordinate_System_Definition>
            <cart:Planar>
              <cart:Map_Projection>
                <cart:map_projection_name>Equirectangular</cart:map_projection_name>
                <cart:Equirectangular>
                  <cart:latitude_of_projection_origin unit="deg">0</cart:latitude_of_projection_origin>
                  <cart:standard_parallel_1 unit="deg">-57.2294351899999967</cart:standard_parallel_1>
                  <cart:longitude_of_central_meridian unit="deg">0</cart:longitude_of_central_meridian>
                </cart:Equirectangular>
              </cart:Map_Projection>
              <cart:Planar_Coordinate_Information>
                <cart:planar_coordinate_encoding_method>Coordinate Pair</cart:planar_coordinate_encoding_method>
                <cart:Coordinate_Representation>
                  <cart:pixel_resolution_x unit="m/pixel">2.00000000000059996</cart:pixel_resolution_x>
                  <cart:pixel_resolution_y unit="m/pixel">2.00000000000059996</cart:pixel_resolution_y>
                  <cart:pixel_scale_x unit="pixel/deg">15161.6752120701931</cart:pixel_scale_x>
                  <cart:pixel_scale_y unit="pixel/deg">15161.6752120701931</cart:pixel_scale_y>
                </cart:Coordinate_Representation>
              </cart:Planar_Coordinate_Information>
              <cart:Geo_Transformation>
                <cart:upperleft_corner_x unit="m">3252060.00000099977</cart:upperleft_corner_x>
                <cart:upperleft_corner_y unit="m">-1719096.00000049989</cart:upperleft_corner_y>
              </cart:Geo_Transformation>
            </cart:Planar>
            <cart:Geodetic_Model>
              <cart:latitude_type>Planetocentric</cart:latitude_type>
              <cart:spheroid_name>Moon</cart:spheroid_name>
              <cart:a_axis_radius unit="m">1737400</cart:a_axis_radius>
              <cart:b_axis_radius unit="m">1737400</cart:b_axis_radius>
              <cart:c_axis_radius unit="m">1737400</cart:c_axis_radius>
              <cart:longitude_direction>Positive East</cart:longitude_direction>
            </cart:Geodetic_Model>
          </cart:Horizontal_Coordinate_System_Definition>
        </cart:Spatial_Reference_Information>
      </cart:Cartography>
```