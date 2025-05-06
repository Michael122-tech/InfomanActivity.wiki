```php

<?php
require 'vendor/autoload.php';
require 'getStudents.php';
require 'createStudent.php';
require 'updateStudent.php';
require 'deleteStudent.php';

$client = new MongoDB\Client("mongodb://localhost:27017");
$collection = $client->school->students;

header("Content-Type: application/json");

$method = $_SERVER['REQUEST_METHOD'];
$data = json_decode(file_get_contents("php://input"), true);

switch ($method) {
    case 'GET':
        getStudents($collection);
        break;

    case 'POST':
        createStudent($collection, $data);
        break;

    case 'PUT':
        updateStudent($collection, $data);
        break;

    case 'DELETE':
        deleteStudent($collection, $data);
        break;

    default:
        echo json_encode(['error' => 'Unsupported request']);
}
```
