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

**data_raw**(string start, string end, **kwargs)

Returns samples of raw data collected for a given time period

**Arguments:**

&emsp;&emsp;_start_ - Start date formatted in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601)

&emsp;&emsp;_end_ - End date formatted in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601)

**Keyword Arguments:**

&emsp;&emsp;_offset_ - Position to start in the return list. Default is 0

&emsp;&emsp;_limit_ - Number of results to return. Default (and max) is 2000

&emsp;&emsp;_order_by_ - Set to 'asc' (ascending) or 'desc' (descending) to sort by load time

&emsp;&emsp;_errors_only_ - Set to 1 to only return JavaScript errors

&emsp;&emsp;_exact_url_ - Filter raw samples by exact url

&emsp;&emsp;_url_ - Filter raw samples by url using a regular expression

&emsp;&emsp;_browser_ - Filter raw samples by browser

&emsp;&emsp;&emsp;&emsp;**chrome**

&emsp;&emsp;&emsp;&emsp;**firefox**

&emsp;&emsp;&emsp;&emsp;**IE**

&emsp;&emsp;&emsp;&emsp;**android**

&emsp;&emsp;_connection_type_ - Filter raw samples by connection type

&emsp;&emsp;&emsp;&emsp;**ocx**

&emsp;&emsp;&emsp;&emsp;**tx**

&emsp;&emsp;&emsp;&emsp;**dsl**

&emsp;&emsp;&emsp;&emsp;**cable**

&emsp;&emsp;&emsp;&emsp;**isdn**

&emsp;&emsp;&emsp;&emsp;**mobile wireless**

&emsp;&emsp;_country_ - Filter raw samples by country

&emsp;&emsp;_jserr_ - Regex to filter raw samples by JS error filename or string

&emsp;&emsp;_ipr_ - Filter raw samples by IP reputation score

&emsp;&emsp;&emsp;&emsp;**1 - Very Low Risk**

&emsp;&emsp;&emsp;&emsp;**2 - Low Risk**

&emsp;&emsp;&emsp;&emsp;**3 - Moderate Risk**

&emsp;&emsp;&emsp;&emsp;**4 - High Risk**

&emsp;&emsp;&emsp;&emsp;**5 - Very High Risk**

**Example:**

```python
c.rum('beacon_id').data_raw('2012-06-01T00:00:00Z', '2012-06-05T00:00:00Z', offset=2001, limit=1000, order_by='asc', errors_only=1, browser='android')
```

## <a name="data_analysis">data_analysis</a>

**data_analysis**(string start, string end, **kwargs)

Returns RUM raw data filtered by request params for a given time period

**Arguments:**

&emsp;&emsp;_start_ - Start date formatted in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601)

&emsp;&emsp;_end_ - End date formatted in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601)

**Keyword Arguments:**

&emsp;&emsp;_group_by_ - Key to group by. Required if 'overtime' is not set to 1

&emsp;&emsp;_overtime_ - Set this flag to 1 if you want results to be returned over time

&emsp;&emsp;_url_ - Regex to filter samples by url

&emsp;&emsp;_browser_ - Filter samples by browser

&emsp;&emsp;&emsp;&emsp;**chrome**

&emsp;&emsp;&emsp;&emsp;**firefox**

&emsp;&emsp;&emsp;&emsp;**IE**

&emsp;&emsp;&emsp;&emsp;**android**

&emsp;&emsp;_connection_type_ - Filter samples by connection type

&emsp;&emsp;&emsp;&emsp;**ocx**

&emsp;&emsp;&emsp;&emsp;**tx**

&emsp;&emsp;&emsp;&emsp;**dsl**

&emsp;&emsp;&emsp;&emsp;**cable**

&emsp;&emsp;&emsp;&emsp;**isdn**

&emsp;&emsp;&emsp;&emsp;**mobile wireless**

&emsp;&emsp;_country_ - Filter samples by country

&emsp;&emsp;_jserr_ - Regex to filter samples by JS error filename or string

&emsp;&emsp;_ipr_ - Filter samples by IP reputation score

&emsp;&emsp;&emsp;&emsp;**1 - Very Low Risk**

&emsp;&emsp;&emsp;&emsp;**2 - Low Risk**

&emsp;&emsp;&emsp;&emsp;**3 - Moderate Risk**

&emsp;&emsp;&emsp;&emsp;**4 - High Risk**

&emsp;&emsp;&emsp;&emsp;**5 - Very High Risk**

**Example:**

```python
c.rum('beacon_id').data_analysis('2012-06-01T00:00:00Z', '2012-06-05T00:00:00Z', overtime=1, ipr=3)
```

## <a name="data_ol_ts">data_ol_ts</a>

**data_ol_ts**(string start, string end)

Returns RUM object-level time series data for a given time period

**Arguments:**

&emsp;&emsp;_start_ - Start date formatted in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601)

&emsp;&emsp;_end_ - End date formatted in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601)

**Example:**

```python
c.rum('beacon_id').data_ol_ts('2012-06-01T00:00:00Z', '2012-06-05T00:00:00Z')
```

## <a name="data_ol_outlier">create</a>

**data_ol_outlier**(string start, string end, string group_by)

Returns grouped outlying page resources

**Arguments:**

&emsp;&emsp;_start_ - Start date formatted in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601)

&emsp;&emsp;_end_ - End date formatted in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601)

&emsp;&emsp;_group_by_ - Key to group the data by

&emsp;&emsp;&emsp;&emsp;**resource**

&emsp;&emsp;&emsp;&emsp;**domain**

&emsp;&emsp;&emsp;&emsp;**location_resource**

&emsp;&emsp;&emsp;&emsp;**location_domain**

**Example:**

```python
c.rum('beacon_id').data_ol_outlier('2012-06-01T00:00:00Z', '2012-06-05T00:00:00Z', 'domain')
```