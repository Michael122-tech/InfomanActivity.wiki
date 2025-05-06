```php

<?php
function createStudent($collection, $data) {
    if (isset($data['name']) && isset($data['age']) && isset($data['email']) && isset($data['course'])) {
        $result = $collection->insertOne($data);
        echo json_encode(['inserted_id' => (string) $result->getInsertedId()]);
    } else {
        echo json_encode(['error' => 'Missing required fields']);
    }
}
```