Simple Cylindrical (aka Plate Carree) is a simplified version of the Equirectangular projection. In short, Simple Cylindrical has an implicit default for scaling latitude = 0.0 (aka standard_parallel_1 or sometimes center latitude). Both projections map latitude and longitude directly to a rectangular grid, preserving relative positions but distorting areas and shapes as you move away from the equator (or away from the defined scaling latitude). Simple Cylindrical (and Equirectangular) are widely used for applications like global raster datasets and basic geographic visualizations because of its simplicity in converting spherical coordinates to Cartesian coordinates. 

Again, the only trick to map Simple Cylindrical to Equirectangular is to set the default of cart:standard_parallel_1 = 0.0.

For new PDS4 information model, you will find the ability to use rectangular pixels (thus the availability of both pixel_resolution_x and pixel_resolution_y). PDS3 allowed only squared pixels, so set those two values to the same input PDS3 MAP_SCALE attribute. While optional, I recommend using meters for pixel_resolution_x and pixel_resolution_y to be consistent with most map projection standards. 

It may also be confusing to see the PDS3 -> PDS4 mapping:

`MAP_SCALE -> pixel_resolution_x and pixel_resolution_y`(recommended as m/pixel)

and

`MAP_RESOLUTION -> pixel_scale_x and pixel_scale_y`(recommended as pixel/deg)

The use of a "resolution" (m/pixel) attribute has been widely adopted by modern map projection standards and formats, so this was also adopted for PDS4. While PDS4 still maintains the PDS3 idea of "scale" (pixel/deg), it is not widely used in other standards since a map projection defines a Cartesian plane in projected meters. For presentation of hard-copy maps, a map scale is traditionally expressed as a 'representative fraction' (the ratio of a hard-copy map to the actual subject surface (e.g. 1:250,000, where one unit of measure on the map equals 250,000 of the same unit on the body surface)). This usage is relevant when map/data are presented on hard-copy media (paper, computer screen, etc). When defining pixel scale for PDS4, within a stored image/array, we are expressing a ratio between the image array and the actual surface (thus, pixel/degree or pixel/distance units).

```
                <cart:Spatial_Reference_Information>
                    <cart:Horizontal_Coordinate_System_Definition>
                        <cart:Planar>
                            <cart:Map_Projection>
                                <cart:map_projection_name>Equirectangular</cart:map_projection_name>
                                <cart:Equirectangular>
                                    <cart:latitude_of_projection_origin unit="deg">0</cart:latitude_of_projection_origin>
                                    <!--  This attribute generally does not exist in planetary labels like PDS3 or ISIS, VICAR 
                                          default this parameter to 0 to be explicit -->
                                    <cart:standard_parallel_1 unit="deg">0</cart:standard_parallel_1>
                                    <!--  $label.IMAGE_MAP_PROJECTION.CENTER_LATITUDE  -->
                                    <cart:longitude_of_central_meridian unit="deg">180</cart:longitude_of_central_meridian>
                                    <!--  $label.IMAGE_MAP_PROJECTION.CENTER_LONGITUDE  -->
                                </cart:Equirectangular>
                            </cart:Map_Projection>
                            <cart:Planar_Coordinate_Information>
                                <cart:planar_coordinate_encoding_method>Coordinate Pair</cart:planar_coordinate_encoding_method>
                                <cart:Coordinate_Representation>
                                    <cart:pixel_resolution_x unit="m/pixel">665.24315270546</cart:pixel_resolution_x>
                                    <!--  $label.IMAGE_MAP_PROJECTION.MAP_SCALE * 1000  -->
                                    <cart:pixel_resolution_y unit="m/pixel">665.24315270546</cart:pixel_resolution_y>
                                    <!--  $label.IMAGE_MAP_PROJECTION.MAP_SCALE * 1000  -->
                                    <cart:pixel_scale_x unit="pixel/deg">64.0</cart:pixel_scale_x>
                                    <!--  $label.IMAGE_MAP_PROJECTION.MAP_RESOLUTION  -->
                                    <cart:pixel_scale_y unit="pixel/deg">64.0</cart:pixel_scale_y>
                                    <!--  $label.IMAGE_MAP_PROJECTION.MAP_RESOLUTION  -->
                                </cart:Coordinate_Representation>
                            </cart:Planar_Coordinate_Information>
                            <cart:Geo_Transformation>
                                <cart:upperleft_corner_x unit="m">-7663601.119166898541152</cart:upperleft_corner_x>
                                <!--  (SAMPLE_PROJECTION_OFFSET + 0.5) * -1 * MAP_SCALE * 1000  -->
                                <cart:upperleft_corner_y unit="m">3831800.559583449270576</cart:upperleft_corner_y>
                                <!--  (LINE_PROJECTION_OFFSET + 0.5) * MAP_SCALE * 1000  -->
                            </cart:Geo_Transformation>
                        </cart:Planar>
                        <cart:Geodetic_Model>
                            <cart:latitude_type>Planetocentric</cart:latitude_type>
                            <!--  $label.IMAGE_MAP_PROJECTION.PROJECTION_LATITUDE_TYPE  -->
                            <cart:a_axis_radius unit="m">2439400</cart:a_axis_radius>
                            <!--  $label.IMAGE_MAP_PROJECTION.A_AXIS_RADIUS * 1000 -->
                            <cart:b_axis_radius unit="m">2439400</cart:b_axis_radius>
                            <!--  $label.IMAGE_MAP_PROJECTION.B_AXIS_RADIUS * 1000 -->
                            <cart:c_axis_radius unit="m">2439400</cart:c_axis_radius>
                            <!--  $label.IMAGE_MAP_PROJECTION.C_AXIS_RADIUS * 1000 -->
                            <cart:longitude_direction>Positive East</cart:longitude_direction>
                            <!--  $label.IMAGE_MAP_PROJECTION.POSITIVE_LONGITUDE_DIRECTION  -->
                        </cart:Geodetic_Model>
                    </cart:Horizontal_Coordinate_System_Definition>
                </cart:Spatial_Reference_Information>
```