```php

<?php
function getStudents($collection) {
    $cursor = $collection->find();
    $students = iterator_to_array($cursor);
    echo json_encode($students);
}
```
