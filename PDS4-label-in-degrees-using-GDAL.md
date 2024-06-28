GDAL has been written to automatically convert from an image in degrees to the Equirectangular projection in meters. This is more of a best practice than a PDS4 requirement. Both PDS3 and ISIS cubes have never supported map projected images in degrees. We brought this forward into PDS4. When GDAL (ogr) converts GIS vector files, the default will be to allow a geographic (ocentric) in degrees. This is because most vector files are stored in decimal degrees (and thus their vertices use degrees). To show case this, we can convert a shapefile in degrees to PDS4 or create an image footprint in degrees for the image. 

Using this Titan global image, I used the recent GDAL version (3.8+) to make a simple PDS4 labeled GeoCSV.

`gdal_footprint -of PDS4 -t_srs IAU:60600 -lco SAME_DIRECTORY=YES -convex_hull Titan_ISS_P19658_Mosaic_Global_4km.tif titan_footprint.xml`

data: https://astrogeology.usgs.gov/search/map/titan_cassini_iss_global_mosaic_4005m

The resulting GeoCSV has these two columns (precision was truncated):
```
location,WKT
Titan_ISS_P19658_Mosaic_Global_4km.tif,"MULTIPOLYGON (((-0.00 -90.000,-175.2772 -18.534,-177.4158 -13.90099,-177.5940 -7.84158,-177.59405 -7.752475,-28.7821 74.67326,-0.000 90.00,0.000 90.000,117.3564 82.06930,177.861386 -4.1881,177.861 -4.27722,175.54455 -79.4851,0.000 -90.0,-0.000 -90.00)))"
```

The resulting PDS4 labels (in degrees). Notice vectors don't have a pixel size and some manual edits were applied to update the LID. GDAL will warning you about these types of needed updates.:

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
          <local_identifier_reference>footprint</local_identifier_reference>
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
            <cart:Geographic />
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