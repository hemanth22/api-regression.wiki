Welcome to the api-regression wiki!

NOT Tested Yet


```python
import xml.etree.ElementTree as ET

def read_xml(file_path):
    try:
        with open(file_path, 'r', encoding='utf-8') as file:
            return file.read()
    except FileNotFoundError:
        return f"Error: {file_path} not found."
    except Exception as e:
        return f"Error reading {file_path}: {e}"

def reader_xml(a_content_helper,b_content_helper):
    # Read the contents of a.xml and b.xml
    #a_content = read_xml('Add_TC01.xml')
    a_content = read_xml(a_content_helper)
    #b_content = read_xml('Response_Add_TC01.xml')
    b_content = read_xml(b_content_helper)
    # Print the contents wrapped in <tr> tags
    print(f"<html><body>")
    print(f"<br/>")
    print(f"<table border=\"8\" cellpadding=\"3\" style=\"border-collapse: col\">")
    print(f"<tr>")
    print(f"<th>Request</th>")
    print(f"<th>Response</th>")
    print(f"</tr>")
    print(f"<tr>")
    print(f"<td><xmp>{a_content}</xmp></td>")
    print(f"<td><xmp>{b_content}</xmp></td>")
    print(f"</tr>")
    print(f"</table>")
    print(f"<br/>")
    print(f"</body></html>")a


reader_xml('Add_TC01.xml','Response_Add_TC01.xml')
```