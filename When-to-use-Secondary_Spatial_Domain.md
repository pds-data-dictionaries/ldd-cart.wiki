Unlike <cart:Spatial_Domain>, which is generally required for map projected datasets, <cart:Secondary_Spatial_Domain> will always be optional. The Secondary_Spatial_Domain class was added to assist when a data provider would like to support the bounding degrees in two different systems (e.g. Positive East Longitudes and Positive West Longitudes or Planetocentric and Planetographic). Generally Positive East Longitudes are better supported in modern mapping applications, whereas Positive West Longitudes are needed to support bodies which have historically been defined as such. One such body is Europa. The IAU allows both systems but highly recommends using the system historically used in past publications. As a modern example, the Europa Clipper mission, for their PDS archives, has agreed to support both Positive East and Positive West Longitudes within their labels.

Here is an example PDS4 label showing both the Spatial_Domain and Secondary_Spatial_Domain classes. Note how the Spatial_Domain relies on the Geodetic_Model class to define the longitude and latitude systems. The Geodetic_Model is to be used by any map projection software. For more information about CART [see](https://pds-data-dictionaries.github.io/ldd-cart/user/user-guide.html). For more tips on using CART see more pages on this [wiki](https://github.com/pds-data-dictionaries/ldd-cart/wiki).

Note for PDS3 standards, this topic is addressed [here](https://pds.nasa.gov/datastandards/pds3/standards/sr/Chapter02.pdf). While not officially ported as an official PDS4 stance, it would be good to follow as close as possible.

```
...
   <cart:Cartography>
     <Local_Internal_Reference>
       <local_identifier_reference>image</local_identifier_reference>
       <local_reference_type>cartography_parameters_to_image_object</local_reference_type>
     </Local_Internal_Reference>

     <cart:Spatial_Domain>
       <cart:Bounding_Coordinates>
         <cart:west_bounding_coordinate unit="deg">0.0</cart:west_bounding_coordinate>
         <cart:east_bounding_coordinate unit="deg">360.0</cart:east_bounding_coordinate>
         <cart:north_bounding_coordinate unit="deg">90.0</cart:north_bounding_coordinate>
         <cart:south_bounding_coordinate unit="deg">-90.0</cart:south_bounding_coordinate>
       </cart:Bounding_Coordinates>
     </cart:Spatial_Domain>

     <cart:Secondary_Spatial_Domain>
       <cart:Bounding_Coordinates>
         <cart:west_bounding_coordinate unit="deg">360.0</cart:west_bounding_coordinate>
         <cart:east_bounding_coordinate unit="deg">0.0</cart:east_bounding_coordinate>
         <cart:north_bounding_coordinate unit="deg">90.0</cart:north_bounding_coordinate>
         <cart:south_bounding_coordinate unit="deg">-90.0</cart:south_bounding_coordinate>
       </cart:Bounding_Coordinates>
       <cart:longitude_direction>Positive West</cart:longitude_direction>
       <cart:latitude_type>Planetographic</cart:latitude_type>
     </cart:Secondary_Spatial_Domain>
     
     <cart:Spatial_Reference_Information>
       <cart:Horizontal_Coordinate_System_Definition>
         <cart:Planar>
           <cart:Map_Projection>
             <cart:map_projection_name>Equirectangular</cart:map_projection_name>
             <cart:Equirectangular>
               <cart:latitude_of_projection_origin unit="deg">0</cart:latitude_of_projection_origin>
               <cart:standard_parallel_1 unit="deg">0</cart:standard_parallel_1>
               <cart:longitude_of_central_meridian unit="deg">180</cart:longitude_of_central_meridian>
             </cart:Equirectangular>
           </cart:Map_Projection>
           <cart:Planar_Coordinate_Information>
             <cart:planar_coordinate_encoding_method>Coordinate Pair</cart:planar_coordinate_encoding_method>
             <cart:Coordinate_Representation>
               <cart:pixel_resolution_x unit="m/pixel">500.0</cart:pixel_resolution_x>
               <cart:pixel_resolution_y unit="m/pixel">500.0</cart:pixel_resolution_y>
               <cart:pixel_scale_x unit="pixel/deg">54.53</cart:pixel_scale_x>
               <cart:pixel_scale_y unit="pixel/deg">54.53</cart:pixel_scale_y>
             </cart:Coordinate_Representation>
           </cart:Planar_Coordinate_Information>
           <cart:Geo_Transformation>
             <cart:upperleft_corner_x unit="m">-4907750.3455</cart:upperleft_corner_x>
             <cart:upperleft_corner_y unit="m">2453875.1728</cart:upperleft_corner_y>
           </cart:Geo_Transformation>
         </cart:Planar>
         <cart:Geodetic_Model>
           <cart:latitude_type>Planetocentric</cart:latitude_type>
           <cart:spheroid_name>Europa</cart:spheroid_name>
           <cart:a_axis_radius unit="m">1562600.0</cart:a_axis_radius>
           <cart:b_axis_radius unit="m">1562600.0</cart:b_axis_radius>
           <cart:c_axis_radius unit="m">1562600.0</cart:c_axis_radius>
           <cart:longitude_direction>Positive East</cart:longitude_direction>
         </cart:Geodetic_Model>
       </cart:Horizontal_Coordinate_System_Definition>
     </cart:Spatial_Reference_Information>
   </cart:Cartography>
...
```
