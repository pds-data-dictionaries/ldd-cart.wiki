This page shows how to:
1. Fix incorrect projection offsets from the original PDS3 label
2. Use a separate options file on the GDAL line to list several conversion options
3. recursively run GDAL over a directory tree creating a label next to an existing PDS3 image
4. Use a PDS XML template during GDAL PDS4 label creation

***

1. For the Magellan FMAP mosaics (mg_1103 - mg_1416), there is a known issue in the PDS3 label which defined the PROJ_SAMPLE and PROJ_LINE offsets incorrectly. This is listed in a PDS3 errata file for the archive. GDAL has an override to help fix this issue. During a PDS4 label creation or conversion, for Magellan FMAPs, these will correct the georegistration:

```
--config PDS_SampleProjOffset_Mult 1.0
--config PDS_LineProjOffset_Mult -1.0
--config PDS_SampleProjOffset_Shift 1.5
--config PDS_LineProjOffset_Shift 1.5
```

2. For our run, we list these registration updates and a couple more options in a separate file for the GDAL run. This file can be listed on the GDAL commandline using "-optfile mgn_offset_conf.txt".

options file: mgn_offset_conf.txt:
```
#Conversion parameters for the Magellan dataset
#first, fix a known georeferencing offset issue for all FMAPs

--config PDS_SampleProjOffset_Mult 1.0
--config PDS_LineProjOffset_Mult -1.0
--config PDS_SampleProjOffset_Shift 1.5
--config PDS_LineProjOffset_Shift 1.5

-co template=/home/user/PDS4/magellan/mgn_fmap.xml
-co CREATE_LABEL_ONLY=YES
-co ARRAY_TYPE=Array_2D_Map
```

***

3. To run recursively over a whole directory tree, here is a Python script to do that.

```
import os
import subprocess
import argparse

## example to run this script:
## > python run_pds4_recursive.py /PDS4/magellan_fmaps_PDS3_archive

## example GDAL conversion (which this script runs for you)
## gdal_translate fl73n051.img fl73n051.xml -of PDS4 --optfile /home/user/PDS4/magellan/mgn_fmap.xml -co VAR_LID=fl73n051


def run_gdal_recursively(directory, gdal_opts):
    i = 0
    for root, dirs, files in os.walk(directory):
        for file in files:
            if file.endswith(".img"):  # Adjust the file extension as needed
                file_path = os.path.join(root, file)

                lid = file.lower().replace(".img","")
                out = file.replace(".img",".xml")

                # Change to the directory containing the file
                os.chdir(root)

                command = f"gdal_translate {file} {out} {gdal_opts} -co VAR_LID={lid}" 
                print(f"Running command in {root}: {command}")
                subprocess.run(command, shell=True)
                i=i+1
    return i


def main():
    parser = argparse.ArgumentParser(description='Run GDAL command recursively.')
    parser.add_argument('directory', help='Root directory to search')
    args = parser.parse_args()

    opts = "-of PDS4 --optfile /home/user/PDS4/magellan/mgn_offset_conf.txt"
    cnt = run_gdal_recursively(args.directory, opts)
    print(f"{cnt} run to PDS4")

if __name__ == '__main__':
    main()

```

***

4. Lastly, here is the PDS4 template for the Magellan-derived FMAP mosaics used for this run. Note the use of the "LID" template variable, listed as ${LID}, which is meant to be replaced during the gdal commandline run using "-co VAR_LID=fl73n051". Here, GDAL will overwrite the CART and ARRAY template sections using the input PDS3 file.

mgn_fmap.xml
```
<?xml version="1.0" encoding="utf-8" standalone="no"?>
<?xml-model href="https://pds.nasa.gov/pds4/pds/v1/PDS4_PDS_1L00.sch" schematypens="http://purl.oclc.org/dsdl/schematron"?>
<?xml-model href="https://pds.nasa.gov/pds4/cart/v1/PDS4_CART_1L00_1970.sch" schematypens="http://purl.oclc.org/dsdl/schematron"?>
<?xml-model href="https://pds.nasa.gov/pds4/disp/v1/PDS4_DISP_1L00_1510.sch" schematypens="http://purl.oclc.org/dsdl/schematron"?>
<?xml-model href="https://pds.nasa.gov/pds4/proc/v1/PDS4_PROC_1L00_1300.sch" schematypens="http://purl.oclc.org/dsdl/schematron"?>
<Product_Observational xmlns="http://pds.nasa.gov/pds4/pds/v1"
    xmlns:proc="http://pds.nasa.gov/pds4/proc/v1" 
    xmlns:disp="http://pds.nasa.gov/pds4/disp/v1"
    xmlns:cart="http://pds.nasa.gov/pds4/cart/v1"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation=
            "http://pds.nasa.gov/pds4/pds/v1  https://pds.nasa.gov/pds4/pds/v1/PDS4_PDS_1A10.xsd 
            http://pds.nasa.gov/pds4/proc/v1 https://pds.nasa.gov/pds4/proc/v1/PDS4_PROC_1L00_1300.xsd
            http://pds.nasa.gov/pds4/disp/v1 https://pds.nasa.gov/pds4/disp/v1/PDS4_DISP_1L00_1510.xsd 
            http://pds.nasa.gov/pds4/cart/v1 https://pds.nasa.gov/pds4/cart/v1/PDS4_CART_1L00_1970.xsd">
    <Identification_Area>
	    <logical_identifier>urn:nasa:pds:magellan_fmap_mosaics:data:${LID}</logical_identifier>
        <version_id>1.0</version_id>
        <title>Magellan Full-resolution Mosaic Image Data Record (FMAP): ${LID}</title>
        <information_model_version>1.21.0.0</information_model_version>
        <product_class>Product_Observational</product_class>
        <Citation_Information>
            <author_list>Astrogeology Science Center, United States Geologic Survey</author_list>
            <editor_list>Hare, Trent</editor_list>
            <publication_year>2020</publication_year>
            <description>Stereo-derived topography produced from the Magellan stereo data.</description>
        </Citation_Information>
        <Alias_List>
            <Alias>
                <alternate_id>MGN-V-RDRS-5-MIDR-FULL-RES-V1.0</alternate_id>
                <alternate_title>MGN V RDRS DERIVED MOSAIC IMAGE DATA RECORD FULL RES V1.0</alternate_title>
                <comment>Name and title of original PDS3 archive</comment>
            </Alias>
        </Alias_List>
        <Modification_History>
            <Modification_Detail>
                <modification_date>2025-01-15</modification_date>
                <version_id>1.0</version_id>
                <description>
                This data set, called the Magellan FMAP, contains the PDS4-migrated Magellan Full-resolution Mosaic 
                Image Data Records (F-MIDR) which consists of SAR mosaics generated from F-BIDRs 
                (i.e., with 75 meters / pixel). 
                Each F-MIDR is in a sinusoidal equal area projection and has an origin at 0 degrees 
                latitude, with the central meridian defined as the longitude bisecting the mosaic. 
                Each F-MIDR has 7168 lines (aligned with latitude) by 8192 samples, arranged on 
                the original CD-ROMs as 56 1024 x 1024 files. F-MIDRs have been generated for key 
                terrains on the planet, regions where highest spatial resolution is required for analysis.
                </description>
            </Modification_Detail>
        </Modification_History>
    </Identification_Area>
    <Observation_Area>
        <Time_Coordinates>
            <start_date_time>1990Z</start_date_time>
            <stop_date_time>1992Z</stop_date_time>
        </Time_Coordinates>
        <Primary_Result_Summary>
            <purpose>Science</purpose>
            <processing_level>Derived</processing_level>
            <description>This is a mosaic for left-look, right-look, and stereo-look as covered by Magellan Cycle 1 through Cycle 3.</description>
        </Primary_Result_Summary>
        <Investigation_Area>
            <name>MAGELLAN</name>
            <type>Mission</type>
            <Internal_Reference>
                <lid_reference>urn:nasa:pds:context:investigation:mission.magellan</lid_reference>
                <reference_type>data_to_investigation</reference_type>
            </Internal_Reference>
        </Investigation_Area>
        <Observing_System>
            <Observing_System_Component>
                <name>MAGELLAN</name>
                <type>Spacecraft</type>
                <Internal_Reference>
                    <lid_reference>urn:nasa:pds:context:instrument_host:spacecraft.mgn</lid_reference>
                    <reference_type>is_instrument_host</reference_type>
                </Internal_Reference>
            </Observing_System_Component>
            <Observing_System_Component>
                <name>RADAR SYSTEM for MGN</name>
                <type>Instrument</type>
                <Internal_Reference>
                    <lid_reference>urn:nasa:pds:context:instrument:rdrs.mgn</lid_reference>
                    <reference_type>is_instrument</reference_type>
                </Internal_Reference>
            </Observing_System_Component>
        </Observing_System>
        <Target_Identification>
            <name>Venus</name>
            <type>Planet</type>
            <Internal_Reference>
                <lid_reference>urn:nasa:pds:context:target:planet.venus</lid_reference>
                <reference_type>data_to_target</reference_type>
            </Internal_Reference>
        </Target_Identification>
        <Discipline_Area>
            <proc:Processing_Information>
                <Local_Internal_Reference>
                    <comment>Original DN note from PDS3 label:

                    DN = 5 * (MIN(MAX(RV {DB},-20),30) + 20) + 1, where RV = specific
                    radar cross-section divided by the Muhleman Law value,
                    SIGMA0(THETA) = 0.0118 COS(THETA) / ((SIN(THETA) +
                    0.111 COS(THETA))**3) where THETA is the scattering angle.
                    </comment>
                    <local_identifier_reference>note</local_identifier_reference>
                    <local_reference_type>processing_information_to_data_object</local_reference_type>
                </Local_Internal_Reference>
            </proc:Processing_Information>
            <disp:Display_Settings>
                <Local_Internal_Reference>
                    <local_identifier_reference>image</local_identifier_reference>
                    <local_reference_type>display_settings_to_array</local_reference_type>
                </Local_Internal_Reference>
                <disp:Display_Direction>
                    <disp:horizontal_display_axis>Sample</disp:horizontal_display_axis>
                    <disp:horizontal_display_direction>Left to Right</disp:horizontal_display_direction>
                    <disp:vertical_display_axis>Line</disp:vertical_display_axis>
                    <disp:vertical_display_direction>Top to Bottom</disp:vertical_display_direction>
                </disp:Display_Direction>
            </disp:Display_Settings>
            <cart:Cartography>
                <Local_Internal_Reference>
                    <local_identifier_reference>image</local_identifier_reference>
                    <local_reference_type>cartography_parameters_to_image_object</local_reference_type>
                </Local_Internal_Reference>
                <cart:Spatial_Domain>
                    <cart:Bounding_Coordinates>
                        <cart:west_bounding_coordinate unit="deg">-180.0</cart:west_bounding_coordinate>
                        <cart:east_bounding_coordinate unit="deg">180.0</cart:east_bounding_coordinate>
                        <cart:north_bounding_coordinate unit="deg">90.0</cart:north_bounding_coordinate>
                        <cart:south_bounding_coordinate unit="deg">-90.0</cart:south_bounding_coordinate>
                    </cart:Bounding_Coordinates>
                </cart:Spatial_Domain>
                <cart:Spatial_Reference_Information>
                    <cart:Horizontal_Coordinate_System_Definition>
                        <cart:Planar>
                            <cart:Map_Projection>
                                <cart:map_projection_name>Equirectangular</cart:map_projection_name>
                                <cart:Equirectangular>
                                    <cart:standard_parallel_1 unit="deg">0</cart:standard_parallel_1>
                                    <cart:longitude_of_central_meridian unit="deg">0.0</cart:longitude_of_central_meridian>
                                    <cart:latitude_of_projection_origin unit="deg">0.0</cart:latitude_of_projection_origin>
                                </cart:Equirectangular>
                            </cart:Map_Projection>
                            <cart:Planar_Coordinate_Information>
                                <cart:planar_coordinate_encoding_method>Coordinate Pair</cart:planar_coordinate_encoding_method>
                                <cart:Coordinate_Representation>
                                    <cart:pixel_resolution_x unit="m/pixel">600</cart:pixel_resolution_x>
                                    <cart:pixel_resolution_y unit="m/pixel">600</cart:pixel_resolution_y>
                                    <cart:pixel_scale_x unit="pixel/deg">176.0</cart:pixel_scale_x>
                                    <cart:pixel_scale_y unit="pixel/deg">176.0</cart:pixel_scale_y>
                                </cart:Coordinate_Representation>
                            </cart:Planar_Coordinate_Information>
                            <cart:Geo_Transformation>
                                <cart:upperleft_corner_x unit="m">-1690078.35735304</cart:upperleft_corner_x>
                                <cart:upperleft_corner_y unit="m">8143885.38509742</cart:upperleft_corner_y>
                            </cart:Geo_Transformation>
                        </cart:Planar>
                        <cart:Geodetic_Model>
                            <cart:latitude_type>planetocentric</cart:latitude_type>
                            <cart:semi_major_radius unit="m">6051800.0</cart:semi_major_radius>
                            <cart:semi_minor_radius unit="m">6051800.0</cart:semi_minor_radius>
                            <cart:polar_radius unit="m">6051800.0</cart:polar_radius>
                            <cart:longitude_direction>Positive East</cart:longitude_direction>
                        </cart:Geodetic_Model>
                    </cart:Horizontal_Coordinate_System_Definition>
                </cart:Spatial_Reference_Information>
            </cart:Cartography>
        </Discipline_Area>
    </Observation_Area>
    <Reference_List>
        <External_Reference>
            <doi>10.17189/1522523</doi>
            <reference_text>Pettengill, G., MGN V RDRS DERIVED MOSAIC IMAGE DATA RECORD FULL RES V1.0, 
            MGN-V-RDRS-5-MIDR-FULL-RES-V1.0, NASA Planetary Data System, 1991, DOI: 10.17189/1522523.
            </reference_text>
        </External_Reference>
        <External_Reference>
            <reference_text>Ford, J. P., Plaut, J. J., Weitz, C. M., Farr, T. G., Senske, D. A., Stofan, E. R., 
            Michaels, G., and Parker, T. J. (1993). Guide to Magellan Image Interpretation. JPL 
            Publication 93-24 pp. 1-18. https://ntrs.nasa.gov/archive/nasa/casi.ntrs.nasa.gov/19940013181.pdf
            </reference_text>
        </External_Reference>
        <External_Reference>
            <reference_text>Ford, J. P., Blom, R. G., Crisp, J. A., Elachi, C., Farr, T. G., Saunders, R. S., 
            Theilig, E. E., et al. (1989). Spaceborne Radar Observations, A guide for Magellan radar-image 
            analysis. JPL Publication 89-41. https://ntrs.nasa.gov/archive/nasa/casi.ntrs.nasa.gov/19900013510.pdf
            </reference_text>
        </External_Reference>
    </Reference_List>
    <File_Area_Observational>
        <File>
            <file_name>fmap_mosaic.img</file_name>
        </File>
        <Array_2D_Map>
            <local_identifier>image</local_identifier>
            <offset unit="byte">0</offset>
            <axes>2</axes>
            <axis_index_order>Last Index Fastest</axis_index_order>
            <Element_Array>
                <data_type>IEEE754LSBSingle</data_type>
                <scaling_factor>1.0</scaling_factor>
                <value_offset>6040000.0</value_offset>
            </Element_Array>
            <Axis_Array>
                <axis_name>Line</axis_name>
                <elements>21549</elements>
                <sequence_number>1</sequence_number>
            </Axis_Array>
            <Axis_Array>
                <axis_name>Sample</axis_name>
                <elements>34505</elements>
                <sequence_number>2</sequence_number>
            </Axis_Array>
        </Array_2D_Map>
    </File_Area_Observational>
</Product_Observational>
```