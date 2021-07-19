Steps to send Push Notification

1. composer require kreait/firebase-php

2.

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