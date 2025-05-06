```php

<?php
function updateStudent($collection, $data) {
    if (isset($data['_id'])) {
        $id = new MongoDB\BSON\ObjectId($data['_id']);
        unset($data['_id']);

        if (count($data) > 0) {
            $result = $collection->updateOne(['_id' => $id], ['$set' => $data]);
            if ($result->getModifiedCount() > 0) {
                echo json_encode(['message' => 'Student updated successfully']);
            } else {
                echo json_encode(['message' => 'No changes made']);
            }
        } else {
            echo json_encode(['error' => 'No data to update']);
        }
    } else {
        echo json_encode(['error' => 'Missing _id']);
    }
}
```
