For PDS4 labels, GDAL has been written to automatically convert from an image in degrees to an Equirectangular projection in meters. This is more of a best practice than a PDS4 requirement. This stems from both PDS3 and ISIS cubes never having supported derived labels in degrees and we brought this forward into PDS4. 

Now when GDAL (ogr) converts GIS vector files to a PDS4 GeoCSV, the default will be to allow a geographic (ocentric) in degrees. This is because most vector files are stored in decimal degrees (and their X,Y coordinates use degrees). To show case this below, we can convert a shapefile in degrees to PDS4 or create an image (vector) footprint in degrees for that image. 

**Task**: Using this Titan global image, I used the recent GDAL version (3.8+) to make a simple PDS4 labeled GeoCSV in degrees.

`gdal_footprint -of PDS4 -t_srs IAU_2015:60600 -lco SAME_DIRECTORY=YES -convex_hull Titan_ISS_P19658_Mosaic_Global_4km.tif titan_footprint.xml`

where:
* -of PDS4, sets the output vector format to PDS4
* -t_srs IAU_2015:60600, sets the "target spatial reference" to Titan in degrees, using IAU recommended radius (refs: [1](http://voparis-vespa-crs.obspm.fr:8080/web/search?search_term_kw=Titan), [2](https://spatialreference.org/ref/iau_2015/60600/)).
* -lco SAME_DIRECTORY=YES, optional, but simply states the PDS4 label and data will be created in the same directory. Normally a subdirectory will be created 
* -convex_hull, sets that an outer bounding box will wrap the data in the output polygon
* **data**: https://astrogeology.usgs.gov/search/map/titan_cassini_iss_global_mosaic_4005m

The resulting GeoCSV has these two columns (precision was truncated):
```
location,WKT
Titan_ISS_P19658_Mosaic_Global_4km.tif,"MULTIPOLYGON (((-0.00 -90.000,-175.2772 -18.534,-177.4158 -13.90099,-177.5940 -7.84158,-177.59405 -7.752475,-28.7821 74.67326,-0.000 90.00,0.000 90.000,117.3564 82.06930,177.861386 -4.1881,177.861 -4.27722,175.54455 -79.4851,0.000 -90.0,-0.000 -90.00)))"
```

Here is the GDAL created PDS4 labels (in degrees). Notice vectors don't have a pixel size but I added the Geographic class to show how that might work for an image. Also some manual edits were applied (e.g., to update the LID). GDAL will warning you about these needed updates, which can be supplied using a [label template](https://gdal.org/drivers/raster/pds4.html#layer-creation-options-vector-table-datasets).:

```
<?xml version="1.0" encoding="UTF-8"?>
<?xml-model href="https://pds.nasa.gov/datastandards/schema/released/pds/v1/PDS4_PDS_1G00.sch" schematypens="http://purl.oclc.org/dsdl/schematron"?>
<?xml-model href="https://pds.nasa.gov/pds4/disp/v1/PDS4_DISP_1G00_1500.sch" schematypens="http://purl.oclc.org/dsdl/schematron"?>
<?xml-model href="https://pds.nasa.gov/pds4/cart/v1/PDS4_CART_1G00_1950.sch" schematypens="http://purl.oclc.org/dsdl/schematron"?>
<Product_Observational xmlns="http://pds.nasa.gov/pds4/pds/v1" xmlns:pds="http://pds.nasa.gov/pds4/pds/v1" xmlns:disp="http://pds.nasa.gov/pds4/disp/v1" xmlns:cart="http://pds.nasa.gov/pds4/cart/v1" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="
    http://pds.nasa.gov/pds4/pds/v1 https://pds.nasa.gov/pds4/pds/v1/PDS4_PDS_1G00.xsd
    http://pds.nasa.gov/pds4/disp/v1 https://pds.nasa.gov/pds4/disp/v1/PDS4_DISP_1G00_1500.xsd
    http://pds.nasa.gov/pds4/cart/v1 https://pds.nasa.gov/pds4/cart/v1/PDS4_CART_1G00_1950.xsd">
  <Identification_Area>
    <logical_identifier>urn:nasa:pds:test_degrees:titan_footprint</logical_identifier>
    <version_id>1.0</version_id>
    <title>Titan Cassini ISS Global Mosaic 4005m Footprint</title>
    <information_model_version>1.16.0.0</information_model_version>
    <product_class>Product_Observational</product_class>
  </Identification_Area>
  <Observation_Area>
    <Time_Coordinates>
      <start_date_time xsi:nil="true" nilReason="inapplicable" />
      <stop_date_time xsi:nil="true" nilReason="inapplicable" />
    </Time_Coordinates>
    <Investigation_Area>
      <name>Cassini</name>
      <type>Mission</type>
      <Internal_Reference>
        <lid_reference>${INVESTIGATION_AREA_LID_REFERENCE}</lid_reference>
        <reference_type>data_to_investigation</reference_type>
      </Internal_Reference>
    </Investigation_Area>
    <Observing_System>
      <Observing_System_Component>
        <name>Cassini</name>
        <type>Spacecraft</type>
      </Observing_System_Component>
      <Observing_System_Component>
        <name>ISS</name>
        <type>Instrument</type>
      </Observing_System_Component>
    </Observing_System>
    <Target_Identification>
      <name>Titan</name>
      <type>Satellite</type>
    </Target_Identification>
    <Discipline_Area>
      <cart:Cartography>
        <Local_Internal_Reference>
          <local_identifier_reference>titan_footprint</local_identifier_reference>
          <local_reference_type>cartography_parameters_to_image_object</local_reference_type>
        </Local_Internal_Reference>
        <cart:Spatial_Domain>
          <cart:Bounding_Coordinates>
            <cart:west_bounding_coordinate unit="deg">-180.0</cart:west_bounding_coordinate>
            <cart:east_bounding_coordinate unit="deg">180.0</cart:east_bounding_coordinate>
            <cart:north_bounding_coordinate unit="deg">90.00</cart:north_bounding_coordinate>
            <cart:south_bounding_coordinate unit="deg">-90.00</cart:south_bounding_coordinate>
          </cart:Bounding_Coordinates>
        </cart:Spatial_Domain>
        <cart:Spatial_Reference_Information>
          <cart:Horizontal_Coordinate_System_Definition>
            <cart:Geographic>
              <cart:geographic_description>
                    The original image used to make the tiled WMTS was 4374 (samples) x 2430 (lines)
                    in size covering 360 x 180 degrees. In kilometers this equates to 4km per pixel or
                    0.0823 degrees per pixel (calculated by 360 degrees / 4374 pixels).
              </cart:geographic_description>
              <cart:latitude_resolution unit="deg">0.0823</cart:latitude_resolution>
              <cart:longitude_resolution unit="deg">0.0823</cart:longitude_resolution>
            </cart:Geographic>
            <cart:Geodetic_Model>
              <cart:latitude_type>Planetocentric</cart:latitude_type>
              <cart:spheroid_name>Titan (2015) - Sphere</cart:spheroid_name>
              <cart:a_axis_radius unit="m">2575000</cart:a_axis_radius>
              <cart:b_axis_radius unit="m">2575000</cart:b_axis_radius>
              <cart:c_axis_radius unit="m">2575000</cart:c_axis_radius>
              <cart:longitude_direction>Positive East</cart:longitude_direction>
            </cart:Geodetic_Model>
          </cart:Horizontal_Coordinate_System_Definition>
        </cart:Spatial_Reference_Information>
      </cart:Cartography>
    </Discipline_Area>
  </Observation_Area>
  <File_Area_Observational>
    <File>
      <file_name>titan_footprint.csv</file_name>
    </File>
    <Table_Delimited>
      <local_identifier>titan_footprint</local_identifier>
      <offset unit="byte">14</offset>
      <parsing_standard_id>PDS DSV 1</parsing_standard_id>
      <records>1</records>
      <record_delimiter>Carriage-Return Line-Feed</record_delimiter>
      <field_delimiter>Comma</field_delimiter>
      <Record_Delimited>
        <fields>2</fields>
        <groups>0</groups>
        <Field_Delimited>
          <name>location</name>
          <field_number>1</field_number>
          <data_type>UTF8_String</data_type>
        </Field_Delimited>
        <Field_Delimited>
          <name>WKT</name>
          <field_number>2</field_number>
          <data_type>ASCII_String</data_type>
        </Field_Delimited>
      </Record_Delimited>
    </Table_Delimited>
  </File_Area_Observational>
</Product_Observational>
```