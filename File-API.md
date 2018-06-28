Methods for uploading and managing data files (technically a subset of the Scripting API).

# Method summary

**[list](#list)**

&emsp;&emsp;List all files in account

**[retrieve](#retrieve)**

&emsp;&emsp;Retrieve file info

**[delete](#delete)**

&emsp;&emsp;Delete a file

**[upload](#upload)**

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