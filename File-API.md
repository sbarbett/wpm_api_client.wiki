Methods for uploading and managing data files (technically a subset of the Scripting API).

# Method summary

**[list()](#list)**

&emsp;&emsp;List all files in account

**[retrieve()](#retrieve)**

&emsp;&emsp;Retrieve file info

**[delete()](#delete)**

&emsp;&emsp;Delete a file

**[upload()](#upload)**

&emsp;&emsp;Upload a file

## <a name="list">list</a>

**list**()

List all files in account

**Example:**

```python
c.file().list()
```

## <a name="retrieve">retrieve</a>

**retrieve**()

Retrieve file info

**Example:**

```python
c.file('service_id').retrieve()
```

## <a name="delete">delete</a>

**delete**()

Delete a file

**Example:**

```python
c.file('service_id').delete()
```

## <a name="upload">upload</a>

**upload**(string file_path, string mime_type)

Upload a file

**Arguments:**

&emsp;&emsp;_file_path_ - Path to the file on the system making the request

&emsp;&emsp;_(optional) mime_type_ - The file's MIME type. The client will guess if not specified

**Example:**

```python
c.file().upload('~/myfile.txt', 'text/plain')
```