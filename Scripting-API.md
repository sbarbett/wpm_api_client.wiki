Methods for creating and managing test scripts for use in load testing and monitoring.

# Method summary

**[endpoint()](#endpoint)**

&emsp;&emsp;Navigate to a single url with a basic RBU script

**[validate()](#validate)**

&emsp;&emsp;Trigger script validation

**[list()](#list)**

&emsp;&emsp;List all scripts associated with the account

**[list_valid()](#list_valid)**

&emsp;&emsp;List all valid scripts

**[list_invalid()](#list_invalid)**

&emsp;&emsp;List all invalid scripts

**[upload()](#upload)**

&emsp;&emsp;Upload a test script

**[clone()](#clone)**

&emsp;&emsp;Clone an existing script

**[delete()](#delete)**

&emsp;&emsp;Delete a script

**[retrieve()](#retrieve)**

&emsp;&emsp;Retrieve a script's information

**[update()](#update)**

&emsp;&emsp;Update an existing script

## <a name="endpoint">endpoint</a>

**endpoint**(string url)

Navigate to a single url with a basic RBU script

**Arguments:**

&emsp;&emsp;_url_ - The url to monitor

**Example:**

```python
c.script().endpoint('https://www.example.com/')
```

## <a name="validate">validate</a>

**validate**()

Trigger script validation

**Example:**

```python
c.script().validate('script_id')
```

## <a name="list">list</a>

**list**()

List all scripts associated with the account

**Example:**

```python
c.script().list()
```

## <a name="list_valid">list_valid</a>

**list_valid**()

List all valid scripts

**Example:**

```python
c.script().list_valid()
```

## <a name="list_invalid">list_invalid</a>

**list_invalid**()

List all invalid scripts

**Example:**

```python
c.script().list_invalid()
```

## <a name="upload">upload</a>

**upload**(string name, string body)

Upload a test script

**Arguments:**

&emsp;&emsp;_name_ - Name of the script

&emsp;&emsp;_body_ - Contents of the test script

**Example:**

```python
c.script().upload('Check example.com', 'var driver = openBrowser(); beginTransaction(function(tx) { beginStep(function(step) { driver.get("http://www.example.com/"); }); });')
```

## <a name="clone">clone</a>

**clone**()

Clone an existing script

**Example:**

```python
c.script('script_id').clone()
```

## <a name="delete">delete</a>

**delete**()

Delete a script

**Example:**

```python
c.script('script_id').delete()
```

## <a name="retrieve">retrieve</a>

**retrieve**()

Retrieve a script's information

**Example:**

```python
c.script().retrieve()
```

## <a name="update">update</a>

**update**()

Update an existing script

**Arguments:**

&emsp;&emsp;_name_ - Name of the script

&emsp;&emsp;_body_ - Contents of the test script

&emsp;&emsp;_validation_bypassed_ - Whether to bypass script validation (False by default)

**Example:**

```python
c.script('script_id').update('Check example.com', 'var driver = openBrowser(); beginTransaction(function(tx) { beginStep(function(step) { driver.get("http://www.example.com/"); }); });', validation_bypassed=True)
```