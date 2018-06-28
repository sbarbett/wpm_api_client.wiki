Methods for running instant test jobs. An instant test is a quick check of a URL containing basic load information.

# Method summary

**[create()](#create)**

&emsp;&emsp;Create a new instant test and return the id

**[get()](#get)**

&emsp;&emsp;Retrieve information for an instant test

**[get_by_location()](#get_by_location)**

&emsp;&emsp;Retrieve information for an instant test by location

## <a name="create">create</a>

**create**(string url, string callback)

Create a new instant test and return the id of the new job. You may optionally supply a callback url, to which we will POST the current status for every stage of the instant test process

**Arguments:**

&emsp;&emsp;_url_ - The url to test

&emsp;&emsp;_(optional) callback_ - A callback url to post results to

**Example:**

```python
c.instanttest().create('https://www.example.com', 'https://www.myapi.com')
```

## <a name="get">get</a>

**get**()

Retrieve information for an instant test, along with information from each location being tested

**Example:**

```python
c.instanttest('job_id').get()
```

## <a name="get_by_location">get_by_location</a>

**get_by_location**(string location)

Retrieve information for an instant test by location

**Arguments:**

&emsp;&emsp;_location_ - Location to query

**Example:**

```python
c.instanttest('job_id').get_by_location('washingtondc')
```