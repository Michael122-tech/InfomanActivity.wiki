```php

<?php
function deleteStudent($collection, $data) {
    if (isset($data['_id'])) {
        $id = new MongoDB\BSON\ObjectId($data['_id']);
        $result = $collection->deleteOne(['_id' => $id]);
        if ($result->getDeletedCount() > 0) {
            echo json_encode(['message' => 'Student deleted successfully']);
        } else {
            echo json_encode(['message' => 'Student not found or already deleted']);
        }
    } else {
        echo json_encode(['error' => 'Missing _id']);
    }
}
```
