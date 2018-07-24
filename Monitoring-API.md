Methods for creating and managing service monitors.

# Method summary

**[create()](#create)**

&emsp;&emsp;Create a new monitor

**[list()](#list)**

&emsp;&emsp;List all monitors associated with the account

**[get()](#get)**

&emsp;&emsp;Get monitor information by ID

**[update()](#update)**

&emsp;&emsp;Update existing monitor by ID

**[delete()](#delete)**

&emsp;&emsp;Delete a monitor

**[samples()](#samples)**

&emsp;&emsp;Returns all samples for a given time period at a high level

**[raw_sample_data()](#raw_sample_data)**

&emsp;&emsp;Returns the HAR (HTTP Archive) for a given sample

**[aggregate_sample_data()](#aggregate_sample_data)**

&emsp;&emsp;Returns aggregated sample information for a given time period

**[summary()](#summary)**

&emsp;&emsp;Returns all of the data found when viewing your list of monitors in the portal

**[locations()](#locations)**

&emsp;&emsp;Returns a list of all available monitoring locations

## <a name="create">create</a>

**create**(string name, int interval, string locations, **kwargs)

Create a new monitor

**Arguments:**

&emsp;&emsp;_name_ - Name of the monitor

&emsp;&emsp;_interval_ - Duration for which the monitor will run from each location. Valid intervals:

&emsp;&emsp;&emsp;&emsp;**1**

&emsp;&emsp;&emsp;&emsp;**2**

&emsp;&emsp;&emsp;&emsp;**3**

&emsp;&emsp;&emsp;&emsp;**4**

&emsp;&emsp;&emsp;&emsp;**5**

&emsp;&emsp;&emsp;&emsp;**10**

&emsp;&emsp;&emsp;&emsp;**15**

&emsp;&emsp;&emsp;&emsp;**20**

&emsp;&emsp;&emsp;&emsp;**30**

&emsp;&emsp;&emsp;&emsp;**60**

&emsp;&emsp;_locations_ - A list of locations to run from (comma-separated)

**Keyword Arguments:**

&emsp;&emsp;_test_script_ - ID of the test script the monitor should run

&emsp;&emsp;_description_ - Description of the monitor

&emsp;&emsp;_alert_policy_ - ID of the alert policy the monitor should run

&emsp;&emsp;_browser_ - Specifies the browser type (for RBU), CHROME or FF (Firefox)

&emsp;&emsp;_active_ - Whether to activate the monitor after creating (True or False)

&emsp;&emsp;_type_ - Set a network monitor type (leave blank for script-based monitors)

&emsp;&emsp;&emsp;&emsp;**DNS**

&emsp;&emsp;&emsp;&emsp;**PING**

&emsp;&emsp;&emsp;&emsp;**SMTP**

&emsp;&emsp;&emsp;&emsp;**POP**

&emsp;&emsp;&emsp;&emsp;**PORT**

&emsp;&emsp;_dns_settings_ -- A JSON object containing DNS monitor settings

```json
{
    "timeout": "int",
    "lookups": "array"
}
```

&emsp;&emsp;The "lookups" array contains objects with the following

```json
{
    "lookupType": "string ('A' or 'AAAA')",
    "authoritative": "boolean",
    "hostname": "string",
    "dnsServer": "string",
    "expectedIps": "string of comma-separated IP addresses"
}
```

&emsp;&emsp;_ping_settings_ - A JSON object containing PING monitor settings

```json
{
    "timeout": "int",
    "host": "string"
}
```

&emsp;&emsp;_pop_settings_ - A JSON object containing POP monitor settings

```json
{
    "timeout": "int",
    "server": "string",
    "username": "string",
    "password": "string"
}
```

&emsp;&emsp;_port_settings_ - A JSON object containing PORT monitor settings

```json
{
    "timeout": "int",
    "server": "string",
    "port": "int",
    "protocol": "string ('tcp' or 'udp')",
    "command": "string",
    "expected_response": "string",
    "data_format": "string ('ascii' or 'raw')"
}
```

&emsp;&emsp;_smtp_settings_ - A JSON object containing SMTP monitor settings

```json
{
    "timeout": "int",
    "server": "string",
    "email": "string"
}
```

**Examples:**

```python
# Script
c.montior().create('My Script Monitor', 10, 'washingtondc,sanfrancisco', test_script='script_id', description='script monitor', alert_policy='policy_id', browser='CHROME', active=True)

# DNS
c.monitor().create('My DNS Monitor', 10, 'washingtondc,sanfrancisco', type='DNS', dns_settings={"timeout": 5000, "lookups": {"lookupType": "A", "authoritative": True, "hostname": "my.hostname.com", "dnsServer": "my.dnsserver.com", "expectedIps": "1.1.1.1,2.2.2.2"}}, description='dns monitor', alert_policy='policy_id', active=True)
```

## <a name="list">list</a>

**list**()

List all monitors associated with the account

**Example:**

```python
c.monitor().list()
```

## <a name="get">get</a>

**get**()

Get monitor information by ID

**Example:**

```python
c.monitor('monitor_id').get()
```

## <a name="update">update</a>

**update**(**kwargs)

Update existing monitor by ID

**Keyword Arguments:**

&emsp;&emsp;_name_ - Name of the monitor

&emsp;&emsp;_description_ - Description of the monitor

&emsp;&emsp;_interval_ - Duration for which the monitor will run from each location. Valid intervals:

&emsp;&emsp;&emsp;&emsp;**1**

&emsp;&emsp;&emsp;&emsp;**2**

&emsp;&emsp;&emsp;&emsp;**3**

&emsp;&emsp;&emsp;&emsp;**4**

&emsp;&emsp;&emsp;&emsp;**5**

&emsp;&emsp;&emsp;&emsp;**10**

&emsp;&emsp;&emsp;&emsp;**15**

&emsp;&emsp;&emsp;&emsp;**20**

&emsp;&emsp;&emsp;&emsp;**30**

&emsp;&emsp;&emsp;&emsp;**60**

&emsp;&emsp;_test_script_ - ID of the test script the monitor should run

&emsp;&emsp;_locations_ - A list of locations to run from (comma-separated)

&emsp;&emsp;_alert_policy_ - ID of the alert policy the monitor should run

&emsp;&emsp;_browser_ - Specifies the browser type (for RBU), CHROME or FF (Firefox)

&emsp;&emsp;_active_ - Whether to activate the monitor after creating (True or False)

***Example:***

```python
c.monitor('monitor_id').update(name='New Name', description='new description', interval=30, test_script='script_id', locations='bucharest,charlotte', alert_policy='policy_id', browser='FF', active=False)
```

## <a name="delete">delete</a>

**delete**()

Delete a monitor

**Example:**

```python
c.monitor('monitor_id').delete()
```

## <a name="samples">samples</a>

**samples**(string start_date, string end_date)

Returns all samples for a given time period at a high level

**Arguments:**

&emsp;&emsp;_start_date_ - Start date in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format

&emsp;&emsp;_end_date_ - End date in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format

**Example:**

```python
c.monitor('monitor_id').samples('2018-07-22', '2018-07-24')
```
## <a name="raw_sample_data">raw_sample_data</a>

**raw_sample_data**(string sample_id)

Returns the HAR (HTTP Archive) for a given sample

**Arguments:**

&emsp;&emsp;_sample_id_ - ID of the sample to retrieve

**Example:**

```python
c.monitor('monitor_id').raw_sample_data('sample_id')
```

## <a name="aggregate_sample_data">aggregate_sample_data</a>

**aggregate_sample_data**()

Returns aggregated sample information for a given time period

**Example:**

```python
c.monitor('monitor_id').aggregate_sample_data()
```

## <a name="summary">summary</a>

**summary**()

Returns all of the data found when viewing your list of monitors in the portal

**Example:**

```python
c.monitor('monitor_id').summary()
```

## <a name="locations">locations</a>

**locations**()

Returns a list of all available monitoring locations

**Example:**

```python
c.monitor().locations()
```