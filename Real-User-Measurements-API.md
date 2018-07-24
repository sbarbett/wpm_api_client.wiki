Methods for web beacon administration and obtaining real user measurements.

# Method summary

**[create()](#create)**

&emsp;&emsp;Create a new RUM beacon and return the jsTag

**[list()](#list)**

&emsp;&emsp;Return a list of all RUM beacons associated with the account

**[update()](#update)**

&emsp;&emsp;Updates preferences of an existing beacon

**[delete()](#delete)**

&emsp;&emsp;Delete a beacon

**[data_summary()](#data_summary)**

&emsp;&emsp;Recent RUM data aggregated into a summary

**[data_recent()](#data_recent)**

&emsp;&emsp;Returns recently-aggregated minute-level RUM data

**[data_ts()](#data_ts)**

&emsp;&emsp;Returns RUM time series data for a given period

**[data_raw()](#data_raw)**

&emsp;&emsp;Returns samples of raw data collected for a given time period

**[data_analysis()](#data_analysis)**

&emsp;&emsp;Returns RUM raw data filtered by request params for a given time period

**[data_ol_ts](#data_ol_ts)**

&emsp;&emsp;Returns RUM object-level time series data for a given time period

**[data_ol_outlier()](#data_ol_outlier)**

&emsp;&emsp;Returns grouped outlying page resources

## <a name="create">create</a>

**create**(string name)

Create a new RUM beacon and return the jsTag

**Arguments:**

&emsp;&emsp;_name_ - Name of the beacon

**Example:**

```python
c.rum().create('My Beacon')
```

## <a name="list">list</a>

**list**()

Return a list of all RUM beacons associated with the account

**Example:**

```python
c.rum().list()
```

## <a name="update">update</a>

**update**(**kwargs)

Updates preferences of an existing beacon

**Keyword Arguments:**

&emsp;&emsp;_name_ - Name of the beacon

&emsp;&emsp;_max_load_time_ - Maximum load time (ms) allowed per measurement

&emsp;&emsp;_sampling_rate_ - A number between 0 and 1 to represent sampling rate

**Example:**

```python
c.rum().update(name='My Beacon', max_load_time=30000, sampling_rate=1)
```

## <a name="delete">delete</a>

**delete**()

Delete a beacon

**Example:**

```python
c.rum('beacon_id').delete()
```

## <a name="data_summary">data_summary</a>

**data_summary**(**kwargs)

Recent RUM data aggregated into a summary

**Keyword Arguments:**

&emsp;&emsp;_minutes_ - Number of minutes (between 1 and 60) to aggregate (default is 5)

**Example:**

```python
# Not supplying a beacon ID will return all beacons
c.rum('beacon_id').data_summary(minutes=20)
```

## <a name="data_recent">data_recent</a>

**data_recent**(**kwargs)

Returns recently-aggregated minute-level RUM data

**Keyword Arguments:**

&emsp;&emsp;_minutes_ - Number of minutes (between 1 and 60) to aggregate (default is 5)

**Example:**

```python
c.rum('beacon_id').data_recent(minutes=20)
```

## <a name="data_ts">data_ts</a>

**data_ts**(string start, string end, **kwargs)

Returns RUM time series data for a given period

**Arguments:**

&emsp;&emsp;_start_ - Start date formatted in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601)

&emsp;&emsp;_end_ - End date formatted in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601)

**Keyword Arguments:**

&emsp;&emsp;_type_ - If 'daily' this will return day-level aggregated data, otherwise it's minute-level

**Example:**

```python
c.rum('beacon_id').data_ts('2012-06-01T00:00:00Z', '2012-06-05T00:00:00Z', type='daily')
```

## <a name="data_raw">data_raw</a>

## <a name="data_analysis">data_analysis</a>

## <a name="data_ol_ts">data_ol_ts</a>

## <a name="data_ol_outlier">create</a>

