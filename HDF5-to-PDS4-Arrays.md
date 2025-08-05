Shown as a very simple example to help potentially automate parsing a HDF5 file to parts of a PDS4 label.

Data tested was an existing HDF5 from [Lucy Thermal Emission Spectrometer](https://pds-smallbodies.astro.umd.edu/data_sb/missions/lucy/index.shtml) (L'TES), specifically file: tes_0752128689_02105_eng_03.hdf

Depending on the input, this example script will need updates.

```
# Generated with help from Copilot, 2025
# Very rough example parsing an HDF5 for PDS4 arrays
# License CC0
import h5py
import sys

def case_dtype(value):
    if "i4" in value:
        return "UnsignedByte"
    elif "uint8" in value:
        return "UnsignedByte"
    elif "f4" in value:
        return "IEEE754MSBSingle"
    elif "f8" in value:
        return "IEEE754MSBDouble"
    else:
        return "Unknown"

def print_datasets(file_name):
    datasets = []
    tables = []
    PDS4 = True
    # print(f"Input file: {file_name}")
    with h5py.File(file_name, 'r') as f:
        def visit_datasets(name, node):
            if isinstance(node, h5py.Dataset):
                offset = node.id.get_offset()
                size_in_bytes = node.id.get_storage_size()
                dtype = case_dtype(str(node.dtype))
                data_type = "array" if node.ndim > 1 else "table"
                shape = node.shape

                if (data_type == "array"):
                    datasets.append((name, offset, size_in_bytes, dtype, data_type, shape))
                else:
                    tables.append((name, offset, size_in_bytes))
        
        f.visititems(visit_datasets)

        # Sort datasets by their offset (order in the file)
        datasets.sort(key=lambda x: x[1])
    
        for name, offset, size_in_bytes, dtype, data_type, shape in datasets:
            print(f"        <!-- {name}, Offset: {offset} bytes, Size: {size_in_bytes} bytes, Data Type: {dtype}, Type: {data_type}, Shape: {shape} -->")
            if (PDS4):
                PDS4_array = ""
                if ((shape[0] < 2) and (shape[2] < 2)):
                    PDS4_array = f"""        <Array_1D>
            <name>{name}</name>
            <offset unit="byte">{offset}</offset>
            <axes>1</axes>
            <axis_index_order>Last Index Fastest</axis_index_order>
            <description>add description for {name}</description>
            <Element_Array>
                <data_type>{dtype}</data_type>
            </Element_Array>
            <Axis_Array>
                <axis_name>observation</axis_name>
                <elements>{shape[1]}</elements>
                <sequence_number>1</sequence_number>
            </Axis_Array>
        </Array_1D>"""
                elif ((shape[1] > 1) and (shape[2] > 1)):
                    PDS4_array = f"""        <Array_2D>
            <name>{name}</name>
            <offset unit="byte">{offset}</offset>
            <axes>2</axes>
            <axis_index_order>Last Index Fastest</axis_index_order>
            <description>add description for {name}</description>
            <Element_Array>
                <data_type>{dtype}</data_type>
            </Element_Array>
            <Axis_Array>
                <axis_name>line</axis_name>
                <elements>{shape[1]}</elements>
                <sequence_number>1</sequence_number>
            </Axis_Array>
            <Axis_Array>
                <axis_name>sample</axis_name>
                <elements>{shape[2]}</elements>
                <sequence_number>2</sequence_number>
            </Axis_Array>
        </Array_2D>"""
                elif ((shape[0] > 1) and (shape[2] > 1)):
                    PDS4_array = f"""        <Array_3D>
            <name>{name}</name>
            <offset unit="byte">{offset}</offset>
            <axes>3</axes>
            <axis_index_order>Last Index Fastest</axis_index_order>
            <description>add description for {name}</description>
            <Element_Array>
                <data_type>{dtype}</data_type>
            </Element_Array>
            <Axis_Array>
                <axis_name>band</axis_name>
                <elements>{shape[0]}</elements>
                <sequence_number>1</sequence_number>
            </Axis_Array>
            <Axis_Array>
                <axis_name>line</axis_name>
                <elements>{shape[1]}</elements>
                <sequence_number>2</sequence_number>
            </Axis_Array>
            <Axis_Array>
                <axis_name>sample</axis_name>
                <elements>{shape[2]}</elements>
                <sequence_number>3</sequence_number>
            </Axis_Array>
        </Array_3D>"""

                print(PDS4_array)

        for name, offset, size_in_bytes in tables:
            print(f"        <!-- {name}, Offset: {offset} bytes, Size: {size_in_bytes} bytes -->")
            if (PDS4):
                PDS4_array = f"""        <Stream_Text>
            <name>header</name>
            <offset unit="byte">{offset}</offset>
            <object_length unit="byte">{size_in_bytes}</object_length>
            <parsing_standard_id>7-Bit ASCII Text</parsing_standard_id>
            <record_delimiter>Line-Feed</record_delimiter>
        </Stream_Text>"""
                print(PDS4_array)

if __name__ == "__main__":
    if len(sys.argv) != 2:
        print("Usage: python this_script.py <HDF5 file>")
    else:
        filename = sys.argv[1]
        print_datasets(filename)
```