<a name="addComment"></a>
###Adding comments to tickets
This will add a comment to the ticket.
```php
Comment::getInstance()->('DEMO-123', 'This is a comment!', array(
    'type' => 'role',
    'value' => 'Administrators'
));
```

The result returned is an array with the only element being the timestamp the comment was added. The array in this example represents the visibility of the comment and is optional.
