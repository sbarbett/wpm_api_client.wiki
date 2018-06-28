Methods for creating and/or modifying existing alerting policies.

# Method summary

**[create()](#create)**

&emsp;&emsp;Create a new alert policy

**[list()](#list)**

&emsp;&emsp;Retrieve a list of policies ordered by date in descending order

## <a name="create">create</a>

**create**(string name, list email_addresses, int strikes, **kwargs)

Create a new alert policy

**Arguments:**

&emsp;&emsp;_name_ - the name of your alert policy

&emsp;&emsp;_email_addresses_ - An array of email-addresses associated with the policy

&emsp;&emsp;_strikes_ - The number of strikes before triggering an alert

**Keyword Arguments:**

&emsp;&emsp;_description_ - A description for the policy

**Example:**

```python
c.alert().create('test policy', ['test1@example.com', 'test2@example.com'], 3, description='my test policy')
```

## <a name="list">list</a>

**list**()

Retrieve a list of policies ordered by date in descending order

**Example:**

```python
c.alert().list()
```