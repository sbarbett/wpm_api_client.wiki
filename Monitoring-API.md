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

&emsp;&emsp;_interval_ - Duration for which the monitor will run from each location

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

```

## <a name="list">list</a>

## <a name="get">get</a>

## <a name="update">update</a>

## <a name="delete">delete</a>

## <a name="samples">samples</a>

## <a name="raw_sample_data">raw_sample_data</a>

## <a name="aggregate_sample_data">aggregate_sample_data</a>

## <a name="summary">summary</a>

## <a name="locations">locations</a>

