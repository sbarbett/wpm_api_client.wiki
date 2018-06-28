Methods for creating and administering load tests.

**Method summary:**

**[echo()](#echo)**

&emsp;&emsp;Echo a message back to the user

**[who_am_i()](#who_am_i)**

&emsp;&emsp;Returns the username associated with the API credentials

**[list_most_recent_jsonp()](#list_most_recent_jsonp)**

&emsp;&emsp;Retrieve a list of recent tests with a JSONP callback

**[list()](#list)**

&emsp;&emsp;Retrieve a list of recent tests

**[add_tag()](#add_tag)**

&emsp;&emsp;Add a name tag to a test

**[remove_tag()](#remove_tag)**

&emsp;&emsp;Remove a tag from a test

**[get()]()**

&emsp;&emsp;Retrieve a test

**[delete()]()**

&emsp;&emsp;Delete a test

**[pause()]()**

&emsp;&emsp;Pause a running test

**[resume()]()**

&emsp;&emsp;Resume a paused test

**[schedule()]()**

&emsp;&emsp;Schedule a test

## <a name="echo">echo</a>

**echo**(string msg)

Echo a message back to the user

**Arguments:**

&emsp;&emsp;_msg_ - A message to echo

**Example:**

```python
c.load().echo('Hello world')
```

## <a name="who_am_i">who_am_i</a>

**who_am_i**()

Returns the username associated with the API credentials

**Example:**

```python
c.load().who_am_i()
```

## <a name="list_most_recent_jsonp">list_most_recent_jsonp</a>

**list_most_recent_jsonp**(int limit, string callback)

Retrieve a list of recent tests with a JSONP callback

**Arguments:**

&emsp;&emsp;_limit_ - Maximum number of tests to retrieve

&emsp;&emsp;_callback_ - A javascript function to be called when the JSONP result is received

**Example:**

```python
c.load().list_most_recent_jsonp(10, 'function jsonCallback(){}')
```

## <a name="list">list</a>

**list**(int limit)

Retrieve a list of recent tests

**Arguments:**

&emsp;&emsp;_limit_ - Maximum number of tests to retrieve

**Example:**

```python
c.load().list(10)
```

## <a name="add_tag">add_tag</a>

**add_tag**(string tag_name)

Add a name tag to a test

**Arguments:**

&emsp;&emsp;_tag_name_ - The name tag to be added

**Example:**

``python
c.load('test_id').add_tag('my_tag')
``

## <a name="remove_tag">remove_tag</a>

**remove_tag**(string tag_name)

Remove a tag from a test

**Arguments:**

&emsp;&emsp;_tag_name_ - The name tag to be removed

**Example:**

``python
c.load('test_id').remove_tag('my_tag')
``

## <a name="get">get</a>

**get**()

Retrieve a test

**Example:**

``python
c.load('test_id').get()
``

## <a name="delete">delete</a>

**delete**()

Delete a test

**Example:**

``python
c.load('test_id').delete()
``

## <a name="pause">pause</a>

**pause**()

Pause a test

**Example:**

``python
c.load('test_id').pause()
``

## <a name="resume">resume</a>

**resume**()

Resume a paused test

**Example:**

``python
c.load('test_id').resume()
``

## <a name="schedule">schedule</a>

**schedule**(string name, string region, string start, array scripts, object parts, string override)

Schedule a test

**Arguments:**

&emsp;&emsp;_name_ - The name of the test

&emsp;&emsp;_region_ - The geographic region where the load will be generated from

&emsp;&emsp;&emsp;&emsp;<small>**US_WEST**</small>

&emsp;&emsp;&emsp;&emsp;<small>**US_EAST**</small>

&emsp;&emsp;&emsp;&emsp;<small>**EU_WEST**</small>

&emsp;&emsp;&emsp;&emsp;<small>**AP_SOUTHEAST**</small>

&emsp;&emsp;&emsp;&emsp;<small>**AP_NORTHEAST**</small>

&emsp;&emsp;&emsp;&emsp;<small>**SA_EAST**</small>

&emsp;&emsp;_start_ - The date and time to begin the test in ISO 8601 format

&emsp;&emsp;_scripts_ - An array of script objects to be executed in the test

&emsp;&emsp;&emsp;&emsp;<small>**{"percentage": int, "scriptId": string}**</small>

&emsp;&emsp;_parts_ - The load test plan (represents users over time) as an array of objects

&emsp;&emsp;&emsp;&emsp;<small>**{"duration": int, "maxUsers": int, "type": string}**</small>

&emsp;&emsp;_(optional) override_ - An override code that alters test behavior

**Example:**

```python
c.load().schedule('my test', 'US_EAST', '2018-06-28T15:25:07+00:00', [{"percentage": 50, "scriptId": "myscript1"}, {"percentage": 50, "scriptId": "myscript2"}], [{"duration": 15, "maxUsers": 25, "type": "RAMP"}, {"duration": 15, "maxUsers": 50, "type": "CONSTANT"}])
```