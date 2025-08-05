Credits: I apologize to the original author as there is no authorship in the original script. I am not having luck finding the original code online and forgot where I located it. Once PDS4 labels are created, this script can recursively scrape the XML labels to create a simple CSV collection listing.

original name: create_context.py
```
import os
import xml.etree.ElementTree as ET

def extract_logical_identifier(xml_path):
    for root, dirs, files in os.walk(xml_path):
        for file in files:
            if file.endswith('.xml'):
                xml_file = os.path.join(root, file)
                key = 'logical_identifier'
                value = find_value_in_xml(xml_file, key)
                if value:
                    print(f'P,{value}::1.0')


def find_recursive(element, key, namespaces):
    for namespace in namespaces:
        if element.tag == f"{namespace}{key}":
            return element.text
    for child in element:
        result = find_recursive(child, key, namespaces)
        if result is not None:
            return result
    return None


def find_value_in_xml(file_path, key):
    tree = ET.parse(file_path)
    root = tree.getroot()

    # Extract namespaces from the root element
    namespaces = dict([node for _, node in ET.iterparse(file_path, events=['start-ns'])])
    # Add brackets to namespaces
    namespaces = {k: '{' + v + '}' for k, v in namespaces.items()}
    value = find_recursive(root, key, namespaces.values())
    if value:
        return value
    else:
        return "" 


# Example usage
extract_logical_identifier('./')
```

