1. [Creating a ticket (Simple)](#createSimple)
2. [Creating a ticket](#create)
3. [Updating a ticket](#update)
4. [Deleting a ticket](#deleteTicket)
5. [Retrieving a specific ticket](#getTicket)

<a name="createSimple"></a>
# Creating a ticket (Simple)

Creates a new ticket and assigns it to the specified project (in the below example this is DEMO).

```php
$case_id = Issue::getInstance()->simpleCreateTicket(
    'DEMO',
    'A test ticket',
    'There is an issue here - please fix it',
    'Bug',
    array(
        'originalEstimate' => '1d 2h 25m'
        'remainingEstimate' => ''
    )
);
```

This can also take optional parameters for setting the type of ticket, time tracking, and any other additional options in an array.


<a name="create"></a>
# Creating a ticket

This is a more versatile version of the function for creating a ticket in Jira. It will only take an array as it's parameter and expects you to pass in everything required.

```php
$case_id = Issue::getInstance()->createTicket(array('fields' => array(
    'project' => array(
        'key' => 'DEMO'
    ),
    'summary' => 'A test ticket',
    'description' => 'There is an issue here - please fix it',
    'issuetype' => array(
        'name' => 'Bug'
    )
)));
```

As with the `simpleCreateTicket` function this will return the ID of the ticket that has been created.


<a name="update"></a>
### Updating a ticket
This is a more versatile way of updating a ticket's properties - all changes must be passed in to the array.
```php
$case_id = Issue::getInstance()->updateTicket('DEMO-1234', array('fields' => array(
    'summary' => 'This is the new description of the ticket'
)));
```


<a name="deleteTicket"></a>
### Deleting a ticket
If a ticket has sub-tasks then it will be necessary to pass `true` into this function also in order to confirm that they should be removed.


<a name="getTicket"></a>
### Retrieving a specific ticket
This will return an `StdClass` object containing the ticket and all it's properties.
```php
$ticket = Issue::getInstance()->getTicket('DEMO-123');
```