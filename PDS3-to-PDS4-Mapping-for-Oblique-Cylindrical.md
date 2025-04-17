This example is based on an early migration for CASSINI Radar BIDR-type images. The author left the original PDS3 mapping as comments in the PDS4 XML labels. See examples here: https://pdsimage2.wr.usgs.gov/Cassini/RADAR/CORADR_0100/DATA/BIDR/

This type of map projection is an extreme example with many attributes to transfer. Most projections will only have a couple of attributes like CENTER_LONGITUDE or CENTER_LATITUDE to transfer

```
<cart:Cartography>
	<Local_Internal_Reference>
		<local_identifier_reference>BIBQD02S301_D100_T019S05_V03.IMG</local_identifier_reference>
		<local_reference_type>cartography_parameters_to_image_object</local_reference_type>
	</Local_Internal_Reference>
	<cart:Spatial_Domain>
		<cart:Bounding_Coordinates>
			<cart:west_bounding_coordinate unit="deg">317.7069209</cart:west_bounding_coordinate>
			<!--  $label.IMAGE_MAP_PROJECTION.WESTERNMOST_LONGITUDE  -->
			<cart:east_bounding_coordinate unit="deg">282.9331605</cart:east_bounding_coordinate>
			<!--  $label.IMAGE_MAP_PROJECTION.EASTERNMOST_LONGITUDE  -->
			<cart:north_bounding_coordinate unit="deg">17.7177641</cart:north_bounding_coordinate>
			<!--  $label.IMAGE_MAP_PROJECTION.MAXIMUM_LATITUDE  -->
			<cart:south_bounding_coordinate unit="deg">-24.9138633</cart:south_bounding_coordinate>
			<!--  $label.IMAGE_MAP_PROJECTION.MINIMUM_LATITUDE  -->
		</cart:Bounding_Coordinates>
	</cart:Spatial_Domain>
	<cart:Spatial_Reference_Information>
		<cart:Horizontal_Coordinate_System_Definition>
			<cart:Planar>
				<cart:Map_Projection>
					<cart:map_projection_name>Oblique Cylindrical</cart:map_projection_name>
					<cart:Oblique_Cylindrical>
						<cart:latitude_of_projection_origin unit="deg">0.000000</cart:latitude_of_projection_origin>
						<!--  $label.IMAGE_MAP_PROJECTION.CENTER_LATITUDE  -->
						<cart:longitude_of_central_meridian unit="deg">0.000000</cart:longitude_of_central_meridian>
						<!--  $label.IMAGE_MAP_PROJECTION.CENTER_LONGITUDE  -->
						<cart:reference_latitude unit="deg">60.8041870</cart:reference_latitude>
						<!--  $label.IMAGE_MAP_PROJECTION.REFERENCE_LATITUDE  -->
						<cart:reference_longitude unit="deg">358.0804050</cart:reference_longitude>
						<!--  $label.IMAGE_MAP_PROJECTION.REFERENCE_LONGITUDE  -->
						<cart:map_projection_rotation unit="deg">90.0000000</cart:map_projection_rotation>
						<!--  $label.IMAGE_MAP_PROJECTION.MAP_PROJECTION_ROTATION  -->
						<cart:oblique_proj_pole_latitude unit="deg">14.329997</cart:oblique_proj_pole_latitude>
						<!--  $label.IMAGE_MAP_PROJECTION.OBLIQUE_PROJ_POLE_LATITUDE  -->
						<cart:oblique_proj_pole_longitude unit="deg">240.876384</cart:oblique_proj_pole_longitude>
						<!--  $label.IMAGE_MAP_PROJECTION.OBLIQUE_PROJ_POLE_LONGITUDE  -->
						<cart:oblique_proj_pole_rotation unit="deg">205.711376</cart:oblique_proj_pole_rotation>
						<!--  $label.IMAGE_MAP_PROJECTION.OBLIQUE_PROJ_POLE_ROTATION  -->
						<cart:oblique_proj_x_axis_vector>(0.48752213,0.01633969,0.87295773)</cart:oblique_proj_x_axis_vector>
						<!--  $label.IMAGE_MAP_PROJECTION.OBLIQUE_PROJ_X_AXIS_VECTOR  -->
						<cart:oblique_proj_y_axis_vector>(0.73481994,0.53231026,-0.42033967)</cart:oblique_proj_y_axis_vector>
						<!--  $label.IMAGE_MAP_PROJECTION.OBLIQUE_PROJ_Y_AXIS_VECTOR  -->
						<cart:oblique_proj_z_axis_vector>(-0.47155258,0.84639163,0.24750630)</cart:oblique_proj_z_axis_vector>
						<!--  $label.IMAGE_MAP_PROJECTION.OBLIQUE_PROJ_Z_AXIS_VECTOR  -->
						<cart:look_direction>LEFT</cart:look_direction>
						<!--  $label.IMAGE_MAP_PROJECTION.LOOK_DIRECTION  -->
					</cart:Oblique_Cylindrical>
				</cart:Map_Projection>
				<cart:Planar_Coordinate_Information>
					<cart:planar_coordinate_encoding_method>Coordinate Pair</cart:planar_coordinate_encoding_method>
					<cart:Coordinate_Representation>
						<cart:pixel_resolution_x unit="m/pixel">5617.7785</cart:pixel_resolution_x>
						<!--  $label.IMAGE_MAP_PROJECTION.MAP_SCALE * 1000  -->
						<cart:pixel_resolution_y unit="m/pixel">5617.7785</cart:pixel_resolution_y>
						<!--  $label.IMAGE_MAP_PROJECTION.MAP_SCALE * 1000  -->
						<cart:pixel_scale_x unit="pixel/deg">8.0000000</cart:pixel_scale_x>
						<!--  $label.IMAGE_MAP_PROJECTION.MAP_RESOLUTION  -->
						<cart:pixel_scale_y unit="pixel/deg">8.0000000</cart:pixel_scale_y>
						<!--  $label.IMAGE_MAP_PROJECTION.MAP_RESOLUTION  -->
					</cart:Coordinate_Representation>
				</cart:Planar_Coordinate_Information>
				<cart:Geo_Transformation>
					<cart:upperleft_corner_x unit="m">719075.648</cart:upperleft_corner_x>
					<!--  (SAMPLE_PROJECTION_OFFSET + 0.5) * -1 * MAP_SCALE * 1000  -->
					<cart:upperleft_corner_y unit="m">-2381938.0840000003</cart:upperleft_corner_y>
					<!--  (LINE_PROJECTION_OFFSET + 0.5) * MAP_SCALE * 1000  -->
				</cart:Geo_Transformation>
			</cart:Planar>
			<cart:Geodetic_Model>
				<cart:latitude_type>Planetographic</cart:latitude_type>
				<cart:spheroid_name>TITAN</cart:spheroid_name>
				<!--  TITAN  -->
				<cart:a_axis_radius unit="m">2575000</cart:a_axis_radius>
				<!--  $label.IMAGE_MAP_PROJECTION.A_AXIS_RADIUS * 1000  -->
				<cart:b_axis_radius unit="m">2575000</cart:b_axis_radius>
				<!--  $label.IMAGE_MAP_PROJECTION.B_AXIS_RADIUS * 1000  -->
				<cart:c_axis_radius unit="m">2575000</cart:c_axis_radius>
				<!--  $label.IMAGE_MAP_PROJECTION.C_AXIS_RADIUS * 1000  -->
				<cart:longitude_direction>Positive West</cart:longitude_direction>
				<!--  $label.IMAGE_MAP_PROJECTION.POSITIVE_LONGITUDE_DIRECTION  -->
			</cart:Geodetic_Model>
		</cart:Horizontal_Coordinate_System_Definition>
	</cart:Spatial_Reference_Information>
</cart:Cartography>
```