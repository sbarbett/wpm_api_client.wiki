Methods for creating and managing monitoring maintenance windows.

# Method summary

**[create()](#create)**

&emsp;&emsp;Create a new window and configure monitors for use

**[list()](#list)**

&emsp;&emsp;Retrieve a list of all windows

**[get()](#get)**

&emsp;&emsp;Retrieve information on a given window by id

**[update()](#update)**

&emsp;&emsp;Modify an existing window

**[delete()](#delete)**

&emsp;&emsp;Delete a window

## <a name="create">create</a>

**create**(string name, string start_date, array monitor, int duration, **kwargs)

Create a new window and configure monitors for use

**Arguments:**

&emsp;&emsp;_name_ - Name of the maintenance window

&emsp;&emsp;_start_date_ - Start time in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format

&emsp;&emsp;_monitor_ - An array of monitor IDs affected by the maintenance window

&emsp;&emsp;_duration_ - Length of the maintenance window in minutes

**Keyword Arguments:**

&emsp;&emsp;_description_ - A description of the window

&emsp;&emsp;_recurrence_ - How often the maintenance repeats

&emsp;&emsp;&emsp;&emsp;**W for weekly**

&emsp;&emsp;&emsp;&emsp;**M for monthly**

&emsp;&emsp;&emsp;&emsp;**Y for yearly**

&emsp;&emsp;&emsp;&emsp;**1 for one-time (default)**

&emsp;&emsp;_alert_ - Whether or not to alert during maintenance (true or false)

**Example:**

```python
c.maintenance().create('My Window', '2018-07-19T15:20:51+00:00', ['monitor_id1', 'monitor_id2'], description='weekly window', recurrence='W', alert=False)
```

## <a name="list">list</a>

**list**()

List all maintenance windows in the account

**Example:**

```python
c.maintenance().list()
```

## <a name="get">get</a>

**get**()

Retrieve info for a maintenance window

**Example:**

```python
c.maintenance('window_id').get()
```

## <a name="update">update</a>

**update**(**kwargs)

Update an existing maintenance window

**Keyword Arguments:**

&emsp;&emsp;_name_ - Name of the maintenance window

&emsp;&emsp;_description_ - A description of the window

&emsp;&emsp;_recurrence_ - How often the maintenance repeats

&emsp;&emsp;&emsp;&emsp;**W for weekly**

&emsp;&emsp;&emsp;&emsp;**M for monthly**

&emsp;&emsp;&emsp;&emsp;**Y for yearly**

&emsp;&emsp;&emsp;&emsp;**1 for one-time (default)**

&emsp;&emsp;_alert_ - Whether or not to alert during maintenance (true or false)

&emsp;&emsp;_start_date_ - Start time in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format

&emsp;&emsp;_monitor_ - An array of monitor IDs affected by the maintenance window

&emsp;&emsp;_duration_ - Length of the maintenance window in minutes

**Example:**

```python
c.maintenance('window_id').update(name='My Window', start_date='2018-07-19T15:20:51+00:00', monitor=['monitor_id1', 'monitor_id2'], description='weekly window', recurrence='W', alert=False)
```

## <a name="delete">delete</a>

**delete**()

Delete a maintenance window

**Example:**

```python
c.maintenance('window_id').delete()
```
