Steps to send Push Notification

1. composer require kreait/firebase-php

2. Include the vendor autoload file, initialize the Service Account using the Json configuration downloaded from Firebase

```
require __DIR__ . '/vendor/autoload.php';

use Kreait\Firebase\Factory;
use Kreait\Firebase\ServiceAccount;
use Kreait\Firebase\Messaging\CloudMessage;
use Kreait\Firebase\Messaging\Notification;

$serviceAccount = ServiceAccount::fromJsonFile('../YOUR PRIVATE KEY.json');
$firebase = (new Factory)
      ->withServiceAccount($serviceAccount)
      ->create();
```

3. Initialise messaging & message

```
$messaging = $firebase->getMessaging();
$title = "New Work Order Allocated"; // title could be any text
$message = "#WO-000145 has to be delivered today";
$data = [
    'primary' => $id,
    'type' => 'workorder',
    'target' => $anyObject,
];

$notification = Notification::fromArray([
    'title' => $title,
    'body' => $message,
    'data' => $data
]);

```